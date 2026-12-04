<script setup lang="ts">
definePageMeta({ layout: 'auth', middleware: ['guest'] })
useHead({ title: 'Password reset unavailable · PreOrderAni' })

const email = ref('')
const error = ref('')
const notice = ref('')

const requestReset = () => {
  error.value = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value.trim()) ? '' : 'Enter a valid email address.'
  notice.value = ''
  if (error.value) return
  notice.value = 'No reset email was sent. The backend does not currently support password resets; contact the service administrator.'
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
            <span>Account recovery</span>
            <h1>Reset your password.</h1>
            <p>Enter your account email. This form is a UI preview; password reset is not connected.</p>
          </div>
          <form class="form-stack" novalidate @submit.prevent="requestReset">
            <AppInput v-model="email" label="Email address" type="email" autocomplete="email" placeholder="you@example.com" :error="error" />
            <p v-if="notice" class="field-error form-level" role="status">{{ notice }}</p>
            <AppButton type="submit" class="full">Request reset link</AppButton>
            <div class="auth-bottom">Remember your password? <button type="button" @click="navigateTo('/login')">Return to login</button></div>
          </form>
        </div>
      </section>
    </main>
  </div>
</template>
