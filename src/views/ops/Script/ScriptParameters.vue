<template>
  <div class="script-params">
    <el-table :data="rows" size="small" border empty-text="-">
      <el-table-column :label="$t('Name')" min-width="140">
        <template #default="{ row }">
          <el-input v-model="row.name" placeholder="SITE" @change="emitValue" />
        </template>
      </el-table-column>
      <el-table-column :label="$t('Type')" width="130">
        <template #default="{ row }">
          <el-select v-model="row.type" @change="emitValue">
            <el-option v-for="t in types" :key="t.value" :label="t.label" :value="t.value" />
          </el-select>
        </template>
      </el-table-column>
      <el-table-column :label="$t('Label')" min-width="140">
        <template #default="{ row }">
          <el-input v-model="row.label" @change="emitValue" />
        </template>
      </el-table-column>
      <el-table-column :label="$t('Default')" min-width="130">
        <template #default="{ row }">
          <el-input v-if="row.type !== 'secret'" v-model="row.default" @change="emitValue" />
          <span v-else class="muted">{{ $t('SecretNoDefault') }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('Options')" min-width="160">
        <template #default="{ row }">
          <el-input
            v-if="row.type === 'choice'"
            v-model="row.choicesText"
            :placeholder="$t('CommaSeparated')"
            @change="emitValue"
          />
        </template>
      </el-table-column>
      <el-table-column :label="$t('Required')" width="90" align="center">
        <template #default="{ row }">
          <el-checkbox v-model="row.required" @change="emitValue" />
        </template>
      </el-table-column>
      <el-table-column width="60" align="center">
        <template #default="{ $index }">
          <el-button link type="danger" @click="remove($index)">
            <el-icon><Delete /></el-icon>
          </el-button>
        </template>
      </el-table-column>
    </el-table>
    <el-button size="small" class="add" @click="add">
      <el-icon><Plus /></el-icon> {{ $t('AddParameter') }}
    </el-button>
    <div class="help">{{ $t('ScriptParametersHelp') }}</div>
  </div>
</template>

<script>
// XPAM Automation: the parameters of a script. Each one reaches the script as an environment variable of the same
// name ($SITE in Bash, os.environ["SITE"] in Python, $env:SITE in PowerShell), never pasted into its text.
export default {
  name: 'ScriptParameters',
  props: {
    modelValue: { type: Array, default: () => [] }
  },
  emits: ['update:modelValue', 'input', 'change'],
  data() {
    return {
      rows: [],
      types: [
        { value: 'text', label: this.$t('Text') },
        { value: 'number', label: this.$t('Number') },
        { value: 'choice', label: this.$t('Choice') },
        { value: 'boolean', label: this.$t('YesNo') },
        { value: 'secret', label: this.$t('Secret') }
      ]
    }
  },
  watch: {
    modelValue: {
      immediate: true,
      handler(value) {
        if (value === this.lastEmitted) {
          return
        }
        if (typeof value === 'string') {
          try {
            value = JSON.parse(value || '[]')
          } catch (e) {
            value = []
          }
        }
        this.rows = (Array.isArray(value) ? value : []).map((p) => ({
          ...p,
          default: p.default ?? '',
          choicesText: (p.choices || []).join(', ')
        }))
      }
    }
  },
  methods: {
    add() {
      this.rows.push({
        name: '',
        type: 'text',
        label: '',
        default: '',
        required: false,
        choicesText: ''
      })
      this.emitValue()
    },
    remove(index) {
      this.rows.splice(index, 1)
      this.emitValue()
    },
    emitValue() {
      const value = this.rows.map((row) => {
        const item = {
          name: (row.name || '').trim(),
          type: row.type,
          label: row.label || '',
          required: !!row.required
        }
        if (row.type === 'choice') {
          item.choices = (row.choicesText || '')
            .split(',')
            .map((c) => c.trim())
            .filter(Boolean)
        }
        if (row.type !== 'secret' && row.default !== '') {
          item.default = row.default
        }
        return item
      })
      this.lastEmitted = value
      this.$emit('update:modelValue', value)
      this.$emit('input', value)
      this.$emit('change', value)
    }
  }
}
</script>

<style scoped>
.script-params {
  width: 100%;
}
.add {
  margin-top: 8px;
}
.help,
.muted {
  color: var(--el-text-color-secondary);
  font-size: 12px;
}
.help {
  margin-top: 6px;
  line-height: 1.5;
}
</style>
