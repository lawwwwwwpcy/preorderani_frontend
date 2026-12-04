<script setup lang="ts">
definePageMeta({ layout: 'consumer', middleware: ['consumer'] })
useHead({ title: 'Profile & settings · PreOrderAni' })
</script>

<template>
  <div>
    <AppPageHeader title="Profile & settings" subtitle="Keep your contact information accurate for smooth pickups." />
    <ProfileForm />
  </div>
</template>
