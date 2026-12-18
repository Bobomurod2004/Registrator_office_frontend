<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { extractApiError } from '@/services/http'
import { searchStudents } from '@/services/hemisLookup'
import { searchHemisEmployees } from '@/services/staffLookup'
import { useAuthStore } from '@/stores/auth'
import { useLocaleStore } from '@/stores/locale'
import {
  previewKind,
  RESPONSE_FILE_EXTENSIONS,
  RESPONSE_FILE_MAX_BYTES,
  RESPONSE_FILES_MAX,
  useLeadershipAppealsStore,
  type AppealAttachment,
  type AppealDetail,
  type AppealPatch,
  type LeadershipRecipient,
} from '@/stores/leadershipAppeals'
import { formatDateTime } from '@/utils/formatDate'
import { staffDetailGroups } from '@/utils/staffDetail'
import { studentDetailGroups } from '@/utils/studentDetail'

/**
 * Bitta murojaat (o'ng panel). Komponent faqat foydalanuvchi murojaatni
 * tanlaganda mount qilinadi — `GET /appeals/{id}/` har chaqiruvda audit yozadi.
 *
 * Tuzilishi: bosqichlar → "Keyingi qadam" (har holatda bitta asosiy amal) →
 * yozishma (murojaat, ichki izohlar, hodisalar, javoblar bitta vaqt chizig'ida) →
 * javob/izoh oynasi. O'ngda murojaatchi, mas'ul va rahbar.
 * Rad etish yo'q: rahbariyat murojaatiga har doim javob beriladi.
 */
const props = defineProps<{
  appealId: number
  recipients: LeadershipRecipient[]
}>()

const emit = defineEmits<{
  changed: [detail: AppealDetail]
  searchPerson: [query: string, tab: 'students' | 'staff']
}>()

/** Murojaatchini shaxs qidiruvida ochish: HEMIS ID bo'lsa u bo'yicha (aniq), aks holda ism bo'yicha. */
function searchApplicant() {
  const d = detail.value
  if (!d || d.isAnonymous || !d.applicant) return
  const q = d.applicant.hemisId || d.applicant.fullName || d.applicantDisplay
  if (!q) return
  const tab = d.applicantType === 'teacher' || d.applicantType === 'staff' ? 'staff' : 'students'
  emit('searchPerson', q, tab)
}

const authStore = useAuthStore()
const localeStore = useLocaleStore()
const store = useLeadershipAppealsStore()
const m = computed(() => localeStore.m.leadership)
const f = computed(() => localeStore.m.leadership.flow)

const detail = ref<AppealDetail | null>(null)
const loading = ref(false)
const loadError = ref('')
const actionError = ref('')
const busy = ref(false)
const showPicker = ref(false)

// --- Javob/izoh oynasi ---
const composerTab = ref<'reply' | 'note'>('reply')
const draft = ref('')
const confirming = ref(false)
const composerEl = ref<HTMLElement | null>(null)
const draftEl = ref<HTMLTextAreaElement | null>(null)
const pendingFiles = ref<File[]>([])
const fileError = ref('')
const fileInput = ref<HTMLInputElement | null>(null)
const fileAccept = RESPONSE_FILE_EXTENSIONS.map((e) => `.${e}`).join(',')

// --- Fayllar ---
const preview = ref<{ attachment: AppealAttachment; url: string; kind: 'image' | 'pdf' } | null>(null)
const previewLoadingId = ref<number | null>(null)
const downloadingId = ref<number | null>(null)
const downloadError = ref('')

// --- Murojaatchining HEMIS ma'lumotlari ---
const hemisGroups = ref<{ title: string; items: { label: string; value: string }[] }[]>([])
const hemisLoading = ref(false)
const hemisMissing = ref(false)
/** HEMIS'dagi rasm (talaba yoki xodim). Yuklanmasa harf-avatar qoladi. */
const hemisPhoto = ref<string | null>(null)
const photoFailed = ref(false)
const applicantPhoto = computed(() =>
  hemisPhoto.value && !photoFailed.value && !detail.value?.isAnonymous ? hemisPhoto.value : null,
)

const status = computed(() => detail.value?.status ?? 'new')
const isNew = computed(() => status.value === 'new')
const isReview = computed(() => status.value === 'in_review')
const isAnswered = computed(() => status.value === 'answered')
const isClosed = computed(() => status.value === 'closed' || status.value === 'rejected')

