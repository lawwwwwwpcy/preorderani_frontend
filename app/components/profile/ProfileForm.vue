<script setup lang="ts">
import { initials } from '~/composables/useAuth'
import { useAuthStore } from '~/stores/auth.store'
import { useUserStore } from '~/stores/user.store'
import { formatMonthYear } from '~/utils/date'

/** Profile & settings, shared by consumers and farmers (farmers also get their farm information). */
const auth = useAuthStore()

const user = computed(() => auth.user!)
const isFarmer = computed(() => user.value.role === 'farmer')

const form = reactive({ fullName: '', contactNumber: '', location: '', farmingExperience: '', bio: '' })
const saveNotice = ref('')
const saving = ref(false)
const { success, error } = useToast()
const load = () => {
  const u = user.value
  Object.assign(form, {
    fullName: u.fullName, contactNumber: u.contactNumber ?? '', location: u.location ?? '',
    farmingExperience: u.farmingExperience ?? '', bio: u.bio ?? '',
  })
  saveNotice.value = ''
}
load()
const save = async () => {
  if (saving.value) return
  saving.value = true
  saveNotice.value = ''
  try {
    await useUserStore().updateProfile(user.value.id, user.value.id, {
      fullName: form.fullName,
      contactNumber: form.contactNumber,
      location: form.location,
      ...(isFarmer.value ? { farmingExperience: form.farmingExperience, bio: form.bio } : {}),
    })
    success('Profile updated.')
  } catch (cause) {
    const message = cause instanceof Error ? cause.message : 'Could not update your profile.'
    saveNotice.value = message
    error(message)
  } finally {
    saving.value = false
  }
}
</script>

<template>
  <div class="profile-layout">
    <aside class="profile-summary">
      <span class="avatar profile-avatar">{{ initials(user.fullName) }}</span>
      <div class="dash-title">{{ form.fullName || user.fullName }}</div>
      <p>{{ isFarmer ? 'Farmer' : 'Consumer' }}<template v-if="user.createdAt"> since {{ formatMonthYear(user.createdAt) }}</template><br />Account ID: <strong>{{ user.accountId }}</strong></p>
      <div><AppIcon name="pin" /> {{ form.location || 'Location not set' }}</div>
    </aside>
    <div class="content-card profile-form">
      <div class="form-section-head profile-section-head">
        <div class="dash-title">Personal information</div>
        <p>Update your contact details and profile information.</p>
      </div>
      <div>
        <div class="form-grid">
          <AppInput v-model="form.fullName" label="Full name" autocomplete="name" />
          <AppInput :model-value="user.email" label="Email address" type="email" disabled hint="Your email is your login and can’t be changed here." />
          <AppInput v-model="form.contactNumber" label="Phone number" type="tel" autocomplete="tel" />
          <AppInput v-model="form.location" label="Location" autocomplete="address-level2" />
        </div>
        <template v-if="isFarmer">
          <div class="form-grid">
            <AppInput v-model="form.farmingExperience" label="Farming experience" />
          </div>
          <AppTextarea v-model="form.bio" label="About your farm" :rows="3" />
        </template>
      </div>
      <div class="form-note">
        <AppIcon name="info" />
        <p>Your updated profile information is saved to your account.</p>
      </div>
      <p v-if="saveNotice" class="field-error form-level" role="status">{{ saveNotice }}</p>
      <div class="form-actions">
        <AppButton variant="secondary" :disabled="saving" @click="load">Reset changes</AppButton>
        <AppButton :loading="saving" @click="save">Save changes</AppButton>
      </div>
    </div>
  </div>
</template>
