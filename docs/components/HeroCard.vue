<script setup lang="ts">
// 首页右侧卡片：swagger2api.json 配置到 src/api 调用示例的转换
</script>

<template>
  <div class="fx-hero-card fx-split">
    <div class="fx-split-block">
      <div class="fx-split-label">swagger2api.json</div>
      <pre><code>{ "base": { "output": { "mode": "grouped" } },
  "docs": [{ "id": "main", "source": "..." }] }</code></pre>
    </div>
    <div class="fx-split-arrow">↓ swagger2api</div>
    <div class="fx-split-block">
      <div class="fx-split-label">src/api</div>
      <pre><code>import { Api } from "./api"
request.getUsers()</code></pre>
    </div>
    <p class="fx-split-note">唯一 operationId，告别 _n 后缀</p>
  </div>
</template>

<style scoped>
.fx-split-block {
  padding: 10px 12px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-radius: 10px;
  background: var(--fx-bg-alt, var(--vp-c-bg-alt));
}

.fx-split-label {
  margin-bottom: 6px;
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 11px;
  font-weight: 600;
  color: var(--fx-text-3, var(--vp-c-text-3));
}

.fx-split-block pre {
  margin: 0;
  overflow-x: auto;
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 12px;
  line-height: 1.6;
  color: var(--fx-text-2, var(--vp-c-text-2));
}

.fx-split-arrow {
  margin: 8px 0;
  text-align: center;
  font-size: 12px;
  font-weight: 600;
  color: var(--fx-accent, var(--vp-c-brand-1));
}

.fx-split-note {
  margin: 12px 0 0;
  font-size: 12px;
  color: var(--fx-text-3, var(--vp-c-text-3));
}
</style>
