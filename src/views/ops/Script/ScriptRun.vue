<template>
  <Page v-loading="loading">
    <IBox v-if="script" :title="`${script.name} · v${script.version}`">
      <el-alert v-if="!script.is_approved" type="warning" show-icon :closable="false" class="block">
        {{ $t('ScriptDraftRule') }}
      </el-alert>
      <el-form ref="form" :model="form" label-position="right" label-width="170px" class="run-form">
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
          <el-button type="primary" :loading="starting" @click="run">{{ $t('Run') }}</el-button>
          <el-button @click="$router.back()">{{ $t('Cancel') }}</el-button>
        </el-form-item>
      </el-form>
      <el-collapse class="block">
        <el-collapse-item :title="$t('Script')">
          <pre class="script">{{ script.content }}</pre>
        </el-collapse-item>
      </el-collapse>
    </IBox>
  </Page>
</template>

<script>
// XPAM Automation: run a script on servers. Its parameter values reach it as environment variables; secret values
// are masked in the results and not kept after the run.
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
      form: { assets: [], runas: 'root', runas_policy: 'privileged_first', values: {} }
    }
  },
  mounted() {
    this.$axios
      .get(`/api/v1/ops/scripts/${this.$route.params.id}/`)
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
      this.starting = true
      this.$axios
        .post(`/api/v1/ops/scripts/${this.script.id}/run/`, {
          assets,
          runas: this.form.runas,
          runas_policy: this.form.runas_policy,
          parameters
        })
        .then((data) => {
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
