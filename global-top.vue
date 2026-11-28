<template>
  <footer
    v-if="$slidev.nav.currentPage > 1 && $slidev.nav.currentPage < $slidev.nav.total"
    class="global-page-footer"
  >
    <span class="footer-title">Debian Linux 基础操作</span>
    <span class="footer-page">
      <span class="footer-current">{{ String($slidev.nav.currentPage).padStart(2, '0') }}</span>
      <span class="footer-sep"> / {{ String($slidev.nav.total).padStart(2, '0') }}</span>
    </span>
  </footer>
</template>

<style scoped>
.global-page-footer {
  position: absolute;
  left: 3.5rem;
  right: 3.5rem;
  bottom: 1.05rem;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.72rem;
  color: #71717A;
  pointer-events: none;
  border-top: 1px solid #F4F4F5;
  padding-top: 0.42rem;
  font-family: 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei UI', 'Microsoft YaHei', sans-serif;
}

.footer-title {
  letter-spacing: 0.01em;
}

.footer-page {
  font-family: 'JetBrains Mono', 'Cascadia Code', Consolas, monospace;
  font-variant-numeric: tabular-nums;
}

.footer-current {
  color: #A81D33;
  font-weight: 700;
}

.footer-sep {
  color: #A1A1AA;
}
</style>
