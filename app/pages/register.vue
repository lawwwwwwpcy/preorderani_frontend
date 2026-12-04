<script setup lang="ts">
import type { Role } from '~/types/user'

definePageMeta({ layout: 'auth', middleware: ['guest'] })
useHead({ title: 'Create account · PreOrderAni' })

const route = useRoute()
const { store } = useAuth()
const toast = useToast()

const fullName = ref('')
const email = ref('')
const password = ref('')
const role = ref<Role>(route.query.role === 'farmer' ? 'farmer' : 'consumer')
const errors = reactive({ fullName: '', email: '', password: '', form: '' })
const loading = ref(false)

const validate = () => {
  errors.fullName = fullName.value.trim() ? '' : 'Please enter your full name.'
  errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value.trim()) ? '' : 'Please enter a valid email address.'
  errors.password = password.value.length >= 8 ? '' : 'Use at least 8 characters.'
  errors.form = ''
  return !errors.fullName && !errors.email && !errors.password
}

const submit = async () => {
  if (!validate()) return
  loading.value = true
  try {
    const user = await store.register({ fullName: fullName.value, email: email.value, password: password.value, role: role.value })
    toast.success(`Your ${user.role} account was created successfully.`)
    await navigateTo({ path: '/login', query: { registered: user.accountId, registeredRole: user.role, email: user.email } })
  } catch (e) {
    errors.form = e instanceof Error ? e.message : 'Could not create your account.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="signup-screen">
    <AuthNavbar />
    <main class="signup-layout">
      <AuthStory />
      <section class="signup-panel">
        <div class="signup-form">
          <button type="button" class="signup-back" @click="navigateTo('/')">←&nbsp; Back to home</button>
          <div class="signup-heading">
            <span>Start growing with us</span>
            <h1>Let’s get you started.</h1>
            <p>Create your account and connect with your local harvest.</p>
          </div>
          <form class="form-stack" novalidate @submit.prevent="submit">
            <AppInput v-model="fullName" label="Full name" placeholder="Enter your full name" autocomplete="name" :error="errors.fullName" />
            <AppInput v-model="email" label="Email address" type="email" placeholder="you@example.com" autocomplete="email" :error="errors.email" />
            <AppInput v-model="password" label="Password" type="password" placeholder="Create a password" autocomplete="new-password" :error="errors.password" />
            <AppSelect v-model="role" label="I am a" :options="[{ label: 'Consumer', value: 'consumer' }, { label: 'Farmer', value: 'farmer' }]" />
            <p v-if="errors.form" class="field-error form-level" role="alert">{{ errors.form }}</p>
            <AppButton type="submit" class="full" :loading="loading">Create your account <span aria-hidden="true">→</span></AppButton>
            <div class="auth-bottom">Already have an account? <button type="button" @click="navigateTo('/login')">Log in</button></div>
          </form>
          <p class="signup-terms">By continuing, you agree to support a more connected local food community.</p>
        </div>
      </section>
    </main>
  </div>
</template>
