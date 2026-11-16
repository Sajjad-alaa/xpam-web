<template>
  <GenericCreateUpdatePage v-bind="$data" />
</template>

<script>
// XPAM Automation: write a script. A change of the script, its interpreter or its parameters makes a new version that
// needs a new approval before it runs on production servers or for other users.
import { Required } from '@/components/Form/DataForm/rules'
import CodeEditor from '@/components/Form/FormFields/CodeEditor'
import { GenericCreateUpdatePage } from '@/layout/components'
import ScriptParameters from './ScriptParameters.vue'

const MODES = { bash: 'shell', sh: 'shell', python3: 'python', powershell: 'powershell' }
const STARTERS = {
  bash: '#!/bin/bash\nset -euo pipefail\n\necho "Hello from $(hostname)"\n',
  sh: '#!/bin/sh\nset -eu\n\necho "Hello from $(hostname)"\n',
  python3: 'import os\nimport socket\n\nprint("Hello from", socket.gethostname())\n',
  powershell: 'Write-Output "Hello from $env:COMPUTERNAME"\n'
}

export default {
  components: { GenericCreateUpdatePage },
  data() {
    return {
      url: '/api/v1/ops/scripts/',
      fields: [
        [this.$t('Basic'), ['name', 'interpreter', 'content', 'parameters']],
        [this.$t('Result'), ['timeout', 'success_text', 'changes_server']],
        [this.$t('Other'), ['sharing', 'comment']]
      ],
      initial: {
        interpreter: 'bash',
        content: STARTERS.bash,
        parameters: [],
        timeout: 600,
        sharing: 'private',
        changes_server: true
      },
      fieldsMeta: {
        name: { rules: [Required] },
        interpreter: {
          on: {
            change: ([value], updateForm) => {
              this.fieldsMeta.content.el.options.mode = MODES[value] || 'shell'
            }
          }
        },
        content: {
          label: this.$t('Script'),
          component: CodeEditor,
          rules: [Required],
          el: { options: { mode: 'shell' } },
          helpText: this.$t('ScriptContentHelp')
        },
        parameters: {
          // (a plain field of its own: not the generic JSON editor the API's field type would choose)
          type: '',
          label: this.$t('Parameters'),
          component: ScriptParameters
        },
        timeout: {
          helpText: this.$t('ScriptTimeoutHelp')
        },
        success_text: {
          helpText: this.$t('ScriptSuccessTextHelp')
        },
        sharing: {
          helpText: this.$t('ScriptSharingHelp')
        }
      },
      createSuccessNextRoute: { name: 'Template', query: { tab: 'Script' } },
      updateSuccessNextRoute: { name: 'Template', query: { tab: 'Script' } },
      cleanFormValue(value) {
        if (value.interpreter && typeof value.interpreter === 'object') {
          value.interpreter = value.interpreter.value
        }
        if (value.sharing && typeof value.sharing === 'object') {
          value.sharing = value.sharing.value
        }
        if (typeof value.parameters === 'string') {
          try {
            value.parameters = JSON.parse(value.parameters || '[]')
          } catch (e) {
            value.parameters = []
          }
        }
        return value
      }
    }
  }
}
</script>