const recipient = computed(() => {
  const d = detail.value
  if (!d || d.recipientId == null) return null
  return props.recipients.find((r) => r.id === d.recipientId) ?? null
})
const handlerOptions = computed(() => recipient.value?.handlers ?? [])
const myId = computed(() => Number(authStore.session?.id) || null)

/**
 * O'zini mas'ul qilib biriktirish mumkinmi. Backend faqat shu rahbarning mas'ulini
 * (yoki SuperAdmin'ni) qabul qiladi. Oddiy mas'ul rahbarlar ro'yxatini ola olmaydi
 * (403) — u holda murojaatni ko'rayotganining o'zi uning mas'ul ekanini bildiradi.
 */
const canTakeSelf = computed(() => {
  if (!myId.value) return false
  if (authStore.isSuperAdmin) return true
  if (!recipient.value) return true
  return handlerOptions.value.some((h) => h.id === myId.value)
})

const submissionFiles = computed(() => detail.value?.attachments.filter((a) => a.direction !== 'response') ?? [])
const responseFiles = computed(() => detail.value?.attachments.filter((a) => a.direction === 'response') ?? [])
const remainingSlots = computed(() => Math.max(0, RESPONSE_FILES_MAX - responseFiles.value.length))
const canSubmit = computed(() =>
  composerTab.value === 'note' ? Boolean(draft.value.trim()) : Boolean(draft.value.trim()) || pendingFiles.value.length > 0,
)

/** Bosqichlar: qabul qilish → ko'rib chiqish → javob yuborish → yopish. */
const steps = computed(() => {
  const done = isNew.value ? 0 : isReview.value ? 1 : isAnswered.value ? 3 : 4
  const labels = [f.value.steps.accept, f.value.steps.review, f.value.steps.answer, f.value.steps.close]
  return labels.map((label, index) => ({
    label,
    state: index < done ? 'done' : index === done ? 'current' : 'todo',
  }))
})

const next = computed(() => {
  if (isNew.value) {
    return { tone: 'new', title: f.value.newTitle, body: canTakeSelf.value ? f.value.newBodySelf : f.value.newBody }
  }
  if (isReview.value) return { tone: 'review', title: f.value.reviewTitle, body: f.value.reviewBody }
  if (isAnswered.value) return { tone: 'answered', title: f.value.answeredTitle, body: f.value.answeredBody }
  return { tone: 'closed', title: f.value.closedTitle, body: f.value.closedBody }
})

function statusLabel(value: string): string {
  return (m.value.statuses as Record<string, string>)[value] ?? value
}

function applicantTypeLabel(type: string): string {
  return (m.value.applicantTypes as Record<string, string>)[type] ?? type
}

function formatDate(iso: string | null | undefined): string {
  return iso ? formatDateTime(iso, localeStore.locale) : '—'
}

