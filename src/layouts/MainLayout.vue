<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useStudentsStore } from '../stores/students'
import { useAuthStore } from '../stores/auth'

const leftDrawerOpen = ref(false)
const store = useStudentsStore()
const auth = useAuthStore()
const router = useRouter()

const links = [
  { label: 'Главная', icon: 'home', to: '/', exact: true },
  { label: 'Студенты', icon: 'people', to: '/students', exact: false },
  { label: 'О проекте', icon: 'info', to: '/about', exact: false },
]

onMounted(() => {
  if (auth.isAuthenticated) {
    store.loadStudents()
  }
})

function onLogout() {
  auth.logout()
  router.push({ name: 'login' })
}
</script>

<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn
          flat
          round
          icon="menu"
          aria-label="Меню"
          @click="leftDrawerOpen = !leftDrawerOpen"
        />
        <q-toolbar-title>Управление студентами</q-toolbar-title>
        <div v-if="auth.isAuthenticated" class="row items-center q-gutter-sm">
          <span class="text-body2">{{ auth.user.name }}</span>
          <q-btn flat icon="logout" label="Выйти" @click="onLogout" />
        </div>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item
          v-for="link in links"
          :key="link.to"
          clickable
          v-ripple
          :to="link.to"
          :exact="link.exact"
          active-class="bg-green-1 text-primary"
        >
          <q-item-section avatar>
            <q-icon :name="link.icon" />
          </q-item-section>
          <q-item-section>{{ link.label }}</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <q-banner v-if="store.error" class="bg-red-1 text-negative">
        {{ store.error }}
        <template #action>
          <q-btn
            flat
            label="Повторить"
            :disable="store.busy"
            @click="store.loadStudents()"
          />
        </template>
      </q-banner>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
