<script setup>
import { computed, watch, onBeforeUnmount } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useQuasar } from 'quasar'
import { useStudentsStore } from '../stores/students'
import { PASS_GRADE } from '../constants'

const route = useRoute()
const router = useRouter()
const $q = useQuasar()
const store = useStudentsStore()

const studentId = computed(() => Number(route.params.id))
const currentIndex = computed(() =>
  store.students.findIndex((s) => s.id === studentId.value)
)
const student = computed(() =>
  currentIndex.value >= 0 ? store.students[currentIndex.value] : null
)

const prevStudent = computed(() =>
  currentIndex.value > 0 ? store.students[currentIndex.value - 1] : null
)
const nextStudent = computed(() =>
  currentIndex.value >= 0 && currentIndex.value < store.students.length - 1
    ? store.students[currentIndex.value + 1]
    : null
)

function enrollmentLabel(status) {
  return (
    { active: 'Активен', leave: 'Академический отпуск', expelled: 'Отчислен' }[status] ||
    'Активен'
  )
}

function enrollmentColor(status) {
  return { active: 'positive', leave: 'warning', expelled: 'negative' }[status] || 'positive'
}

let redirectTimer = null

function clearRedirectTimer() {
  if (redirectTimer !== null) {
    clearTimeout(redirectTimer)
    redirectTimer = null
  }
}

watch(
  [() => store.loaded, student],
  ([isLoaded, found]) => {
    clearRedirectTimer()
    if (isLoaded && !found) {
      redirectTimer = setTimeout(() => {
        router.push('/students')
      }, 3000)
    }
  },
  { immediate: true }
)

onBeforeUnmount(clearRedirectTimer)

async function onBoostGrade() {
  if (!student.value) return
  const ok = await store.boostGrade(student.value.id, 5)
  $q.notify({
    type: ok ? 'positive' : 'negative',
    message: ok ? `Новая оценка: ${student.value.grade}` : store.error || 'Повторите позже',
  })
}

function goToStudent(id) {
  router.push({ name: 'student', params: { id } })
}
</script>

<template>
  <q-page padding>
    <q-btn
      flat
      icon="arrow_back"
      label="Назад к списку"
      :to="{ name: 'students' }"
      class="q-mb-md"
    />

    <q-spinner v-if="store.loading" color="primary" size="40px" />
    <div v-else-if="!store.loaded">Данные ещё не загружены.</div>
    <q-card v-else-if="student" flat bordered>
      <q-card-section class="q-gutter-xs">
        <div class="text-h5 q-mb-sm">{{ student.name }}</div>
        <div>ID: {{ student.id }}</div>
        <div>Группа: {{ student.group || '—' }}</div>
        <div>Дата поступления: {{ student.enrollmentDate || '—' }}</div>
        <div>Оценка: {{ student.grade }}</div>
        <div class="row q-gutter-sm q-mt-xs">
          <q-badge :color="student.grade >= PASS_GRADE ? 'positive' : 'negative'">
            {{ student.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал' }}
          </q-badge>
          <q-badge :color="enrollmentColor(student.status)">
            {{ enrollmentLabel(student.status) }}
          </q-badge>
        </div>
        <div v-if="student.status === 'expelled' && student.expelledReason" class="text-negative q-mt-sm">
          Причина отчисления: {{ student.expelledReason }}
        </div>
        <div v-if="student.status === 'leave' && student.leaveEndDate" class="text-warning q-mt-sm">
          Дата окончания отпуска: {{ student.leaveEndDate }}
        </div>
      </q-card-section>

      <q-card-actions>
        <q-btn
          color="primary"
          icon="trending_up"
          label="Повысить оценку на 5"
          :loading="store.saving"
          :disable="store.busy || student.grade >= 100"
          @click="onBoostGrade"
        />
        <q-space />
        <q-btn
          flat
          icon="chevron_left"
          label="Предыдущий"
          :disable="!prevStudent"
          @click="prevStudent && goToStudent(prevStudent.id)"
        />
        <q-btn
          flat
          icon-right="chevron_right"
          label="Следующий"
          :disable="!nextStudent"
          @click="nextStudent && goToStudent(nextStudent.id)"
        />
      </q-card-actions>
    </q-card>

    <q-banner v-else class="bg-negative text-white">
      Студент с ID {{ route.params.id }} не найден. Перенаправление к списку через 3 секунды...
    </q-banner>
  </q-page>
</template>
