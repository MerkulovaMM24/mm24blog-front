<script setup>
const route = useRoute()
</script>

<template>
  <div>
    <ElMenu
      mode="horizontal"
      :default-active="route.path"
      :ellipsis="false"
      router
    >
      <ElMenuItem index="/">
        Home
      </ElMenuItem>

      <ElMenuItem index="/cats">
        Cats
      </ElMenuItem>

      <ElMenuItem index="/kittens">
        Kittens
      </ElMenuItem>

      <ElMenuItem index="/kittens/nuustik">
        Nuustik
      </ElMenuItem>

      <ElMenuItem index="/kittens/anycatnamehere">
        Any cat name
      </ElMenuItem>
    </ElMenu>

    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>