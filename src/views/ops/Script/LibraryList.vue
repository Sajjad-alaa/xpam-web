<template>
  <div v-loading="loading" class="library">
    <div class="toolbar">
      <el-radio-group v-model="category" size="small">
        <el-radio-button value="">{{ $t('All') }}</el-radio-button>
        <el-radio-button v-for="(label, key) in categories" :key="key" :value="key">{{
          label
        }}</el-radio-button>
      </el-radio-group>
      <el-input
        v-model="search"
        size="small"
        clearable
        :placeholder="$t('Search')"
        class="search"
      />
    </div>
    <el-row :gutter="16">
      <el-col v-for="item in shown" :key="item.id" :xs="24" :sm="12" :lg="8" class="col">
        <el-card shadow="hover" class="item">
          <div class="head">
            <span class="name">{{ item.name }}</span>
            <el-tag
              size="small"
              :type="item.changes_server ? 'warning' : 'success'"
              disable-transitions
            >
              {{ item.changes_server ? $t('ChangesTheServer') : $t('ReadOnly') }}
            </el-tag>
          </div>
          <div class="meta">
            {{ item.category_label }}
            <span v-if="item.kind === 'device'">
              · {{ item.vendors.length ? item.vendors.join(', ') : $t('AllVendors') }}</span
            >
            <span v-else> · {{ item.interpreter }}</span>
          </div>
          <p class="desc">{{ item.description }}</p>
          <div class="verified">
            <span v-if="item.verified">{{ $t('VerifiedOn') }}: {{ item.verified }}</span>
            <span v-else class="warn">{{ $t('NotVerified') }}</span>
          </div>
          <div class="actions">
            <el-button
              size="small"
              type="primary"
              :disabled="!canRun"
              @click="open('LibraryRun', item)"
            >
              {{ $t('Run') }}
            </el-button>
            <el-button size="small" :disabled="!canRun" @click="open('LibrarySchedule', item)">
              {{ $t('Schedule') }}
            </el-button>
            <el-button
              v-if="item.kind === 'script'"
              size="small"
              :disabled="!canCopy"
              @click="copy(item)"
            >
              {{ $t('CopyToMyScripts') }}
            </el-button>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script>
// XPAM Automation: the library of ready-made automations shipped with XPAM (read-only; no approval needed).
export default {
  name: 'LibraryList',
  data() {
    return { loading: true, items: [], category: '', search: '' }
  },
  computed: {
    categories() {
      const map = {}
      for (const i of this.items) {
        map[i.category] = i.category_label
      }
      return map
    },
    shown() {
      const q = this.search.toLowerCase()
      return this.items.filter(
        (i) =>
          (!this.category || i.category === this.category) &&
          (!q || i.name.toLowerCase().includes(q) || i.description.toLowerCase().includes(q))
      )
    },
    canRun() {
      return this.$hasPerm('ops.add_job')
    },
    canCopy() {
      return this.$hasPerm('ops.add_script')
    }
  },
  mounted() {
    this.$axios
      .get('/api/v1/ops/library/')
      .then((data) => {
        this.items = data
      })
      .finally(() => {
        this.loading = false
      })
  },
  methods: {
    open(name, item) {
      this.$router.push({ name, params: { id: item.id } })
    },
    copy(item) {
      this.$axios.post(`/api/v1/ops/library/${item.id}/copy/`, {}).then((data) => {
        this.$message.success(this.$t('CopiedToMyScripts'))
        this.$router.push({ name: 'ScriptUpdate', params: { id: data.id } })
      })
    }
  }
}
</script>

<style scoped>
.toolbar {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 14px;
}
.search {
  max-width: 260px;
}
.col {
  margin-bottom: 16px;
}
.item {
  height: 100%;
}
.head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.name {
  font-weight: 600;
}
.meta,
.verified {
  color: var(--el-text-color-secondary);
  font-size: 12px;
  margin-top: 4px;
}
.warn {
  color: var(--el-color-warning);
}
.desc {
  min-height: 54px;
  font-size: 13px;
  line-height: 1.5;
  margin: 10px 0 6px;
}
.actions {
  margin-top: 10px;
}
</style>
