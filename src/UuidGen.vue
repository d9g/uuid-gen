<template>
  <ToolLayout
    icon="🔧"
    title="🆔 UUID 生成器"
    description="批量生成 UUID/GUID"
  >
<div class="tool-page">
    <div class="flex gap-2 mb-4">
      <label class="text-sm">数量: <input v-model.number="count" type="number" min="1" max="100" class="w-16 px-2 py-1 border rounded bg-[var(--color-bg)] text-[var(--color-text)]" /></label>
      <label class="text-sm"><input type="checkbox" v-model="upper" /> 大写</label>
      <button class="btn btn-primary" @click="generate">生成</button>
      <button class="btn btn-secondary" @click="copy(uuids)">📋 复制全部</button>
    </div>
    <textarea v-model="uuids" class="tool-output" readonly></textarea>
  </div>
  </ToolLayout>
</template>
<script setup>
import ToolLayout from "../components/ToolLayout.vue";
import { ref } from "vue";
const count = ref(5), upper = ref(false), uuids = ref("");
function generate() {
  const results = [];
  for (let i = 0; i < count.value; i++) {
    results.push(crypto.randomUUID());
  }
  uuids.value = upper.value ? results.join("\n").toUpperCase() : results.join("\n");
}
function copy(t) { navigator.clipboard.writeText(t); }
generate();
</script>