function fileSize(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`
  if (bytes < 1024 * 1024) return `${Math.round(bytes / 1024)} KB`
  return `${(bytes / (1024 * 1024)).toFixed(1)} MB`
}

function personName(name: string | null | undefined): string {
  if (!name) return '—'
  return name === authStore.session?.name ? f.value.you : name
}

const applicantName = computed(() => {
  const d = detail.value
  if (!d) return ''
  if (d.isAnonymous || !d.applicant) return d.applicantDisplay || m.value.anonymous
  return d.applicant.fullName || d.applicantDisplay || applicantTypeLabel(d.applicantType)
})

const applicantInitials = computed(() => {
  if (!detail.value || detail.value.isAnonymous || !detail.value.applicant) return '?'
  const parts = applicantName.value.split(/\s+/).filter(Boolean)
  return parts.slice(0, 2).map((p) => p[0]!.toUpperCase()).join('') || '?'
})

// --- Yozishma (vaqt chizig'i) ---

interface TimelineItem {
  key: string
  kind: 'in' | 'out' | 'note' | 'event'
  who: string
  at: string | null
  text: string
  files: AppealAttachment[]
}

const timeline = computed<TimelineItem[]>(() => {
  const d = detail.value
  if (!d) return []
  const items: TimelineItem[] = []
  let hasResponseNote = false

  d.notes.forEach((note, index) => {
    const key = `n${index}`
    if (note.kind === 'note') {
      items.push({ key, kind: 'note', who: personName(note.authorName), at: note.createdAt, text: note.text, files: [] })
    } else if (note.kind === 'response') {
      hasResponseNote = true
      items.push({ key, kind: 'out', who: personName(note.authorName), at: note.createdAt, text: note.text, files: [] })
    } else if (note.kind === 'status_change') {
      let text = ''
      if (note.newValue === 'in_review') {
        text = note.oldValue === 'new' ? f.value.eventInReview : f.value.eventReopened
      } else if (note.newValue === 'closed') {
        text = f.value.eventClosed
      }
      // "Javob berildi" holati javob pufakchasining o'zidan ko'rinadi.
      if (text) items.push({ key, kind: 'event', who: personName(note.authorName), at: note.createdAt, text, files: [] })
    } else if (note.kind === 'assignment') {
      const id = Number(note.newValue) || null
      const name = id
        ? handlerOptions.value.find((h) => h.id === id)?.fullName ||
          (id === d.assignedTo ? d.assignedToName : null) ||
          (id === myId.value ? authStore.session?.name : null) ||
          `#${id}`
        : null
      const text = name ? f.value.eventAssigned.replace('{name}', personName(name)) : f.value.eventUnassigned
      // O'zini biriktirgan bo'lsa, muallif takrorlanmaydi ("Mas'ul: Siz · Siz").
      const author = personName(note.authorName)
      const who = name && personName(name) === author ? '' : author
      items.push({ key, kind: 'event', who, at: note.createdAt, text, files: [] })
    }
  })

  // Eski yozuvlarda javob jurnalda bo'lmasligi mumkin — `response` maydonidan olinadi.
  if (!hasResponseNote && d.response) {
    items.push({ key: 'resp', kind: 'out', who: personName(d.assignedToName), at: d.respondedAt, text: d.response, files: [] })
  }

  const time = (iso: string | null) => (iso ? new Date(iso).getTime() : 0)
  items.sort((a, b) => time(a.at) - time(b.at))

  // Javob fayllari o'zidan oldingi (10 daqiqa ichidagi) javobga qo'shiladi, aks holda alohida.
  const files = [...responseFiles.value].sort((a, b) => time(a.createdAt) - time(b.createdAt))
  for (const file of files) {
    const t = time(file.createdAt)
    const host = [...items].reverse().find((it) => it.kind === 'out' && time(it.at) <= t + 1000)
    if (host && t - time(host.at) < 10 * 60 * 1000) {
      host.files.push(file)
    } else {
      items.push({ key: `f${file.id}`, kind: 'out', who: '', at: file.createdAt, text: '', files: [file] })
      items.sort((a, b) => time(a.at) - time(b.at))
    }
  }

  return [
    { key: 'in', kind: 'in', who: applicantName.value, at: d.createdAt, text: d.text, files: submissionFiles.value },
    ...items,
  ]
})

// --- Yuklash ---

async function loadHemis(d: AppealDetail) {
  hemisGroups.value = []
  hemisMissing.value = false
  hemisPhoto.value = null
  photoFailed.value = false
  const hemisId = d.applicant?.hemisId
  if (!hemisId || d.isAnonymous) return
  const msgs = localeStore.m
  hemisLoading.value = true
  try {
    if (d.applicantType === 'student') {
      const res = await searchStudents(hemisId, { limit: 5 })
      const hit = res.results.find((r) => r.hemisId === hemisId) ?? null
      if (hit) {
        hemisGroups.value = studentDetailGroups(hit, msgs)
        hemisPhoto.value = hit.photoUrl || null
      } else hemisMissing.value = true
    } else if (d.applicantType === 'teacher' || d.applicantType === 'staff') {
      const res = await searchHemisEmployees(hemisId, 5)
      const hit = res.results.find((r) => r.hemisId === hemisId) ?? null
      if (hit) {
        hemisGroups.value = staffDetailGroups(hit, msgs)
        hemisPhoto.value = hit.imageUrl || null
      } else hemisMissing.value = true
    }
  } catch {
    // HEMIS qidiruvi ishlamasa (403, tarmoq) — asosiy ma'lumotlar baribir ko'rinadi.
    hemisMissing.value = true
  } finally {
    hemisLoading.value = false
  }
}

/** Murojaatchi haqida backend bergan asosiy ma'lumotlar (HEMIS'dan oldin, darhol). */
const basicGroups = computed(() => {
  const d = detail.value
  const a = d?.applicant
  if (!d || !a || d.isAnonymous) return []
  const basic: { label: string; value: string }[] = []
  if (a.hemisId) basic.push({ label: m.value.hemisId, value: a.hemisId })
  if (a.phone) basic.push({ label: m.value.phone, value: a.phoneVerified ? `${a.phone} ✓` : a.phone })
  for (const [key, value] of Object.entries(a.details ?? {})) {
    basic.push({ label: (m.value.detailFields as Record<string, string>)[key] ?? key, value })
  }
  const groups = basic.length ? [{ title: f.value.basicInfo, items: basic }] : []
  if (a.childInfo) groups.push({ title: f.value.child, items: [{ label: m.value.childInfo, value: a.childInfo }] })
  return groups
})

