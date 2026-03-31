<template>
  <div id="app">
    <router-view />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-color: #ffffff;
  --secondary-color: #b0b0b0;
  --accent-color: #00ffea;
  --accent-color-secondary: #ff00ea;
  --background-color: #0a0a0a;
  --surface-color: #2a2a2a;
  --surface-color-hover: #333333;
  --border-color: #444444;
  --success-color: #00ffea;
  --warning-color: #ffea00;
  --danger-color: #ff00ea;
  --font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  --border-radius: 8px;
  --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  --box-shadow: 0 4px 20px rgba(0, 255, 234, 0.1);
  --glow-effect: 0 0 15px rgba(0, 255, 234, 0.5);
  --grid-pattern: linear-gradient(rgba(0, 255, 234, 0.1) 1px, transparent 1px),
                  linear-gradient(90deg, rgba(0, 255, 234, 0.1) 1px, transparent 1px);
  --grid-size: 20px;
}

body {
  font-family: var(--font-family);
  background-color: var(--background-color);
  color: var(--primary-color);
  line-height: 1.6;
  font-size: 14px;
  background-image: var(--grid-pattern);
  background-size: var(--grid-size) var(--grid-size);
  overflow-x: hidden;
  text-shadow: 0 0 2px rgba(255, 255, 255, 0.1);
}

/* 增强文本可读性 */
* {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#app {
  min-height: 100vh;
  position: relative;
}

/* 通用按钮样式 */
.el-button {
  border-radius: var(--border-radius) !important;
  font-weight: 500 !important;
  transition: var(--transition) !important;
  position: relative !important;
  overflow: hidden !important;
  border: 1px solid var(--border-color) !important;
  background-color: var(--surface-color) !important;
  color: var(--primary-color) !important;
}

.el-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 234, 0.2), transparent);
  transition: var(--transition);
}

.el-button:hover::before {
  left: 100%;
}

.el-button--primary {
  background-color: var(--accent-color) !important;
  border-color: var(--accent-color) !important;
  color: var(--background-color) !important;
  box-shadow: var(--box-shadow) !important;
}

.el-button--primary:hover {
  box-shadow: var(--glow-effect) !important;
  transform: translateY(-2px) !important;
}

/* 通用卡片样式 */
.el-card {
  border-radius: var(--border-radius) !important;
  box-shadow: var(--box-shadow) !important;
  border: 1px solid var(--border-color) !important;
  background-color: var(--surface-color) !important;
  backdrop-filter: blur(10px) !important;
  transition: var(--transition) !important;
  position: relative !important;
  overflow: hidden !important;
}

.el-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-color-secondary));
}

.el-card:hover {
  box-shadow: 0 8px 30px rgba(0, 255, 234, 0.2) !important;
  transform: translateY(-4px) !important;
}

/* 通用输入框样式 */
.el-input__inner {
  border-radius: var(--border-radius) !important;
  border: 1px solid var(--border-color) !important;
  transition: var(--transition) !important;
  background-color: var(--surface-color) !important;
  color: var(--primary-color) !important;
  backdrop-filter: blur(10px) !important;
}

.el-input__inner:focus {
  border-color: var(--accent-color) !important;
  box-shadow: var(--glow-effect) !important;
  transform: scale(1.02) !important;
}

/* 通用表格样式 */
.el-table {
  border-radius: var(--border-radius) !important;
  border: 1px solid var(--border-color) !important;
  background-color: var(--surface-color) !important;
  backdrop-filter: blur(10px) !important;
}

.el-table th {
  background-color: var(--surface-color-hover) !important;
  font-weight: 500 !important;
  color: var(--primary-color) !important;
  border-bottom: 1px solid var(--border-color) !important;
}

.el-table td {
  border-bottom: 1px solid var(--border-color) !important;
  color: var(--primary-color) !important;
}

.el-table__row:hover {
  background-color: var(--surface-color-hover) !important;
  transform: translateX(5px) !important;
  transition: var(--transition) !important;
}

/* 通用标签样式 */
.el-tag {
  border-radius: var(--border-radius) !important;
  font-size: 12px !important;
  padding: 4px 12px !important;
  border: 1px solid var(--border-color) !important;
  background-color: var(--surface-color) !important;
  color: var(--primary-color) !important;
  transition: var(--transition) !important;
}

