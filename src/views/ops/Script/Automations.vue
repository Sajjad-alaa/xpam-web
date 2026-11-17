<template>
  <div class="automations">
    <IBox :title="$t('Schedules')">
      <el-table v-loading="loadingJobs" :data="jobs" size="small" :empty-text="$t('NoSchedules')">
        <el-table-column :label="$t('Name')" prop="name" min-width="180" />
        <el-table-column :label="$t('Runs')" prop="material" min-width="200" />
        <el-table-column :label="$t('When')" min-width="140">
          <template #default="{ row }">{{
            row.crontab || (row.interval ? `${row.interval} h` : '-')
          }}</template>
        </el-table-column>
        <el-table-column :label="$t('Active')" width="90">
          <template #default="{ row }">
            <el-switch
              :model-value="row.is_periodic"
              size="small"
              @change="(v) => toggleJob(row, v)"
            />
          </template>
        </el-table-column>
        <el-table-column :label="$t('DateLastRun')" width="170">
          <template #default="{ row }">{{
            row.date_last_run ? toDate(row.date_last_run) : '-'
          }}</template>
        </el-table-column>
        <el-table-column width="90" align="right">
          <template #default="{ row }">
            <el-button link type="danger" @click="removeJob(row)">{{ $t('Delete') }}</el-button>
          </template>
        </el-table-column>
      </el-table>
      <div class="help">{{ $t('SchedulesHelp') }}</div>
    </IBox>
    <IBox :title="$t('Triggers')" class="box">
      <div class="bar">
        <el-button
          size="small"
          type="primary"
          :disabled="!$hasPerm('ops.add_automationtrigger')"
          @click="createTrigger"
        >
          {{ $t('CreateTrigger') }}
        </el-button>
      </div>
      <el-table
        v-loading="loadingTriggers"
        :data="triggers"
        size="small"
        :empty-text="$t('NoTriggers')"
      >
        <el-table-column :label="$t('Name')" prop="name" min-width="160" />
        <el-table-column :label="$t('When')" min-width="150">
          <template #default="{ row }">{{ row.event?.label || row.event }}</template>
        </el-table-column>
        <el-table-column :label="$t('Runs')" prop="target_display" min-width="200" />
        <el-table-column :label="$t('Platform')" min-width="120">
          <template #default="{ row }">{{
            (row.platforms || []).join(', ') || $t('All')
          }}</template>
        </el-table-column>
        <el-table-column :label="$t('Active')" width="90">
          <template #default="{ row }">
            <el-switch
              :model-value="row.is_active"
              size="small"
              @change="(v) => toggleTrigger(row, v)"
            />
          </template>
        </el-table-column>
        <el-table-column :label="$t('DateLastRun')" width="170">
          <template #default="{ row }">
            <el-link
              v-if="row.last_execution"
              type="primary"
              @click="$router.push({ name: 'RunResults', params: { id: row.last_execution } })"
            >
              {{ toDate(row.date_last_run) }}
            </el-link>
            <span v-else>-</span>
          </template>
        </el-table-column>
        <el-table-column width="90" align="right">
          <template #default="{ row }">
            <el-button link type="danger" @click="removeTrigger(row)">{{ $t('Delete') }}</el-button>
          </template>
        </el-table-column>
      </el-table>
      <div class="help">{{ $t('TriggersHelp') }}</div>
    </IBox>
  </div>
</template>

<script>
// XPAM Automation: what runs by itself -- schedules (an approved script or a library item, repeated) and triggers
// (run when a server is added). Both run as the user who made them, with that user's permissions.
import { IBox } from '@/components'
import { formatDate } from '@/utils/common/time'

export default {
  name: 'Automations',
  components: { IBox },
  data() {
    return { jobs: [], triggers: [], loadingJobs: true, loadingTriggers: true }
  },
  mounted() {
    this.load()
  },
  activated() {
    // (the page is kept when one leaves it: reload what may have changed meanwhile)
    this.load()
  },
  methods: {
    toDate(value) {
      return value ? formatDate(value).replace('T', ' ') : '-'
    },
    load() {
      this.$axios
        .get('/api/v1/ops/jobs/?type=script&limit=200')
        .then((data) => {
          const rows = data?.results || data || []
          this.jobs = rows.filter((j) => !j.instant)
        })
        .finally(() => {
          this.loadingJobs = false
        })
      this.$axios
        .get('/api/v1/ops/automation-triggers/?limit=200')
        .then((data) => {
          this.triggers = data?.results || data || []
        })
        .finally(() => {
          this.loadingTriggers = false
        })
    },
    toggleJob(row, value) {
      this.$axios.patch(`/api/v1/ops/jobs/${row.id}/`, { is_periodic: value }).then(() => {
        row.is_periodic = value
      })
    },
    removeJob(row) {
      this.$confirm(row.name, this.$t('DeleteSchedule'), { type: 'warning' })
        .then(() => this.$axios.delete(`/api/v1/ops/jobs/${row.id}/`))
        .then(() => this.load())
        .catch(() => {})
    },
    toggleTrigger(row, value) {
      this.$axios
        .patch(`/api/v1/ops/automation-triggers/${row.id}/`, { is_active: value })
        .then(() => {
          row.is_active = value
        })
    },
    removeTrigger(row) {
      this.$confirm(row.name, this.$t('DeleteTrigger'), { type: 'warning' })
        .then(() => this.$axios.delete(`/api/v1/ops/automation-triggers/${row.id}/`))
        .then(() => this.load())
        .catch(() => {})
    },
    createTrigger() {
      this.$router.push({ name: 'TriggerCreate' })
    }
  }
}
</script>

<style scoped>
.box {
  margin-top: 16px;
}
.bar {
  margin-bottom: 10px;
}
.help {
  color: var(--el-text-color-secondary);
  font-size: 12px;
  margin-top: 8px;
  line-height: 1.5;
}
</style>
