<template>
  <Page>
    <IBox>
      <div class="head">
        <div class="totals">
          <el-tag
            v-for="item in totalTags"
            :key="item.status"
            :type="item.type"
            :effect="filter === item.status ? 'dark' : 'light'"
            class="total"
            @click="toggleFilter(item.status)"
          >
            {{ item.label }}: {{ item.count }}
          </el-tag>
          <span v-if="!finished" class="live">
            <el-icon class="is-loading"><Loading /></el-icon> {{ $t('Running') }}
          </span>
        </div>
        <div class="buttons">
          <el-button v-if="!finished" size="small" type="danger" @click="stop">{{
            $t('Stop')
          }}</el-button>
          <el-button v-if="finished && retryable" size="small" type="primary" @click="retry">
            {{ $t('RunAgainOnFailed') }}
          </el-button>
          <el-button size="small" @click="exportCsv">{{ $t('Export') }} CSV</el-button>
          <el-button size="small" @click="openLog">{{ $t('Output') }}</el-button>
        </div>
      </div>
      <el-table :data="shownRows" size="small" row-key="id" :empty-text="$t('NoData')">
        <el-table-column type="expand">
          <template #default="{ row }">
            <div class="output">
              <div v-if="row.reason" class="reason">{{ row.reason }}</div>
              <pre v-if="row.stdout">{{ row.stdout }}</pre>
              <pre v-if="row.stderr" class="stderr">{{ row.stderr }}</pre>
              <span v-if="!row.stdout && !row.stderr && !row.reason" class="muted">{{
                $t('NoOutput')
              }}</span>
            </div>
          </template>
        </el-table-column>
        <el-table-column :label="$t('Server')" prop="name" min-width="180" />
        <el-table-column :label="$t('Result')" width="150">
          <template #default="{ row }">
            <el-tag :type="TYPES[row.status.value] || 'info'" size="small" disable-transitions>
              <el-icon v-if="row.status.value === 'running'" class="is-loading"
                ><Loading
              /></el-icon>
              {{ row.status.label }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column :label="$t('ExitCode')" prop="rc" width="100" />
        <el-table-column :label="$t('Duration')" width="110">
          <template #default="{ row }">{{
            row.duration !== null ? row.duration + ' s' : '-'
          }}</template>
        </el-table-column>
        <el-table-column :label="$t('Reason')" min-width="220" show-overflow-tooltip>
          <template #default="{ row }">{{ row.reason || firstLine(row.stdout) }}</template>
        </el-table-column>
      </el-table>
    </IBox>
  </Page>
</template>

<script>
// XPAM Automation: did it work on each server? Live while the run goes on; run again where it did not work.
import { IBox } from '@/components'
import { Page } from '@/layout/components'
import { openTaskPage } from '@/utils/jms'

const TYPES = {
  waiting: 'info',
  running: 'primary',
  worked: 'success',
  failed: 'danger',
  unreachable: 'warning',
  timeout: 'warning',
  skipped: 'info',
  stopped: 'info'
}
const ORDER = [
  'worked',
  'failed',
  'unreachable',
  'timeout',
  'running',
  'waiting',
  'skipped',
  'stopped'
]
const RETRY = ['failed', 'unreachable', 'timeout', 'stopped']

export default {
  name: 'RunResults',
  components: { IBox, Page },
  data() {
    return {
      TYPES,
      rows: [],
      totals: {},
      finished: false,
      filter: '',
      timer: null,
      secretNames: []
    }
  },
  computed: {
    id() {
      return this.$route.params.id
    },
    shownRows() {
      return this.filter ? this.rows.filter((r) => r.status.value === this.filter) : this.rows
    },
    totalTags() {
      const labels = {}
      for (const r of this.rows) {
        labels[r.status.value] = r.status.label
      }
      return ORDER.filter((s) => this.totals[s]).map((s) => ({
        status: s,
        label: labels[s] || s,
        count: this.totals[s],
        type: TYPES[s]
      }))
    },
    retryable() {
      return RETRY.some((s) => this.totals[s])
    }
  },
  mounted() {
    this.load()
  },
  beforeUnmount() {
    clearTimeout(this.timer)
  },
  methods: {
    load() {
      this.$axios
        .get(`/api/v1/ops/job-executions/${this.id}/hosts/`)
        .then((data) => {
          this.rows = data.results
          this.totals = data.totals
          this.finished = data.is_finished
        })
        .finally(() => {
          if (!this.finished) {
            this.timer = setTimeout(this.load, 2000)
          }
        })
    },
    toggleFilter(status) {
      this.filter = this.filter === status ? '' : status
    },
    firstLine(text) {
      return (text || '').split('\n').find((l) => l.trim()) || ''
    },
    exportCsv() {
      window.open(`/api/v1/ops/job-executions/${this.id}/hosts/?export=csv`, '_blank')
    },
    openLog() {
      openTaskPage(this.id)
    },
    stop() {
      this.$axios.post('/api/v1/ops/job-executions/stop/', { task_id: this.id }).then(() => {
        this.$message.success(this.$t('Stopping'))
      })
    },
    retry() {
      this.startRetry({}).catch((error) => {
        // a script with secret parameters: its secret values are not kept after a run; ask for them again
        const missing = error?.response?.data?.parameters || {}
        const names = Object.keys(missing)
        if (!names.length) {
          return
        }
        this.askSecrets(names, {})
      })
    },
    askSecrets(names, values) {
      const [name, ...rest] = names
      if (!name) {
        return this.startRetry(values).catch(() => {})
      }
      this.$prompt(name, this.$t('SecretValuesAgain'), { inputType: 'password' })
        .then(({ value }) => this.askSecrets(rest, { ...values, [name]: value }))
        .catch(() => {})
    },
    startRetry(parameters) {
      return this.$axios
        .post(`/api/v1/ops/job-executions/${this.id}/retry-failed/`, { parameters })
        .then((data) => {
          this.$message.success(this.$t('RunAgainStarted', { count: data.servers }))
          this.$router.push({ name: 'RunResults', params: { id: data.execution } })
          setTimeout(() => window.location.reload(), 100)
        })
    }
  }
}
</script>

<style scoped>
.head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
}
.total {
  margin-right: 8px;
  cursor: pointer;
}
.live {
  color: var(--el-color-primary);
  font-size: 13px;
}
.output pre {
  white-space: pre-wrap;
  word-break: break-all;
  font-size: 12px;
  margin: 0 0 8px;
  max-height: 480px;
  overflow: auto;
}
.output .stderr {
  color: var(--el-color-danger);
}
.reason {
  color: var(--el-color-warning);
  margin-bottom: 6px;
}
.muted {
  color: var(--el-text-color-secondary);
}
</style>
