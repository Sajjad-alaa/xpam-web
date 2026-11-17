<template>
  <el-select
    :model-value="modelValue || []"
    multiple
    filterable
    clearable
    :placeholder="$t('AllPlatforms')"
    style="width: 100%"
    @update:model-value="update"
  >
    <el-option v-for="p in options" :key="p" :label="p" :value="p" />
  </el-select>
</template>

<script>
// XPAM Automation: the platforms a trigger is limited to (their names; none = every platform)
export default {
  name: 'PlatformSelect',
  props: {
    modelValue: { type: Array, default: () => [] }
  },
  emits: ['update:modelValue', 'input', 'change'],
  data() {
    return { options: [] }
  },
  mounted() {
    this.$axios.get('/api/v1/assets/platforms/?limit=500').then((data) => {
      this.options = (data?.results || data || []).map((p) => p.name)
    })
  },
  methods: {
    update(value) {
      this.$emit('update:modelValue', value)
      this.$emit('input', value)
      this.$emit('change', value)
    }
  }
}
</script>
