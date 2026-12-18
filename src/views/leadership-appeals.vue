<script setup lang="ts">
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import DashboardLayout from '@/components/DashboardLayout.vue'
import LeadershipAppealDetail from '@/components/leadership/LeadershipAppealDetail.vue'
import LeadershipRecipientsPanel from '@/components/leadership/LeadershipRecipientsPanel.vue'
import LeadershipStatsPanel from '@/components/leadership/LeadershipStatsPanel.vue'
import PersonSearchDrawer from '@/components/PersonSearchDrawer.vue'
import { useAuthStore } from '@/stores/auth'
import { useLocaleStore } from '@/stores/locale'
import {
  APPEAL_STATUSES,
  APPLICANT_TYPES,
  useLeadershipAppealsStore,
  type AppealDetail,
  type AppealFilters,
  type AppealListItem,
  type AppealStatus,
} from '@/stores/leadershipAppeals'
import { extractApiError } from '@/services/http'
import { formatDateTime } from '@/utils/formatDate'
import '@/styles/leadership-inbox.css'

/**
 * Rahbariyatga murojaatlar sahifasi. Chapda "Kelib tushgan murojaatlar" (holat
 * tablari + ro'yxat), o'ngda tanlangan murojaat. Kimga ko'rinishi backend'da
 * hisoblanadi: mas'ul xodim o'z rahbarlarining murojaatlarini, SuperAdmin
 * hammasini ko'radi. Route ruxsat bilan himoyalangan.
 */
const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()
const localeStore = useLocaleStore()
const store = useLeadershipAppealsStore()
const m = computed(() => localeStore.m.leadership)
const f = computed(() => localeStore.m.leadership.flow)

type Tab = 'appeals' | 'stats' | 'recipients'
const canManage = computed(() => authStore.can('manage_appeal_recipients'))
const tabs = computed<{ key: Tab; label: string }[]>(() => {
  const list: { key: Tab; label: string }[] = [
    { key: 'appeals', label: m.value.tabAppeals },
    { key: 'stats', label: m.value.tabStats },
  ]
  if (canManage.value) list.push({ key: 'recipients', label: m.value.tabRecipients })
  return list
})
const tab = ref<Tab>('appeals')
const showPersonSearch = ref(false)
const personQuery = ref('')
const personTab = ref<'students' | 'staff'>('students')

function openPersonSearch(query = '', tabName: 'students' | 'staff' = 'students') {
  personQuery.value = query
  personTab.value = tabName
  showPersonSearch.value = true
}

type InboxStatus = Exclude<AppealStatus, 'rejected'>

// Sahifa ochilganda birinchi navbatda qabul qilinmagan murojaatlar ko'rsatiladi.
const filters = reactive<AppealFilters & { status: InboxStatus }>({
  status: 'new',
  applicantType: '',
  recipient: null,
  assignedToMe: false,
  search: '',
})

const page = ref(1)
const listLoading = ref(false)
const listError = ref('')
/** Holati o'zgarib, joriy tabdan chiqib ketgan murojaat haqida qisqa xabar. */
const moved = ref<{ code: string; status: InboxStatus } | null>(null)

async function loadList(target = 1) {
  listLoading.value = true
  listError.value = ''
  try {
    await store.fetchAppeals({ ...filters }, target)
    page.value = target
  } catch (err) {
    listError.value = extractApiError(err, m.value.loadError)
  } finally {
    listLoading.value = false
  }
}

/**
 * Tab sonlari `/appeals/stats/` dan olinadi (foydalanuvchiga ko'rinadigan barcha
 * murojaatlar bo'yicha). "Faqat menga" yoqilganda bu sonlar mos kelmaydi, shu
 * sababli o'sha holatda sonlar ko'rsatilmaydi.
 */
const statusTabs = computed(() =>
  APPEAL_STATUSES.map((status) => {
    const count = store.stats?.byStatus.find((x) => x.status === status)?.count ?? null
    return {
      status: status as InboxStatus,
      label: f.value.tabs[status as InboxStatus],
      count: filters.assignedToMe ? null : count,
      hot: status === 'new' && !!count && !filters.assignedToMe,
    }
  }),
)

function pickStatus(status: InboxStatus) {
  moved.value = null
  filters.status = status
}

