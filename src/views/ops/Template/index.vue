<template>
  <TabPage v-model:active-menu="activeMenu" :submenu="submenu">
    <component :is="activeMenu" />
  </TabPage>
</template>

<script>
import { TabPage } from '@/layout/components'
import Adhoc from '@/views/ops/Template/Adhoc'
import Playbook from '@/views/ops/Template/Playbook'
import Script from '@/views/ops/Script/ScriptList.vue'
import Library from '@/views/ops/Script/LibraryList.vue'
import Automations from '@/views/ops/Script/Automations.vue'

export default {
  name: 'Index',
  components: {
    TabPage,
    Adhoc,
    Playbook,
    Script,
    Library,
    Automations
  },
  data() {
    return {
      activeMenu: ['Adhoc', 'Playbook', 'Script', 'Library', 'Automations'].includes(
        this.$route.query.tab
      )
        ? this.$route.query.tab
        : 'Adhoc',
      submenu: [
        {
          title: this.$t('AdhocManage'),
          name: 'Adhoc',
          hidden: () => !this.$hasPerm('ops.view_adhoc')
        },
        {
          title: this.$t('PlaybookManage'),
          name: 'Playbook',
          hidden: () => !this.$hasPerm('ops.view_playbook')
        },
        {
          // XPAM Automation: scripts (licensed feature)
          title: this.$t('Scripts'),
          name: 'Script',
          hidden: () =>
            !this.$hasPerm('ops.view_script') ||
            !this.$store.state.settings.publicSettings?.HAS_AUTOMATION_LICENSE
        },
        {
          // XPAM Automation: XPAM's ready-made automations
          title: this.$t('Library'),
          name: 'Library',
          hidden: () =>
            !this.$hasPerm('ops.view_script') ||
            !this.$store.state.settings.publicSettings?.HAS_AUTOMATION_LICENSE
        },
        {
          // XPAM Automation: schedules and triggers
          title: this.$t('Automations'),
          name: 'Automations',
          hidden: () =>
            !this.$hasPerm('ops.view_job') ||
            !this.$store.state.settings.publicSettings?.HAS_AUTOMATION_LICENSE
        }
      ]
    }
  }
}
</script>
