<template>
  <Page v-loading="loading">
    <IBox v-if="script" :title="title">
      <el-alert v-if="isLibrary" type="info" show-icon :closable="false" class="block">
        {{ script.description }}
        <span v-if="script.verified"> · {{ $t('VerifiedOn') }}: {{ script.verified }}</span>
        <span v-else> · {{ $t('NotVerified') }}</span>
      </el-alert>
      <el-alert
        v-else-if="!script.is_approved"
        type="warning"
        show-icon
        :closable="false"
        class="block"
      >
        {{ schedule ? $t('ScheduleNeedsApproval') : $t('ScriptDraftRule') }}
      </el-alert>
      <el-form ref="form" :model="form" label-position="right" label-width="170px" class="run-form">
        <template v-if="schedule">
          <el-form-item :label="$t('Name')">
            <el-input v-model="form.name" class="short" :placeholder="script.name" />
          </el-form-item>
          <el-form-item :label="$t('Crontab')" required>
            <el-input v-model="form.crontab" class="short" placeholder="0 2 * * *" />
            <div class="help">{{ $t('CrontabHelp') }}</div>
          </el-form-item>
        </template>
        <el-form-item :label="$t('Asset')" required>
          <AssetSelect
            v-model="form.assets"
            base-url="/api/v1/perms/users/self/assets/"
            base-node-url="/api/v1/perms/users/self/nodes/"
            type-url="/api/v1/perms/users/self/nodes/children-with-assets/category/tree"
          />
        </el-form-item>
        <el-form-item :label="$t('RunAs')">
          <el-input v-model="form.runas" class="short" />
        </el-form-item>
        <el-form-item :label="$t('RunasPolicy')">
          <el-select v-model="form.runas_policy" class="short">
            <el-option :label="$t('PrivilegedFirst')" value="privileged_first" />
            <el-option :label="$t('PrivilegedOnly')" value="privileged_only" />
            <el-option :label="$t('Skip')" value="skip" />
          </el-select>
        </el-form-item>
        <el-form-item
          v-for="p in script.parameters"
          :key="p.name"
          :label="p.label || p.name"
          :required="p.required"
        >
          <el-select
            v-if="p.type === 'choice'"
            v-model="form.values[p.name]"
            class="short"
            clearable
          >
            <el-option v-for="c in p.choices" :key="c" :label="c" :value="c" />
          </el-select>
          <el-switch
            v-else-if="p.type === 'boolean'"
            v-model="form.values[p.name]"
            active-value="true"
            inactive-value="false"
          />
          <el-input
            v-else-if="p.type === 'secret'"
            v-model="form.values[p.name]"
            type="password"
            show-password
            autocomplete="new-password"
            class="short"
          />
          <el-input v-else v-model="form.values[p.name]" class="short" />
          <div class="help">
            ${{ p.name }}<span v-if="p.help"> · {{ p.help }}</span>
          </div>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" :loading="starting" @click="run">
            {{ schedule ? $t('Schedule') : $t('Run') }}
          </el-button>
          <el-button @click="$router.back()">{{ $t('Cancel') }}</el-button>
        </el-form-item>
      </el-form>
      <el-collapse class="block">
        <el-collapse-item :title="script.commands ? $t('Commands') : $t('Script')">
          <pre v-if="script.content" class="script">{{ script.content }}</pre>
          <pre v-else class="script">{{ commandsText }}</pre>
        </el-collapse-item>
      </el-collapse>
    </IBox>
  </Page>
</template>

<script>
// XPAM Automation: run (or schedule) a script or an item of XPAM's library on servers. Parameter values reach the
// script as environment variables; secret values are masked in the results and not kept after the run (a schedule
// cannot keep them).
import AssetSelect from '@/components/Apps/AssetSelect'
import { IBox } from '@/components'
import { Page } from '@/layout/components'

export default {
  name: 'ScriptRun',
  components: { AssetSelect, IBox, Page },
  data() {
    return {
      loading: true,
      starting: false,
      script: null,
      form: {
        assets: [],
        runas: 'root',
        runas_policy: 'privileged_first',
        values: {},
        name: '',
        crontab: ''
      }
    }
  },
  computed: {
    isLibrary() {
      return this.$route.name === 'LibraryRun' || this.$route.name === 'LibrarySchedule'
    },
    schedule() {
      return this.$route.name === 'LibrarySchedule' || this.$route.name === 'ScriptSchedule'
    },
    base() {
      return this.isLibrary ? '/api/v1/ops/library/' : '/api/v1/ops/scripts/'
    },
    title() {
      if (!this.script) {
        return ''
      }
      const name = this.isLibrary
        ? this.script.name
        : `${this.script.name} · v${this.script.version}`
      return this.schedule ? `${this.$t('Schedule')}: ${name}` : name
    },
    commandsText() {
      return Object.entries(this.script?.commands || {})
        .map(
          ([vendor, cmds]) =>
            `# ${vendor === '*' ? this.$t('AllVendors') : vendor}\n${cmds.join('\n')}`
        )
        .join('\n\n')
    }
  },
  mounted() {
    this.$axios
      .get(`${this.base}${this.$route.params.id}/`)
      .then((data) => {
        this.script = data
        const values = {}
        for (const p of data.parameters || []) {
          values[p.name] =
            p.type === 'boolean'
              ? ['true', 'yes', '1'].includes(String(p.default))
                ? 'true'
                : 'false'
              : (p.default ?? '')
        }
        this.form.values = values
      })
      .finally(() => {
        this.loading = false
      })
  },
  methods: {
    run() {
      const assets = (this.form.assets || []).map((a) => (typeof a === 'object' ? a.id : a))
      if (!assets.length) {
        this.$message.error(this.$t('ChooseServers'))
        return
      }
      const parameters = {}
      for (const [k, v] of Object.entries(this.form.values)) {
        if (v !== '' && v !== null && v !== undefined) {
          parameters[k] = v
        }
      }
      const body = {
        assets,
        runas: this.form.runas,
        runas_policy: this.form.runas_policy,
        parameters
      }
      if (this.schedule) {
        if (!this.form.crontab.trim()) {
          this.$message.error(this.$t('CrontabHelp'))
          return
        }
        body.crontab = this.form.crontab.trim()
        body.name = this.form.name.trim()
      }
      this.starting = true
      this.$axios
        .post(`${this.base}${this.script.id}/${this.schedule ? 'schedule' : 'run'}/`, body)
        .then((data) => {
          if (this.schedule) {
            this.$message.success(this.$t('Scheduled'))
            this.$router.push({ name: 'Template', query: { tab: 'Automations' } })
            return
          }
          this.$router.push({ name: 'RunResults', params: { id: data.execution } })
        })
        .finally(() => {
          this.starting = false
        })
    }
  }
}
</script>

<style scoped>
.run-form {
  max-width: 900px;
}
.short {
  max-width: 420px;
}
.block {
  margin: 0 0 16px;
}
.help {
  color: var(--el-text-color-secondary);
  font-size: 12px;
  width: 100%;
  font-family: monospace;
}
.script {
  white-space: pre-wrap;
  font-size: 12px;
  margin: 0;
}
</style>