// Tanlangan murojaat `?appeal=<id>` bilan sinxronlanadi (bildirishnoma va havola uchun).
// Tafsilot faqat foydalanuvchi aniq tanlaganda yuklanadi (har yuklash audit yozadi).
const openId = ref<number | null>(Number(route.query.appeal) || null)

function setOpen(id: number | null) {
  openId.value = id
  const query = { ...route.query }
  if (id) query.appeal = String(id)
  else delete query.appeal
  void router.replace({ query })
}

function select(item: AppealListItem) {
  if (openId.value !== item.id) setOpen(item.id)
}

watch(
  () => route.query.appeal,
  (value) => {
    const id = Number(value) || null
    if (!id) return
    tab.value = 'appeals'
    if (id !== openId.value) openId.value = id
  },
)

watch(
  () => [filters.status, filters.applicantType, filters.recipient, filters.assignedToMe],
  () => void loadList(1),
)

let searchTimer: number | undefined
watch(
  () => filters.search,
  () => {
    window.clearTimeout(searchTimer)
    searchTimer = window.setTimeout(() => void loadList(1), 400)
  },
)

/** Tafsilotda holat/mas'ul/javob o'zgardi: ro'yxat va tab sonlari yangilanadi. */
function onChanged(detail: AppealDetail) {
  const status = detail.status as InboxStatus
  if (status !== filters.status && f.value.tabs[status]) {
    moved.value = { code: detail.trackingCode, status }
  }
  void loadList(page.value)
  void store.fetchStats().catch(() => undefined)
}

const movedText = computed(() =>
  moved.value
    ? f.value.movedTo.replace('{code}', moved.value.code).replace('{tab}', f.value.tabs[moved.value.status])
    : '',
)

function applicantLabel(item: AppealListItem): string {
  if (item.applicantDisplay) return item.applicantDisplay
  if (item.isAnonymous) return m.value.anonymous
  return (m.value.applicantTypes as Record<string, string>)[item.applicantType] ?? item.applicantType
}

function typeLabel(item: AppealListItem): string {
  return (m.value.applicantTypes as Record<string, string>)[item.applicantType] ?? item.applicantTypeDisplay
}

function initials(item: AppealListItem): string {
  if (item.isAnonymous) return '?'
  const parts = applicantLabel(item).split(/\s+/).filter(Boolean)
  return parts.slice(0, 2).map((p) => p[0]!.toUpperCase()).join('') || '?'
}

function formatDate(iso: string): string {
  return iso ? formatDateTime(iso, localeStore.locale) : '—'
}

onMounted(async () => {
  // Mas'ul/SuperAdmin uchun rahbarlar ro'yxati biriktirish uchun kerak.
  // 403 bo'lsa (oddiy mas'ul) jim o'tiladi — biriktirish tugmasi yashiriladi.
  await Promise.allSettled([loadList(1), store.fetchStats(), store.fetchRecipients()])
})
</script>

