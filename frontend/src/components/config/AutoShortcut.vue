<template>
  <div class="mb-4">
    <v-switch
      :model-value="!!modelValue.excluded"
      @update:model-value="update({ excluded: $event })"
      label="排除此项，不生成自动指令"
      color="primary" density="compact" hide-details
    />
    <FormField
      v-if="!modelValue.excluded"
      kind="combobox" label="自动指令别名（按回车添加，不带 /）"
      multiple chips closable-chips hide-details
      :placeholder="name ? '留空使用 /' + name : '留空跟随名称'"
      :model-value="modelValue.aliases || []"
      @update:model-value="update({ aliases: $event || [] })"
    />
    <p class="text-caption mt-2">
      {{ !enabled ? '该类总开关已关闭，可在「指令与 LLM 工具 → 快捷指令」开启。'
        : modelValue.excluded ? '不影响手动配置的快捷指令。'
        : '保存后尝试启用：' + (modelValue.aliases?.length ? modelValue.aliases : [name || '名称']).map(a => '/' + a).join('、') }}
    </p>
  </div>
</template>
<script setup>
const props = defineProps({
  name: String,
  enabled: Boolean,
  modelValue: { type: Object, default: () => ({}) },
});
const emit = defineEmits(["update:modelValue"]);
function update(patch) {
  emit("update:modelValue", { ...props.modelValue, ...patch });
}
</script>
