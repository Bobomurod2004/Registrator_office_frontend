<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import StudentSearchItem from '@/components/StudentSearchItem.vue'
import StaffSearchItem from '@/components/StaffSearchItem.vue'
import { useLocaleStore } from '@/stores/locale'
import { searchStudents, type StudentSearchResult } from '@/services/hemisLookup'
import { searchHemisEmployees, type HemisEmployeeResult } from '@/services/staffLookup'
import { extractApiError, isForbidden } from '@/services/http'

/**
 * O'ng tomondan ochiladigan shaxs qidiruvi. Murojaatda faqat ism kelganda
 * rahbar/xodim shaxsni topishi uchun.
 *
 * Bitta so'rov bilan talabalar va xodimlar bir vaqtda qidiriladi: foydalanuvchi
 * oldindan tabni tanlashi shart emas. Har bir tabda natijalar soni ko'rinadi,
 * joriy tabda natija bo'lmasa, natijasi bor tabga o'zi o'tiladi.
 * `initialQuery` berilsa (masalan murojaatchi ismi), panel ochilganda darhol qidiradi.
 */
type Tab = 'students' | 'staff'

const props = defineProps<{ open: boolean; initialQuery?: string; initialTab?: Tab }>()
const emit = defineEmits<{ close: [] }>()

const localeStore = useLocaleStore()
const m = computed(() => localeStore.m)
const p = computed(() => localeStore.m.person)

const tab = ref<Tab>('students')
const query = ref('')
const lastQuery = ref('')
const loading = ref(false)
const hint = ref('')
const inputEl = ref<HTMLInputElement | null>(null)

interface Bucket<T> {
  items: T[]
  error: string
  truncated: boolean
  done: boolean
}

const emptyBucket = <T,>(): Bucket<T> => ({ items: [], error: '', truncated: false, done: false })
const students = ref<Bucket<StudentSearchResult>>(emptyBucket())
const staff = ref<Bucket<HemisEmployeeResult>>(emptyBucket())
const studentSource = ref<'local' | 'hemis' | null>(null)
const hemisLoading = ref(false)
const expandedHemisId = ref<string | null>(null)
const expandedStaffId = ref<string | null>(null)

let debounce: number | undefined
let requestSeq = 0

function reset() {
  students.value = emptyBucket()
  staff.value = emptyBucket()
  studentSource.value = null
  expandedHemisId.value = null
  expandedStaffId.value = null
  lastQuery.value = ''
}

function errorText(err: unknown, forbidden: string): string {
  return isForbidden(err) ? forbidden : extractApiError(err, p.value.loadError)
}

async function run() {
  window.clearTimeout(debounce)
  const q = query.value.trim()
  const seq = ++requestSeq
  if (q.length < 2) {
    reset()
    hint.value = q.length > 0 ? m.value.header.searchMinChars : ''
    loading.value = false
    return
  }
  hint.value = ''
  loading.value = true
  const [st, em] = await Promise.allSettled([searchStudents(q), searchHemisEmployees(q)])
  if (seq !== requestSeq) return

  students.value =
    st.status === 'fulfilled'
      ? { items: st.value.results, error: '', truncated: st.value.truncated, done: true }
      : { items: [], error: errorText(st.reason, p.value.studentForbidden), truncated: false, done: true }
  studentSource.value = st.status === 'fulfilled' ? st.value.source : null
  staff.value =
    em.status === 'fulfilled'
      ? { items: em.value.results, error: '', truncated: em.value.truncated, done: true }
      : { items: [], error: errorText(em.reason, p.value.staffForbidden), truncated: false, done: true }

  expandedHemisId.value = students.value.items.length === 1 ? students.value.items[0]!.hemisId : null
  expandedStaffId.value = staff.value.items.length === 1 ? staff.value.items[0]!.hemisId : null
  lastQuery.value = q
  loading.value = false

  // Joriy tabda hech narsa topilmasa, natijasi bor tabga o'tiladi.
  const current = tab.value === 'students' ? students.value : staff.value
  const other = tab.value === 'students' ? staff.value : students.value
  if (!current.items.length && other.items.length) {
    tab.value = tab.value === 'students' ? 'staff' : 'students'
  }
}

/** Bazada topilganidan keyin to'g'ridan-to'g'ri HEMIS'dan qayta qidirish (faqat talabalar). */
async function searchStudentsInHemis() {
  const q = lastQuery.value
  if (!q) return
  const seq = requestSeq
  hemisLoading.value = true
  try {
    const res = await searchStudents(q, { source: 'hemis' })
    if (seq !== requestSeq) return
    students.value = { items: res.results, error: '', truncated: res.truncated, done: true }
    studentSource.value = res.source
    expandedHemisId.value = res.results.length === 1 ? res.results[0]!.hemisId : null
  } catch (err) {
    if (seq !== requestSeq) return
    students.value = { ...students.value, error: errorText(err, p.value.studentForbidden) }
  } finally {
    hemisLoading.value = false
  }
}

function onInput() {
  window.clearTimeout(debounce)
  debounce = window.setTimeout(() => void run(), 400)
}

function clearQuery() {
  query.value = ''
  hint.value = ''
  ++requestSeq
  loading.value = false
  reset()
  inputEl.value?.focus()
}

function toggleStudent(hemisId: string) {
  expandedHemisId.value = expandedHemisId.value === hemisId ? null : hemisId
}