<template>
  <DashboardLayout>
    <div class="info-header-row">
      <div>
        <h1 class="info-page-title">{{ m.title }}</h1>
        <p class="services-subtitle">{{ m.subtitle }}</p>
      </div>
      <button type="button" class="appeal-btn person-search-open" @click="openPersonSearch()">
        {{ localeStore.m.person.openBtn }}
      </button>
    </div>

    <PersonSearchDrawer
      :open="showPersonSearch"
      :initial-query="personQuery"
      :initial-tab="personTab"
      @close="showPersonSearch = false"
    />

    <div class="services-tabs">
      <button
        v-for="t in tabs"
        :key="t.key"
        class="btn service-tab-btn"
        :class="{ active: tab === t.key }"
        @click="tab = t.key"
      >
        {{ t.label }}
      </button>
    </div>

    <div v-if="tab === 'appeals'" class="lx-layout">
      <section class="lx-inbox" :aria-label="f.inboxTitle">
        <h2 class="lx-inbox-title">{{ f.inboxTitle }}</h2>

        <div class="lx-status-tabs" role="tablist" :aria-label="m.filterStatus">
          <button
            v-for="t in statusTabs"
            :key="t.status"
            type="button"
            role="tab"
            class="lx-status-tab"
            :class="{ 'is-active': filters.status === t.status, 'is-hot': t.hot }"
            :aria-selected="filters.status === t.status"
            @click="pickStatus(t.status)"
          >
            <span v-if="t.count !== null" class="lx-status-count">{{ t.count }}</span>
            <span class="lx-status-label">{{ t.label }}</span>
          </button>
        </div>

        <div class="lx-filter-row">
          <label class="lx-search">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7" /><path d="m20 20-3.5-3.5" /></svg>
            <span class="lx-sr">{{ f.searchLabel }}</span>
            <input v-model="filters.search" type="search" :placeholder="f.searchCode" />
          </label>
          <label class="lx-select">
            <span class="lx-sr">{{ f.typeLabel }}</span>
            <select v-model="filters.applicantType">
              <option value="">{{ f.allTypes }}</option>
              <option v-for="t in APPLICANT_TYPES" :key="t" :value="t">{{ m.applicantTypes[t] }}</option>
            </select>
          </label>
          <label v-if="store.stats && store.stats.byRecipient.length > 1" class="lx-select lx-select-wide">
            <span class="lx-sr">{{ m.filterRecipient }}</span>
            <select v-model="filters.recipient">
              <option :value="null">{{ m.allRecipients }}</option>
              <option v-for="r in store.stats.byRecipient" :key="r.recipient" :value="r.recipient">{{ r.label }}</option>
            </select>
          </label>
        </div>
        <label class="lx-check">
          <input v-model="filters.assignedToMe" type="checkbox" />
          {{ f.mineOnly }}
        </label>

        <div v-if="moved" class="lx-moved" role="status">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true"><path d="M20 6 9 17l-5-5" /></svg>
          {{ movedText }}
        </div>

        <p v-if="listLoading && !store.items.length" class="lx-muted">{{ m.loading }}</p>
        <p v-else-if="listError" class="form-error">{{ listError }}</p>
        <p v-else-if="!store.items.length" class="lx-empty">{{ f.empty[filters.status] }}</p>

        <div v-else class="lx-rows">
          <button
            v-for="item in store.items"
            :key="item.id"
            type="button"
            class="lx-row"
            :class="{ 'is-selected': openId === item.id, 'is-new': item.status === 'new' }"
            :aria-current="openId === item.id ? 'true' : undefined"
            @click="select(item)"
          >
            <span class="lx-avatar" :class="{ 'is-anon': item.isAnonymous }" aria-hidden="true">{{ initials(item) }}</span>
            <span class="lx-row-body">
              <span class="lx-row-subject">{{ item.subject || '—' }}</span>
              <span class="lx-row-top">
                <span class="lx-row-who">{{ applicantLabel(item) }}<template v-if="!item.isAnonymous"> · {{ typeLabel(item) }}</template></span>
                <span class="lx-row-time">{{ formatDate(item.createdAt) }}</span>
              </span>
              <span class="lx-row-meta">
                <span>{{ f.toRecipient.replace('{name}', item.recipientPosition || item.recipientName) }}</span>
                <span v-if="item.attachmentsCount" class="lx-row-files">
                  <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="m21 11-8.5 8.5a5 5 0 0 1-7-7L14 4a3.5 3.5 0 0 1 5 5l-8.5 8.5a2 2 0 0 1-3-3L15 7" /></svg>
                  {{ f.filesCount.replace('{n}', String(item.attachmentsCount)) }}
                </span>
                <span v-if="item.assignedToName && item.status !== 'new'" class="lx-row-assignee">
                  {{ f.responsibleShort.replace('{name}', item.assignedToName) }}
                </span>
              </span>
            </span>
          </button>
        </div>

        <div v-if="store.items.length && (page > 1 || store.hasNext)" class="lx-pager">
          <button type="button" class="appeal-btn" :disabled="page <= 1 || listLoading" @click="loadList(page - 1)">
            {{ m.prevPage }}
          </button>
          <span class="lx-muted">{{ m.pageLabel }} {{ page }}</span>
          <button type="button" class="appeal-btn" :disabled="!store.hasNext || listLoading" @click="loadList(page + 1)">
            {{ m.nextPage }}
          </button>
        </div>
      </section>

      <section class="lx-detail-pane">
        <p v-if="openId === null" class="lx-select-prompt">{{ m.selectPrompt }}</p>
        <LeadershipAppealDetail
          v-else
          :key="openId"
          :appeal-id="openId"
          :recipients="store.recipients"
          @changed="onChanged"
          @search-person="openPersonSearch"
        />
      </section>
    </div>

    <LeadershipStatsPanel v-else-if="tab === 'stats'" />

    <LeadershipRecipientsPanel v-else-if="tab === 'recipients' && canManage" />
  </DashboardLayout>
</template>
