<script setup>
const items = [
  { label: 'Home', route: '/' },
  { label: 'Cats', route: '/cats' },
  { label: 'Kittens', route: '/kittens' },
  { label: 'Nuustik', route: '/kittens/nuustik' },
  { label: 'Any cat name', route: '/kittens/anycatnamehere' }
]
</script>

<template>
  <div>
    <Menubar :model="items">
      <template #item="{ item, props }">
        <NuxtLink :to="item.route" v-bind="props.action">
          {{ item.label }}
        </NuxtLink>
      </template>
    </Menubar>

    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>