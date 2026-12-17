<script setup>
const handlePrint = () => {
  if (typeof window !== 'undefined') {
    window.print()
  }
}
</script>

<template>
  <div class="mb-widget mb-print-bar mb-no-print">
    <span class="mb-print-tip">包含身体发育曲线、智力里程碑、辅食玩具、出牙图示与可持久化自查清单，支持整页导出 PDF 打印备查。</span>
    <button class="mb-print-btn" type="button" @click="handlePrint">
      打印 / 导出 PDF
    </button>
  </div>
</template>

<style scoped>
.mb-print-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px 14px;
  padding: 10px 14px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  background: var(--mb-card-bg);
}

.mb-print-tip {
  font-size: 13px;
  color: var(--vp-c-text-2);
  line-height: 1.5;
}

.mb-print-btn {
  border: 1px solid var(--mb-primary);
  background: var(--mb-primary-soft);
  color: var(--mb-primary);
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: background-color 0.18s ease, color 0.18s ease;
}

.mb-print-btn:hover {
  background: var(--mb-primary);
  color: #ffffff;
}
</style>
