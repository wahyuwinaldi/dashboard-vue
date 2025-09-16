<script setup lang="ts">
import { SidebarGroup, SidebarGroupLabel, SidebarMenu } from '@/components/ui/sidebar'
import SidebarItem from '@/components/layouts/SidebarItem.vue'
import type { LucideIcon } from 'lucide-vue-next'
import { LayoutDashboard } from 'lucide-vue-next'
defineProps<{
  listMenu: {
    title: string
    url: string
    icon?: LucideIcon
    isActive?: boolean
    level?: number
    items?: {
      title: string
      url: string
    }[]
  }[]
}>()
</script>

<template>
  <div>
    <template v-for="group in listMenu.filter((m) => m.level === 1)" :key="group.title">
      <SidebarGroup>
        <!-- Level 1 sebagai label -->
        <SidebarGroupLabel>{{ group.title }}</SidebarGroupLabel>

        <SidebarMenu>
          <!-- Loop sub-items (level 2 & 3) -->
          <SidebarItem v-for="sub in group.items" :key="sub.title" :item="sub" />
        </SidebarMenu>
      </SidebarGroup>
    </template>
  </div>
</template>