/** Asosiy + HEMIS guruhlari; HEMIS'dagi asosiy blokda bor maydonlar (masalan telefon) takrorlanmaydi. */
const applicantGroups = computed(() => {
  const seen = new Set(basicGroups.value.flatMap((g) => g.items.map((x) => x.label)))
  const extra = hemisGroups.value
    .map((g) => ({ ...g, items: g.items.filter((x) => !seen.has(x.label)) }))
    .filter((g) => g.items.length)
  return [...basicGroups.value, ...extra]
})

async function load() {
  closePreview()
  pendingFiles.value = []
  fileError.value = ''
  draft.value = ''
  confirming.value = false
  showPicker.value = false
  composerTab.value = 'reply'
  loading.value = true
  loadError.value = ''
  actionError.value = ''
  try {
    detail.value = await store.fetchAppeal(props.appealId)
    void loadHemis(detail.value)
  } catch (err) {
    loadError.value = extractApiError(err, m.value.detailError)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  void load()
  window.addEventListener('keydown', onKeydown)
})
watch(() => props.appealId, load)
onBeforeUnmount(() => {
  closePreview()
  window.removeEventListener('keydown', onKeydown)
})

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && preview.value) closePreview()
}

// --- Amallar ---

async function patch(payload: AppealPatch): Promise<boolean> {
  busy.value = true
  actionError.value = ''
  try {
    detail.value = await store.patchAppeal(props.appealId, payload)
    showPicker.value = false
    emit('changed', detail.value)
    return true
  } catch (err) {
    actionError.value = extractApiError(err, m.value.actionError)
    return false
  } finally {
    busy.value = false
  }
}

/** Qabul qilish: holat "ko'rib chiqilmoqda", imkon bo'lsa o'zi mas'ul bo'ladi. */
function accept() {
  const payload: AppealPatch = { status: 'in_review' }
  if (canTakeSelf.value && myId.value && !detail.value?.assignedTo) payload.assigned_to = myId.value
  void patch(payload)
}

function assignTo(handlerId: number) {
  const payload: AppealPatch = { assigned_to: handlerId }
  if (isNew.value) payload.status = 'in_review'
  void patch(payload)
}

function closeAppeal() {
  void patch({ status: 'closed' })
}

function reopen() {
  void patch({ status: 'in_review' })
}

async function goToReply() {
  composerTab.value = 'reply'
  confirming.value = false
  await nextTick()
  composerEl.value?.scrollIntoView({ behavior: 'smooth', block: 'center' })
  draftEl.value?.focus({ preventScroll: true })
}

function submitComposer() {
  if (!canSubmit.value) return
  if (composerTab.value === 'note') void saveNote()
  else confirming.value = true
}

async function saveNote() {
  const text = draft.value.trim()
  if (!text) return
  busy.value = true
  actionError.value = ''
  try {
    detail.value = await store.addNote(props.appealId, text)
    draft.value = ''
  } catch (err) {
    actionError.value = extractApiError(err, m.value.actionError)
  } finally {
    busy.value = false
  }
}

/**
 * Javob: avval matn (PATCH — backend holatni o'zi "javob berildi" qiladi), so'ng
 * fayllar navbat bilan. Yangi murojaatda bo'lsa, shu bilan qabul ham qilinadi.
 * Faqat fayl yuborilsa, holat alohida "javob berildi" qilinadi.
 */
async function sendReply() {
  const text = draft.value.trim()
  confirming.value = false
  if (!text && !pendingFiles.value.length) return
  busy.value = true
  actionError.value = ''
  const wasOpen = isNew.value || isReview.value
  const hadFiles = pendingFiles.value.length > 0
  try {
    if (text) {
      const payload: AppealPatch = { response: text }
      if (canTakeSelf.value && myId.value && !detail.value?.assignedTo) payload.assigned_to = myId.value
      detail.value = await store.patchAppeal(props.appealId, payload)
      draft.value = ''
    }
    while (pendingFiles.value.length) {
      await store.uploadResponseFile(props.appealId, pendingFiles.value[0]!)
      pendingFiles.value = pendingFiles.value.slice(1)
    }
    if (!text && wasOpen) {
      const payload: AppealPatch = { status: 'answered' }
      if (canTakeSelf.value && myId.value && !detail.value?.assignedTo) payload.assigned_to = myId.value
      await store.patchAppeal(props.appealId, payload)
    }
  } catch (err) {
    actionError.value = extractApiError(err, m.value.actionError)
  } finally {
    // Yuklangan fayllar ko'rinishi uchun tafsilot faqat fayl yuborilganda qayta olinadi
    // (har GET audit jurnaliga yoziladi).
    try {
      if (hadFiles) detail.value = await store.fetchAppeal(props.appealId)
      if (detail.value) emit('changed', detail.value)
    } catch {
      /* xato yuqorida ko'rsatilgan */
    }
    busy.value = false
  }
}