.el-tag:hover {
  transform: scale(1.05) !important;
  box-shadow: var(--box-shadow) !important;
}

/* 通用选择器样式 */
.el-select .el-input__inner {
  border-radius: var(--border-radius) !important;
}

.el-select-dropdown {
  border-radius: var(--border-radius) !important;
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  backdrop-filter: blur(10px) !important;
}

.el-select-dropdown__item {
  color: var(--primary-color) !important;
  transition: var(--transition) !important;
}

.el-select-dropdown__item:hover {
  background-color: var(--surface-color-hover) !important;
  transform: translateX(5px) !important;
}

/* 通用日期选择器样式 */
.el-date-picker {
  border-radius: var(--border-radius) !important;
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  backdrop-filter: blur(10px) !important;
}

.el-date-picker__header {
  background-color: var(--surface-color-hover) !important;
  border-bottom: 1px solid var(--border-color) !important;
}

.el-date-table td {
  color: var(--primary-color) !important;
}

.el-date-table td:hover {
  background-color: var(--surface-color-hover) !important;
}

/* 通用分页样式 */
.el-pagination {
  margin-top: 24px !important;
  text-align: right !important;
}

.el-pagination button {
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  color: var(--primary-color) !important;
  border-radius: var(--border-radius) !important;
  transition: var(--transition) !important;
}

.el-pagination button:hover {
  border-color: var(--accent-color) !important;
  box-shadow: var(--box-shadow) !important;
}

.el-pager li {
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  border-radius: var(--border-radius) !important;
  transition: var(--transition) !important;
}

.el-pager li:hover {
  border-color: var(--accent-color) !important;
  box-shadow: var(--box-shadow) !important;
}

.el-pager li.active {
  background-color: var(--accent-color) !important;
  border-color: var(--accent-color) !important;
  color: var(--background-color) !important;
}

/* 通用对话框样式 */
.el-dialog {
  border-radius: var(--border-radius) !important;
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  backdrop-filter: blur(10px) !important;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5) !important;
}

.el-dialog__header {
  border-bottom: 1px solid var(--border-color) !important;
  padding: 24px 28px !important;
}

.el-dialog__title {
  color: var(--primary-color) !important;
  font-size: 18px !important;
  font-weight: 600 !important;
}

.el-dialog__body {
  padding: 28px !important;
  color: var(--primary-color) !important;
}

.el-dialog__footer {
  border-top: 1px solid var(--border-color) !important;
  padding: 20px 28px !important;
}

/* 通用表单样式 */
.el-form-item__label {
  color: var(--secondary-color) !important;
  font-weight: 500 !important;
}

.el-form-item.is-error .el-input__inner {
  border-color: var(--danger-color) !important;
  box-shadow: 0 0 0 2px rgba(255, 0, 234, 0.2) !important;
}

/* 通用加载样式 */
.el-loading {
  background-color: rgba(10, 10, 10, 0.8) !important;
  backdrop-filter: blur(10px) !important;
}

.el-loading-spinner .path {
  stroke: var(--accent-color) !important;
}

/* 通用消息样式 */
.el-message {
  border-radius: var(--border-radius) !important;
  background-color: var(--surface-color) !important;
  border: 1px solid var(--border-color) !important;
  color: var(--primary-color) !important;
  backdrop-filter: blur(10px) !important;
}

.el-message--success {
  border-left-color: var(--success-color) !important;
}

.el-message--warning {
  border-left-color: var(--warning-color) !important;
}

.el-message--error {
  border-left-color: var(--danger-color) !important;
}

/* 滚动条样式 */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: var(--surface-color);
  border-radius: var(--border-radius);
}

::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: var(--border-radius);
  transition: var(--transition);
}

::-webkit-scrollbar-thumb:hover {
  background: var(--accent-color);
  box-shadow: var(--glow-effect);
}

/* 全局动画 */
@keyframes pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(0, 255, 234, 0.4);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(0, 255, 234, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(0, 255, 234, 0);
  }
}

@keyframes float {
  0% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
  100% {
    transform: translateY(0px);
  }
}

@keyframes gradient-shift {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* 响应式调整 */
@media (max-width: 768px) {
  :root {
    --grid-size: 15px;
  }
}

@media (max-width: 480px) {
  :root {
    --grid-size: 10px;
  }
}
</style>