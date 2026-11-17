<template>
  <GenericCreateUpdatePage v-bind="$data" />
</template>

<script>
// XPAM Automation: a trigger -- run an approved script or a library item by itself when a server is added
// (optionally only in some nodes or for some platforms), as the user who made it.
import { Required } from '@/components/Form/DataForm/rules'
import { GenericCreateUpdatePage } from '@/layout/components'
import PlatformSelect from './PlatformSelect.vue'

export default {
  components: { GenericCreateUpdatePage },
  data() {
    return {
      url: '/api/v1/ops/automation-triggers/',
      fields: [
        [this.$t('Basic'), ['name', 'event', 'library', 'script']],
        [this.$t('Asset'), ['platforms', 'nodes', 'runas', 'runas_policy', 'delay_minutes']],
        [this.$t('Other'), ['parameters', 'is_active', 'comment']]
      ],
      initial: {
        event: 'asset_created',
        runas: 'root',
        runas_policy: 'privileged_first',
        delay_minutes: 2,
        is_active: true,
        parameters: {}
      },
      fieldsMeta: {
        name: { rules: [Required] },
        library: {
          type: 'select',
          label: this.$t('LibraryItem'),
          helpText: this.$t('TriggerTargetHelp'),
          options: [],
          el: { clearable: true, filterable: true }
        },
        script: {
          label: this.$t('ApprovedScript'),
          el: {
            multiple: false,
            clearable: true,
            ajax: {
              url: '/api/v1/ops/scripts/?state=approved',
              transformOption: (item) => ({
                label: `${item.name} · v${item.version}`,
                value: item.id
              })
            }
          }
        },
        platforms: {
          type: '',
          label: this.$t('Platform'),
          helpText: this.$t('TriggerPlatformsHelp'),
          component: PlatformSelect
        },
        runas_policy: {
          type: 'select',
          options: [
            { label: this.$t('PrivilegedFirst'), value: 'privileged_first' },
            { label: this.$t('PrivilegedOnly'), value: 'privileged_only' },
            { label: this.$t('Skip'), value: 'skip' }
          ]
        },
        nodes: {
          el: {
            multiple: true,
            ajax: {
              url: '/api/v1/assets/nodes/',
              transformOption: (item) => ({ label: item.full_value || item.value, value: item.id })
            }
          }
        },
        delay_minutes: { helpText: this.$t('TriggerDelayHelp') }
      },
      createSuccessNextRoute: { name: 'Template', query: { tab: 'Automations' } },
      updateSuccessNextRoute: { name: 'Template', query: { tab: 'Automations' } },
      cleanFormValue(value) {
        if (!value.library) {
          value.library = ''
        }
        if (value.script && typeof value.script === 'object') {
          value.script = value.script.pk || value.script.id || value.script.value
        }
        if (typeof value.platforms === 'string') {
          try {
            value.platforms = JSON.parse(value.platforms || '[]')
          } catch (e) {
            value.platforms = []
          }
        }
        if (typeof value.parameters === 'string') {
          try {
            value.parameters = JSON.parse(value.parameters || '{}')
          } catch (e) {
            value.parameters = {}
          }
        }
        return value
      }
    }
  },
  mounted() {
    this.$axios.get('/api/v1/ops/library/').then((items) => {
      this.fieldsMeta.library.options = items.map((i) => ({
        label: `${i.category_label}: ${i.name}`,
        value: i.id
      }))
    })
  }
}
</script>