function openFilePicker() {
  fileInput.value?.click()
}

/** Tur, hajm va soni brauzerda tekshiriladi (backend ham tekshiradi). */
function onFilesPicked(event: Event) {
  const input = event.target as HTMLInputElement
  const picked = Array.from(input.files ?? [])
  input.value = ''
  fileError.value = ''
  for (const file of picked) {
    const ext = file.name.includes('.') ? file.name.split('.').pop()!.toLowerCase() : ''
    if (!RESPONSE_FILE_EXTENSIONS.includes(ext)) {
      fileError.value = m.value.fileTypeError.replace('{name}', file.name)
      continue
    }
    if (file.size > RESPONSE_FILE_MAX_BYTES) {
      fileError.value = m.value.fileSizeError.replace('{name}', file.name)
      continue
    }
    if (pendingFiles.value.length >= remainingSlots.value) {
      fileError.value = m.value.fileLimitError.replace('{max}', String(RESPONSE_FILES_MAX))
      break
    }
    pendingFiles.value = [...pendingFiles.value, file]
  }
}

function removePending(index: number) {
  pendingFiles.value = pendingFiles.value.filter((_, i) => i !== index)
}

/** Faylni ochib ko'rish (rasm/PDF). Har bir ochish backend audit jurnaliga yoziladi. */
async function openPreview(attachment: AppealAttachment) {
  const kind = previewKind(attachment.extension)
  if (!kind) return download(attachment)
  previewLoadingId.value = attachment.id
  downloadError.value = ''
  try {
    const url = await store.fetchAttachmentUrl(props.appealId, attachment)
    closePreview()
    preview.value = { attachment, url, kind }
  } catch (err) {
    downloadError.value = extractApiError(err, m.value.downloadError)
  } finally {
    previewLoadingId.value = null
  }
}

function closePreview() {
  if (preview.value) URL.revokeObjectURL(preview.value.url)
  preview.value = null
}

function downloadFromPreview() {
  if (!preview.value) return
  void store.downloadAttachment(props.appealId, preview.value.attachment, preview.value.url)
}

async function download(attachment: AppealAttachment) {
  downloadingId.value = attachment.id
  downloadError.value = ''
  try {
    await store.downloadAttachment(props.appealId, attachment)
  } catch (err) {
    downloadError.value = extractApiError(err, m.value.downloadError)
  } finally {
    downloadingId.value = null
  }
}

function fileKind(attachment: AppealAttachment): string {
  return previewKind(attachment.extension) ?? 'file'
}
</script>