function toggleStaff(hemisId: string) {
  expandedStaffId.value = expandedStaffId.value === hemisId ? null : hemisId
}

function onKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape') emit('close')
}

const activeBucket = computed(() => (tab.value === 'students' ? students.value : staff.value))
const countLabel = (b: Bucket<unknown>) => (b.done && !b.error ? String(b.items.length) + (b.truncated ? '+' : '') : '')
const emptyText = computed(() =>
  tab.value === 'students' ? m.value.header.searchNotFound : p.value.staffNotFound,
)
const sourceText = computed(() => {
  if (tab.value !== 'students' || !studentSource.value) return ''
  return studentSource.value === 'hemis' ? p.value.sourceHemis : p.value.sourceLocal
})
const resultSummary = computed(() => {
  const b = activeBucket.value
  if (!b.done || b.error || !b.items.length) return ''
  const count = p.value.resultsCount.replace('{n}', String(b.items.length))
  return sourceText.value ? `${count} · ${sourceText.value}` : count
})

watch(
  () => props.open,
  async (isOpen) => {
    if (!isOpen) {
      window.removeEventListener('keydown', onKeydown)
      return
    }
    window.addEventListener('keydown', onKeydown)
    const initial = props.initialQuery?.trim() ?? ''
    if (initial && initial !== lastQuery.value) {
      query.value = initial
      if (props.initialTab) tab.value = props.initialTab
      void run()
    }
    await nextTick()
    inputEl.value?.focus()
    inputEl.value?.select()
  },
  { immediate: true },
)

onBeforeUnmount(() => {
  window.clearTimeout(debounce)
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <Teleport to="body">
    <div v-if="open" class="person-drawer-root">
      <div class="person-drawer-overlay" @click="emit('close')" />
      <aside class="person-drawer" role="dialog" aria-modal="true" :aria-label="p.title">
        <header class="person-drawer-head">
          <h2>{{ p.title }}</h2>
          <button type="button" class="person-drawer-close" :aria-label="p.close" @click="emit('close')">×</button>
        </header>

        <form class="person-drawer-search" role="search" @submit.prevent="run">
          <span class="person-drawer-search-icon" aria-hidden="true">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <circle cx="11" cy="11" r="7" /><path d="m20 20-3.5-3.5" />
            </svg>
          </span>
          <input
            ref="inputEl"
            v-model="query"
            class="person-drawer-input"
            type="text"
            :placeholder="p.placeholder"
            :aria-label="p.placeholder"
            autocomplete="off"
            @input="onInput"
          />
          <span v-if="loading" class="person-drawer-spinner" :aria-label="m.header.searching" />
          <button
            v-else-if="query"
            type="button"
            class="person-drawer-clear"
            :aria-label="p.clear"
            @click="clearQuery"
          >×</button>
        </form>
        <p class="person-drawer-hint" :class="{ 'is-warn': hint }">{{ hint || p.hint }}</p>

        <div class="person-drawer-tabs" role="tablist">
          <button
            type="button"
            role="tab"
            class="person-drawer-tab"
            :class="{ active: tab === 'students' }"
            :aria-selected="tab === 'students'"
            @click="tab = 'students'"
          >
            {{ p.tabStudents }}
            <span v-if="countLabel(students)" class="person-drawer-count">{{ countLabel(students) }}</span>
          </button>
          <button
            type="button"
            role="tab"
            class="person-drawer-tab"
            :class="{ active: tab === 'staff' }"
            :aria-selected="tab === 'staff'"
            @click="tab = 'staff'"
          >
            {{ p.tabStaff }}
            <span v-if="countLabel(staff)" class="person-drawer-count">{{ countLabel(staff) }}</span>
          </button>
        </div>

        <div class="person-drawer-body" :class="{ 'is-stale': loading && activeBucket.done }">
          <p v-if="!activeBucket.done && !loading" class="person-drawer-empty">{{ p.startHint }}</p>
          <p v-else-if="!activeBucket.done && loading" class="person-drawer-status">{{ m.header.searching }}</p>
          <p v-else-if="activeBucket.error" class="person-drawer-status person-drawer-error">{{ activeBucket.error }}</p>

          <template v-else>
            <p v-if="resultSummary" class="person-drawer-summary">{{ resultSummary }}</p>
            <p v-if="activeBucket.truncated" class="person-drawer-status">{{ m.header.tooManyResults }}</p>
            <p v-if="!activeBucket.items.length" class="person-drawer-status">{{ emptyText }}</p>

            <template v-if="tab === 'students'">
              <StudentSearchItem
                v-for="student in students.items"
                :key="student.hemisId"
                :student="student"
                :expanded="expandedHemisId === student.hemisId"
                @toggle="toggleStudent(student.hemisId)"
              />
              <button
                v-if="studentSource === 'local'"
                type="button"
                class="app-search-hemis-btn"
                :disabled="hemisLoading"
                @click="searchStudentsInHemis"
              >
                {{ hemisLoading ? m.header.searchingHemis : m.header.searchFromHemis }}
              </button>
            </template>

            <template v-else>
              <StaffSearchItem
                v-for="s in staff.items"
                :key="s.hemisId"
                :employee="s"
                :expanded="expandedStaffId === s.hemisId"
                @toggle="toggleStaff(s.hemisId)"
              />
            </template>
          </template>
        </div>
      </aside>
    </div>
  </Teleport>
</template>
