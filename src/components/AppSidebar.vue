<script setup lang="ts">
import type { SidebarProps } from '@/components/ui/sidebar'

import { Frame, SquareTerminal } from 'lucide-vue-next'
import SidebarMain from '@/components/layouts/SidebarMain.vue'
import NavUser from '@/components/NavUser.vue'
import Logo from '@/components/layouts/Logo.vue'
import { LayoutDashboard, UserRound, Users, LayoutGrid, Building, FileClock } from 'lucide-vue-next'
import {
  Sidebar,
  SidebarContent,
  SidebarFooter,
  SidebarHeader,
  SidebarRail,
} from '@/components/ui/sidebar'

const props = withDefaults(defineProps<SidebarProps>(), {
  collapsible: 'icon',
})

// This is sample data.
const data = {
  user: {
    id: 1,
    name: 'Wahyu Winaldi',
    email: 'wahyuwinaldi@gmail.com',
    role: 'Super Admin',
    seksi: 'SIT',
    avatar: '/avatars/shadcn.jpg',
  },
  token: {
    access_token:
      'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzM2Njc2MDAwfQ.sUuH2ytPQ8M6lz2L_P5GkO2Bz7HJ_cQwIPdV-8x2DyY',
    token_type: 'Bearer',
    expires_in: 3600,
  },
  menus: [
    {
      title: 'Menu',
      url: '#',
      icon: Frame,
      isActive: false,
      level: 1,
      items: [
        {
          title: 'Dashboard',
          url: '#',
          icon: LayoutDashboard,
          isActive: false,
          level: 2,
        },
      ],
    },
    {
      title: 'Master Data',
      url: '#',
      icon: SquareTerminal,
      isActive: true,
      level: 1,
      items: [
        {
          title: 'User',
          url: '#',
          icon: UserRound,
          isActive: false,
          level: 2,
        },
        {
          title: 'User Management',
          url: '#',
          icon: Users,
          isActive: false,
          level: 2,
          items: [
            { title: 'Role', url: '#', isActive: false, level: 3 },
            { title: 'Permission', url: '#', isActive: false, level: 3 },
          ],
        },
        {
          title: 'Menu Management',
          url: '#',
          icon: LayoutGrid,
          isActive: false,
          level: 2,
          items: [
            { title: 'Menu List', url: '#', isActive: false, level: 3 },
            { title: 'Menu Action', url: '#', isActive: false, level: 3 },
          ],
        },
        {
          title: 'Seksi',
          url: '#',
          icon: Building,
          isActive: false,
          level: 2,
        },
      ],
    },
    {
      title: 'Transaction',
      url: '#',
      icon: SquareTerminal,
      isActive: false,
      level: 1,
      items: [
        {
          title: 'Cuti',
          url: '#',
          icon: FileClock,
          isActive: false,
          level: 2,
          items: [
            { title: 'Pengajuan Cuti', url: '#', isActive: false, level: 3 },
            { title: 'Approval', url: '#', isActive: false, level: 3 },
          ],
        },
      ],
    },
  ],
}
</script>

<template>
  <Sidebar v-bind="props">
    <SidebarHeader>
      <Logo />
    </SidebarHeader>
    <SidebarContent>
      <SidebarMain :listMenu="data.menus" />
    </SidebarContent>
    <SidebarFooter>
      <NavUser :user="data.user" />
    </SidebarFooter>
    <SidebarRail />
  </Sidebar>
</template>