<template>
  <div class="lx-detail">
    <p v-if="loading" class="lx-muted">{{ m.detailLoading }}</p>
    <p v-else-if="loadError" class="form-error">{{ loadError }}</p>

    <template v-else-if="detail">
      <header class="lx-head">
        <span class="lx-head-meta">
          <span class="lx-code">{{ detail.trackingCode }}</span>
          <span class="lx-status" :class="`is-${detail.status}`">{{ statusLabel(detail.status) }}</span>
        </span>
        <h2 class="lx-head-title">{{ detail.subject || '—' }}</h2>
        <span class="lx-head-sub">
          {{ f.toRecipient.replace('{name}', detail.recipientPosition || detail.recipientName) }} ·
          {{ applicantTypeLabel(detail.applicantType) }} · {{ formatDate(detail.createdAt) }}
        </span>
      </header>

      <ol class="lx-steps" :aria-label="m.filterStatus">
        <li v-for="(step, index) in steps" :key="index" class="lx-step" :class="`is-${step.state}`">
          <span class="lx-step-bar" />
          <span class="lx-step-label">
            <span class="lx-step-dot">{{ step.state === 'done' ? '✓' : index + 1 }}</span>
            {{ step.label }}
          </span>
        </li>
      </ol>

      <div class="lx-next" :class="`is-${next.tone}`">
        <div class="lx-next-text">
          <span class="lx-next-kicker">{{ f.nextStep }}</span>
          <strong class="lx-next-title">{{ next.title }}</strong>
          <span class="lx-next-body">{{ next.body }}</span>
        </div>
        <div class="lx-next-actions">
          <template v-if="isNew">
            <button type="button" class="lx-btn lx-btn-primary" :disabled="busy" @click="accept">
              {{ canTakeSelf ? f.acceptSelf : f.accept }}
            </button>
            <button
              v-if="handlerOptions.length"
              type="button"
              class="lx-btn lx-btn-ghost"
              :disabled="busy"
              :aria-expanded="showPicker"
              @click="showPicker = !showPicker"
            >
              {{ f.assignOther }}
            </button>
          </template>
          <button v-else-if="isReview" type="button" class="lx-btn lx-btn-primary" @click="goToReply">
            {{ f.goToReply }}
          </button>
          <template v-else-if="isAnswered">
            <button type="button" class="lx-btn lx-btn-success" :disabled="busy" @click="closeAppeal">
              {{ f.closeAppeal }}
            </button>
            <button type="button" class="lx-btn lx-btn-ghost" @click="goToReply">{{ f.extraReply }}</button>
          </template>
          <button v-else type="button" class="lx-btn lx-btn-ghost" :disabled="busy" @click="reopen">
            {{ f.reopen }}
          </button>
        </div>
        <div v-if="showPicker && handlerOptions.length" class="lx-picker">
          <span class="lx-muted">{{ f.handlersOf }}</span>
          <div class="lx-picker-list">
            <button
              v-for="h in handlerOptions"
              :key="h.id"
              type="button"
              class="lx-picker-item"
              :class="{ 'is-current': detail.assignedTo === h.id }"
              :disabled="busy || detail.assignedTo === h.id"
              @click="assignTo(h.id)"
            >
              {{ personName(h.fullName || `#${h.id}`) }}
            </button>
          </div>
        </div>
      </div>

      <p v-if="actionError" class="form-error" role="alert">{{ actionError }}</p>

      <div class="lx-body">
        <div class="lx-conversation">
          <span class="lx-section-label">{{ f.conversation }}</span>

          <div v-for="item in timeline" :key="item.key" class="lx-tl" :class="`is-${item.kind}`">
            <span v-if="item.kind === 'event'" class="lx-event">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true"><path d="M20 6 9 17l-5-5" /></svg>
              {{ item.text }}<template v-if="item.who"> · {{ item.who }}</template> · {{ formatDate(item.at) }}
            </span>

            <template v-else>
              <span class="lx-bubble-meta">
                <strong v-if="item.kind === 'out' && item.who">{{ f.replyAuthor.replace('{name}', item.who) }}</strong>
                <strong v-else-if="item.kind === 'out'">{{ f.replyFiles }}</strong>
                <strong v-else>{{ item.who }}</strong>
                · {{ formatDate(item.at) }}
                <span v-if="item.kind === 'note'" class="lx-note-flag">
                  <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><rect x="5" y="11" width="14" height="10" rx="2" /><path d="M8 11V7a4 4 0 0 1 8 0v4" /></svg>
                  {{ f.internalNote }}
                </span>
              </span>
              <div v-if="item.text || item.kind === 'in'" class="lx-bubble">
                <span v-if="item.kind === 'in'" class="lx-bubble-kicker">{{ m.textTitle }}</span>
                <p class="lx-bubble-text">{{ item.text || '—' }}</p>
              </div>
              <ul v-if="item.files.length" class="lx-files">
                <li v-for="att in item.files" :key="att.id" class="lx-file">
                  <span class="lx-file-icon" :class="`is-${fileKind(att)}`">{{ att.extension.toUpperCase() }}</span>
                  <span class="lx-file-info">
                    <span class="lx-file-name">{{ att.displayName }}</span>
                    <span class="lx-muted">{{ fileSize(att.size) }}</span>
                  </span>
                  <button
                    v-if="fileKind(att) !== 'file'"
                    type="button"
                    class="lx-btn lx-btn-soft lx-btn-sm"
                    :disabled="previewLoadingId === att.id"
                    @click="openPreview(att)"
                  >
                    {{ previewLoadingId === att.id ? m.opening : m.view }}
                  </button>
                  <button
                    type="button"
                    class="lx-btn lx-btn-ghost lx-btn-sm"
                    :disabled="downloadingId === att.id"
                    :aria-label="`${m.download}: ${att.displayName}`"
                    @click="download(att)"
                  >
                    {{ m.download }}
                  </button>
                </li>
              </ul>
              <p v-if="item.kind === 'in' && !item.files.length" class="lx-muted">{{ m.noAttachments }}</p>
            </template>
          </div>
          <p v-if="downloadError" class="form-error">{{ downloadError }}</p>

          <div ref="composerEl" class="lx-composer" :class="{ 'is-note': composerTab === 'note' }">
            <p v-if="isClosed" class="lx-composer-closed">{{ f.closedComposer }}</p>
            <template v-else>
              <div class="lx-composer-tabs" role="tablist">
                <button
                  type="button"
                  role="tab"
                  :aria-selected="composerTab === 'reply'"
                  :class="{ 'is-active': composerTab === 'reply' }"
                  @click="composerTab = 'reply'; confirming = false"
                >
                  {{ f.tabReply }}
                </button>
                <button
                  type="button"
                  role="tab"
                  :aria-selected="composerTab === 'note'"
                  :class="{ 'is-active': composerTab === 'note' }"
                  @click="composerTab = 'note'; confirming = false"
                >
                  {{ f.tabNote }}
                </button>
              </div>

              <form v-if="!confirming" class="lx-composer-body" @submit.prevent="submitComposer">
                <span class="lx-composer-hint">
                  {{
                    composerTab === 'note'
                      ? f.noteHint
                      : isNew
                        ? canTakeSelf
                          ? f.replyHintNewSelf
                          : f.replyHintNew
                        : f.replyHint
                  }}
                </span>
                <label class="lx-sr" for="lx-draft">{{ composerTab === 'note' ? f.tabNote : f.tabReply }}</label>
                <textarea
                  id="lx-draft"
                  ref="draftEl"
                  v-model="draft"
                  class="lx-textarea"
                  rows="4"
                  :placeholder="composerTab === 'note' ? m.notePlaceholder : m.responsePlaceholder"
                />

                <template v-if="composerTab === 'reply'">
                  <input
                    ref="fileInput"
                    type="file"
                    class="lx-hidden-input"
                    multiple
                    :accept="fileAccept"
                    @change="onFilesPicked"
                  />
                  <ul v-if="pendingFiles.length" class="lx-pending">
                    <li v-for="(file, index) in pendingFiles" :key="`${file.name}-${index}`">
                      <span class="lx-file-name">{{ file.name }}</span>
                      <span class="lx-muted">{{ fileSize(file.size) }}</span>
                      <button
                        type="button"
                        class="lx-pending-remove"
                        :disabled="busy"
                        :aria-label="m.removeFile"
                        @click="removePending(index)"
                      >
                        ×
                      </button>
                    </li>
                  </ul>
                  <span class="lx-muted">{{ m.fileHint.replace('{left}', String(remainingSlots - pendingFiles.length)) }}</span>
                  <p v-if="fileError" class="form-error">{{ fileError }}</p>
                </template>

                <div class="lx-composer-actions">
                  <button
                    v-if="composerTab === 'reply'"
                    type="button"
                    class="lx-btn lx-btn-ghost"
                    :disabled="busy || pendingFiles.length >= remainingSlots"
                    @click="openFilePicker"
                  >
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="m21 11-8.5 8.5a5 5 0 0 1-7-7L14 4a3.5 3.5 0 0 1 5 5l-8.5 8.5a2 2 0 0 1-3-3L15 7" /></svg>
                    {{ m.attachFile }}
                  </button>
                  <button
                    type="submit"
                    class="lx-btn"
                    :class="composerTab === 'note' ? 'lx-btn-note' : 'lx-btn-primary'"
                    :disabled="busy || !canSubmit"
                  >
                    {{
                      busy
                        ? m.sending
                        : composerTab === 'note'
                          ? f.saveNote
                          : isNew
                            ? f.acceptAndSend
                            : m.sendResponse
                    }}
                  </button>
                </div>
              </form>

              <div v-else class="lx-confirm" role="alertdialog" :aria-label="f.previewTitle">
                <strong>{{ f.previewTitle }}</strong>
                <span class="lx-muted">{{ f.previewHint }}</span>
                <div class="lx-bot-preview">
                  <span class="lx-bot-head">{{ detail.trackingCode }}</span>
                  <span class="lx-bubble-text">{{ draft.trim() || f.previewOnlyFiles }}</span>
                  <span v-if="pendingFiles.length" class="lx-muted">
                    {{ f.previewFiles.replace('{count}', String(pendingFiles.length)) }}:
                    {{ pendingFiles.map((x) => x.name).join(', ') }}
                  </span>
                </div>
                <div class="lx-composer-actions">
                  <button type="button" class="lx-btn lx-btn-ghost" @click="confirming = false">{{ f.edit }}</button>
                  <button type="button" class="lx-btn lx-btn-primary" :disabled="busy" @click="sendReply">
                    {{ m.confirmSend }}
                  </button>
                </div>
              </div>
            </template>
          </div>
        </div>

        <aside class="lx-side">
          <section class="lx-card">
            <div class="lx-card-head">
              <span class="lx-section-label">{{ m.applicantTitle }}</span>
              <button
                v-if="!detail.isAnonymous && detail.applicant"
                type="button"
                class="lx-btn lx-btn-soft lx-btn-sm"
                @click="searchApplicant"
              >
                {{ localeStore.m.person.searchApplicant }}
              </button>
            </div>
            <div class="lx-person">
              <img
                v-if="applicantPhoto"
                class="lx-avatar lx-avatar-photo"
                :src="applicantPhoto"
                :alt="applicantName"
                @error="photoFailed = true"
              />
              <span v-else class="lx-avatar lx-avatar-lg" :class="{ 'is-anon': applicantInitials === '?' }" aria-hidden="true">
                {{ applicantInitials }}
              </span>
              <span class="lx-person-text">
                <strong>{{ applicantName }}</strong>
                <span class="lx-muted">{{ applicantTypeLabel(detail.applicantType) }}</span>
              </span>
            </div>
            <p v-if="detail.isAnonymous || !detail.applicant" class="lx-anon">{{ f.anonNotice }}</p>
            <template v-else>
              <div v-for="group in applicantGroups" :key="group.title" class="lx-kv-group">
                <span class="lx-kv-title">{{ group.title }}</span>
                <div v-for="row in group.items" :key="row.label" class="lx-kv">
                  <span class="lx-kv-label">{{ row.label }}</span>
                  <span class="lx-kv-value">{{ row.value }}</span>
                </div>
              </div>
              <p v-if="hemisLoading" class="lx-muted">{{ f.hemisLoading }}</p>
              <p v-else-if="hemisGroups.length" class="lx-muted">{{ f.hemisSource }}</p>
              <p v-else-if="hemisMissing" class="lx-muted">{{ f.hemisNotFound }}</p>
            </template>
          </section>

          <section class="lx-card">
            <span class="lx-section-label">{{ m.assignedTo }}</span>
            <div class="lx-card-row">
              <strong :class="{ 'lx-text-warn': !detail.assignedToName }">
                {{ detail.assignedToName ? personName(detail.assignedToName) : m.notAssigned }}
              </strong>
              <button
                v-if="handlerOptions.length && !isClosed"
                type="button"
                class="lx-btn lx-btn-soft lx-btn-sm"
                :aria-expanded="showPicker"
                @click="showPicker = !showPicker"
              >
                {{ f.change }}
              </button>
            </div>
            <p v-if="recipient && !recipient.handlers.length" class="lx-muted">{{ m.noHandlers }}</p>
          </section>

          <section class="lx-card">
            <span class="lx-section-label">{{ f.sentTo }}</span>
            <strong>{{ detail.recipientPosition || detail.recipientName }}</strong>
            <span v-if="detail.recipientPosition" class="lx-muted">{{ detail.recipientName }}</span>
          </section>
        </aside>
      </div>
    </template>

    <Teleport to="body">
      <div v-if="preview" class="lap-preview-backdrop" @click.self="closePreview">
        <div class="lap-preview" role="dialog" aria-modal="true" :aria-label="preview.attachment.displayName">
          <header class="lap-preview-head">
            <span class="lap-preview-title">
              <strong>{{ preview.attachment.displayName }}</strong>
              <span class="lap-meta">{{ fileSize(preview.attachment.size) }}</span>
            </span>
            <button type="button" class="appeal-btn" @click="downloadFromPreview">{{ m.download }}</button>
            <button type="button" class="lap-preview-close" :aria-label="m.close" @click="closePreview">×</button>
          </header>
          <div class="lap-preview-body">
            <img v-if="preview.kind === 'image'" :src="preview.url" :alt="preview.attachment.displayName" />
            <iframe v-else :src="preview.url" :title="preview.attachment.displayName" />
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>
