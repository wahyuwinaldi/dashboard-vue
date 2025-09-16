<script setup lang="ts">
import {
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
  useSidebar,
} from '@/components/ui/sidebar'

const { state } = useSidebar()
</script>

<template>
  <SidebarMenu>
    <SidebarMenuItem>
      <SidebarMenuButton size="lg" class="flex items-center justify-center">
        <!-- Logo besar hanya tampil saat sidebar expanded -->
        <img
          v-if="state === 'expanded'"
          src="/assets/images/inalum-color.png"
          alt="logo inalum"
          class="w-45"
        />

        <!-- Logo kecil hanya tampil saat sidebar collapsed -->
        <img v-else src="/assets/images/inalum-color-sm.png" alt="logo inalum icon" class="w-10" />
      </SidebarMenuButton>
    </SidebarMenuItem>
  </SidebarMenu>
</template>
