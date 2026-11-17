<template>
  <div>
    <el-alert
      v-if="pendingCount"
      :title="$t('ScriptsWaitingApproval', { count: pendingCount })"
      type="warning"
      show-icon
      :closable="false"
      class="pending-alert"
    />
    <GenericListTable ref="table" :header-actions="headerActions" :table-config="tableConfig" />
  </div>
</template>

<script>
// XPAM Automation: scripts (write, submit for approval, approve, run). Owner rules: a script that is not approved
// runs only for its author and not on production servers; approving is another person's job.
import GenericListTable from '@/components/Table/DrawerListTable'
import { ActionsFormatter, TagChoicesFormatter } from '@/components/Table/TableFormatters'

const STATE_TYPES = { draft: 'info', pending: 'warning', approved: 'success', rejected: 'danger' }

export default {
  components: { GenericListTable },
  data() {
    const canApprove = this.$hasPerm('ops.approve_script')
    return {
      pendingCount: 0,
      tableConfig: {
        url: '/api/v1/ops/scripts/',
        columnsShow: {
          min: ['name', 'actions'],
          default: [
            'name',
            'interpreter',
            'state',
            'version',
            'sharing',
            'creator_display',
            'date_updated',
            'actions'
          ]
        },
        columnsMeta: {
          name: {
            formatter: (row) => row.name
          },
          interpreter: {
            formatter: (row) => row.interpreter?.label || row.interpreter
          },
          state: {
            formatter: TagChoicesFormatter,
            width: '190px',
            formatterArgs: {
              getTagLabel: ({ row }) =>
                row.state?.value === 'approved' && !row.is_approved
                  ? this.$t('Draft')
                  : row.state?.label,
              getTagType: ({ row }) => STATE_TYPES[row.state?.value] || 'info'
            }
          },
          version: {
            width: '90px',
            formatter: (row) => `v${row.version}`
          },
          sharing: {
            formatter: (row) => row.sharing?.label || ''
          },
          actions: {
            formatter: ActionsFormatter,
            width: '200px',
            formatterArgs: {
              hasUpdate: true,
              canUpdate: ({ row }) => row.is_mine && this.$hasPerm('ops.change_script'),
              updateRoute: 'ScriptUpdate',
              hasDelete: true,
              canDelete: ({ row }) =>
                (row.is_mine && this.$hasPerm('ops.delete_script')) || canApprove,
              hasClone: true,
              cloneRoute: 'ScriptCreate',
              extraActions: [
                {
                  name: 'run',
                  title: this.$t('Run'),
                  type: 'primary',
                  order: 1,
                  can: ({ row }) =>
                    this.$hasPerm('ops.add_job') && (row.is_approved || row.is_mine),
                  callback: ({ row }) =>
                    this.$router.push({ name: 'ScriptRun', params: { id: row.id } })
                },
                {
                  name: 'schedule',
                  title: this.$t('Schedule'),
                  has: ({ row }) => row.is_approved,
                  can: () => this.$hasPerm('ops.add_job'),
                  callback: ({ row }) =>
                    this.$router.push({ name: 'ScriptSchedule', params: { id: row.id } })
                },
                {
                  name: 'submit',
                  title: this.$t('SubmitForApproval'),
                  has: ({ row }) => row.is_mine && ['draft', 'rejected'].includes(row.state?.value),
                  callback: ({ row }) => this.post(row, 'submit', this.$t('SubmittedForApproval'))
                },
                {
                  name: 'approve',
                  title: this.$t('Approve'),
                  type: 'success',
                  has: ({ row }) => canApprove && row.state?.value === 'pending',
                  callback: ({ row }) => this.review(row, 'approve')
                },
                {
                  name: 'reject',
                  title: this.$t('Reject'),
                  type: 'danger',
                  has: ({ row }) => canApprove && row.state?.value === 'pending',
                  callback: ({ row }) => this.review(row, 'reject')
                }
              ]
            }
          }
        }
      },
      headerActions: {
        createRoute: 'ScriptCreate',
        hasRefresh: true,
        hasExport: false,
        hasImport: false,
        hasMoreActions: false,
        canCreate: () => this.$hasPerm('ops.add_script')
      }
    }
  },
  mounted() {
    this.loadPending()
  },
  methods: {
    reload() {
      this.$refs.table?.reloadTable?.()
      this.loadPending()
    },
    loadPending() {
      if (!this.$hasPerm('ops.approve_script')) {
        return
      }
      this.$axios.get('/api/v1/ops/scripts/?state=pending&limit=1').then((data) => {
        this.pendingCount = data?.count || 0
      })
    },
    post(row, action, message, body = {}) {
      return this.$axios.post(`/api/v1/ops/scripts/${row.id}/${action}/`, body).then(() => {
        this.$message.success(message)
        this.reload()
      })
    },
    review(row, action) {
      const approve = action === 'approve'
      this.$prompt(
        `${row.name} (v${row.version})`,
        approve ? this.$t('ApproveScript') : this.$t('RejectScript'),
        {
          inputPlaceholder: this.$t('ReviewComment'),
          inputValue: '',
          confirmButtonText: approve ? this.$t('Approve') : this.$t('Reject'),
          cancelButtonText: this.$t('Cancel')
        }
      )
        .then(({ value }) => {
          this.post(row, action, approve ? this.$t('ScriptApproved') : this.$t('ScriptRejected'), {
            comment: value || ''
          })
        })
        .catch(() => {})
    }
  }
}
</script>

<style scoped>
.pending-alert {
  margin-bottom: 12px;
}
</style>
