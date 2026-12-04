<script setup lang="ts">
definePageMeta({ layout: 'farmer', middleware: ['farmer'] })
useHead({ title: 'Profile & settings · PreOrderAni' })
</script>

<template>
  <div>
    <AppPageHeader title="Profile & settings" subtitle="Keep your contact information accurate for smooth pickups." />
    <ProfileForm />
  </div>
</template>
