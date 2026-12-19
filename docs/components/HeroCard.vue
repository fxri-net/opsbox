<script setup lang="ts">
// 首页右侧卡片：终端命令与预演输出，展示 mysql-recover 两阶段与 --dry-run
</script>

<template>
  <div class="fx-hero-card fx-term">
    <div class="fx-term-bar">
      <span class="fx-term-dots" aria-hidden="true"><i></i><i></i><i></i></span>
      <span>opsbox</span>
    </div>
    <pre class="fx-term-body"><code><span class="fx-p">$</span> opsbox mysql-recover ddl
<span class="fx-ok">✔</span> 还原建表 DDL 与产物清单

<span class="fx-p">$</span> opsbox mysql-recover restore --dry-run
<span class="fx-ok">✔</span> 前置校验通过
<span class="fx-arrow">→</span> 待执行：挂回孤儿库文件</code></pre>
    <p class="fx-term-note">两阶段、可预演、可校验；异常按备份回滚</p>
  </div>
</template>

<style scoped>
.fx-hero-card {
  width: 100%;
  padding: 16px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-radius: 16px;
  background: var(--fx-bg, var(--vp-c-bg));
  box-shadow: 0 10px 30px var(--fx-shadow, rgba(29, 33, 41, 0.08));
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-size: 13px;
  line-height: 1.5;
}

.fx-term-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--fx-border, var(--vp-c-divider));
  font-size: 12px;
  color: var(--fx-text-3, var(--vp-c-text-3));
}

.fx-term-dots {
  display: inline-flex;
  gap: 5px;
}

.fx-term-dots i {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--fx-border, var(--vp-c-divider));
}

.fx-term-body {
  margin: 12px 0 0;
  padding: 12px;
  border-radius: 10px;
  background: var(--fx-bg-alt, var(--vp-c-bg-alt));
  overflow-x: auto;
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 12px;
  line-height: 1.7;
  color: var(--fx-text-2, var(--vp-c-text-2));
}

.fx-p {
  color: var(--fx-accent, var(--vp-c-brand-1));
  font-weight: 600;
}

.fx-ok {
  color: var(--fx-accent, var(--vp-c-brand-1));
}

.fx-arrow {
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-weight: 600;
}

.fx-term-note {
  margin: 12px 0 0;
  font-size: 12px;
  color: var(--fx-text-3, var(--vp-c-text-3));
}
</style>
