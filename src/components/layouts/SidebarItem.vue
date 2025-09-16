<script setup lang="ts">
import type { LucideIcon } from 'lucide-vue-next'
import { LayoutDashboard } from 'lucide-vue-next'
import { ChevronRight } from 'lucide-vue-next'
import { Collapsible, CollapsibleContent, CollapsibleTrigger } from '@/components/ui/collapsible'
import { SidebarMenuItem, SidebarMenuButton, SidebarMenuSub } from '@/components/ui/sidebar'

defineProps<{
  item: {
    title: string
    url: string
    icon?: LucideIcon
    isActive?: boolean
    items?: {
      title: string
      url: string
    }[]
  }
}>()
</script>

<template>
  <Collapsible as-child :default-open="item.isActive" class="group/collapsible">
    <SidebarMenuItem>
      <CollapsibleTrigger as-child>
        <SidebarMenuButton :tooltip="item.title">
          <component :is="item.icon" v-if="item.icon" />
          <span>{{ item.title }}</span>
          <ChevronRight
            v-if="item.items && item.items.length"
            class="ml-auto transition-transform duration-200 group-data-[state=open]/collapsible:rotate-90"
          />
        </SidebarMenuButton>
      </CollapsibleTrigger>

      <CollapsibleContent v-if="item.items && item.items.length">
        <SidebarMenuSub>
          <SidebarItem v-for="sub in item.items" :key="sub.title" :item="sub" />
        </SidebarMenuSub>
      </CollapsibleContent>
    </SidebarMenuItem>
  </Collapsible>
</template>
