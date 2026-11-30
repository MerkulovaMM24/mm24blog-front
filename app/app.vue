<script setup>
const items = [
  { label: 'Home', to: '/' },
  { label: 'Cats', to: '/cats' },
  { label: 'Kittens', to: '/kittens' },
  { label: 'Nuustik', to: '/kittens/nuustik' },
  { label: 'Any cat name', to: '/kittens/anycatnamehere' }
]
</script>

<template>
  <UApp>
    <UNavigationMenu :items="items" />

    <NuxtRouteAnnouncer />
    <NuxtPage />
  </UApp>
</template>