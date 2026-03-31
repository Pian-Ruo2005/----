<template>
  <div class="admin-container">
    <div class="sidebar">
      <div class="logo">
        <h2>打卡管理系统</h2>
      </div>
      <el-menu
        :default-active="activeMenu"
        class="sidebar-menu"
        router
      >
        <el-menu-item index="/admin/dashboard">
          <el-icon><HomeFilled /></el-icon>
          <span>仪表盘</span>
        </el-menu-item>
        <el-menu-item index="/admin/users">
          <el-icon><UserFilled /></el-icon>
          <span>用户管理</span>
        </el-menu-item>
        <el-menu-item index="/admin/groups">
          <el-icon><Collection /></el-icon>
          <span>组别管理</span>
        </el-menu-item>
        <el-menu-item index="/admin/checkin">
          <el-icon><Clock /></el-icon>
          <span>打卡管理</span>
        </el-menu-item>
        <el-menu-item index="/admin/statistics">
          <el-icon><DataAnalysis /></el-icon>
          <span>数据统计</span>
        </el-menu-item>
      </el-menu>
      <div class="logout">
        <el-button type="primary" @click="handleLogout">退出登录</el-button>
      </div>
    </div>
    <div class="main-content">
      <div class="header">
        <h1>{{ pageTitle }}</h1>
      </div>
      <div class="content">
        <router-view />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { HomeFilled, UserFilled, Collection, Clock, DataAnalysis } from '@element-plus/icons-vue'

const router = useRouter()
const route = useRoute()

const activeMenu = computed(() => route.path)

const pageTitle = computed(() => {
  const titles = {
    '/admin/dashboard': '仪表盘',
    '/admin/users': '用户管理',
    '/admin/groups': '组别管理',
    '/admin/checkin': '打卡管理',
    '/admin/statistics': '数据统计'
  }
  return titles[route.path] || '仪表盘'
})

const handleLogout = () => {
  localStorage.removeItem('userRole')
  localStorage.removeItem('username')
  router.push('/login')
}
</script>

<style scoped>
.admin-container {
  display: flex;
  height: 100vh;
  background-color: var(--background-color);
  position: relative;
  overflow: hidden;
}

/* 背景装饰元素 */
.admin-container::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 50%;
  height: 100%;
  background: radial-gradient(circle, rgba(0, 255, 234, 0.05) 0%, transparent 70%);
  z-index: 0;
}

.sidebar {
  width: 220px;
  background-color: rgba(26, 26, 26, 0.9);
  color: var(--primary-color);
  display: flex;
  flex-direction: column;
  border-right: 1px solid var(--border-color);
  transition: var(--transition);
  backdrop-filter: blur(15px);
  position: relative;
  z-index: 1;
  box-shadow: 2px 0 20px rgba(0, 0, 0, 0.3);
}

.sidebar::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 3px;
  background: linear-gradient(to bottom, var(--accent-color), var(--accent-color-secondary));
  animation: gradient-shift 3s ease-in-out infinite;
  background-size: 100% 200%;
}

.sidebar:hover {
  transform: translateX(5px);
  box-shadow: 5px 0 30px rgba(0, 255, 234, 0.1);
}

.logo {
  padding: 32px 24px;
  border-bottom: 1px solid var(--border-color);
  position: relative;
}

.logo::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--accent-color), transparent);
}

.logo h2 {
  font-size: 18px;
  margin: 0;
  text-align: center;
  font-weight: 700;
  color: var(--primary-color);
  text-shadow: 0 0 10px rgba(0, 255, 234, 0.5);
  position: relative;
}

.logo h2::before {
  content: '';
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-color-secondary));
  border-radius: 2px;
}

.logo h2::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color-secondary), var(--accent-color));
  border-radius: 2px;
}

.sidebar-menu {
  flex: 1;
  background-color: transparent !important;
  border-right: none !important;
  padding: 20px 0;
}

.sidebar-menu .el-menu-item {
  color: var(--secondary-color) !important;
  margin: 8px 12px;
  height: 48px;
  line-height: 48px;
  font-size: 14px;
  border-radius: var(--border-radius);
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.sidebar-menu .el-menu-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 234, 0.1), transparent);
  transition: var(--transition);
}

.sidebar-menu .el-menu-item:hover::before {
  left: 100%;
}

.sidebar-menu .el-menu-item:hover {
  background-color: rgba(0, 255, 234, 0.1) !important;
  color: var(--primary-color) !important;
  transform: translateX(8px);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.1);
}

.sidebar-menu .el-menu-item.is-active {
  background-color: rgba(0, 255, 234, 0.15) !important;
  color: var(--accent-color) !important;
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.2);
  transform: translateX(8px);
}

.sidebar-menu .el-menu-item.is-active::after {
  content: '';
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  width: 8px;
  height: 8px;
  background: var(--accent-color);
  border-radius: 50%;
  box-shadow: 0 0 10px var(--accent-color);
  animation: pulse 2s ease-in-out infinite;
}

.logout {
  padding: 24px;
  border-top: 1px solid var(--border-color);
  position: relative;
}

.logout::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--accent-color), transparent);
}

.logout .el-button {
  width: 100%;
  height: 44px;
  font-weight: 600;
  transition: var(--transition);
}

.logout .el-button:hover {
  transform: translateY(-2px);
  box-shadow: var(--glow-effect);
}

.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
  z-index: 1;
}

.header {
  padding: 24px 32px;
  background-color: rgba(26, 26, 26, 0.9);
  border-bottom: 1px solid var(--border-color);
  backdrop-filter: blur(15px);
  transition: var(--transition);
  position: relative;
}

.header::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--accent-color), transparent);
}

.header:hover {
  box-shadow: 0 4px 20px rgba(0, 255, 234, 0.1);
}

.header h1 {
  font-size: 24px;
  margin: 0;
  color: var(--primary-color);
  font-weight: 700;
  text-shadow: 0 0 10px rgba(0, 255, 234, 0.3);
  position: relative;
  display: inline-block;
}

.header h1::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), transparent);
  border-radius: 2px;
}

.content {
  flex: 1;
  padding: 32px;
  overflow-y: auto;
  background-color: var(--surface-color);
  position: relative;
}

.content::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: var(--grid-pattern);
  background-size: var(--grid-size) var(--grid-size);
  opacity: 0.5;
  pointer-events: none;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .sidebar {
    width: 200px;
  }
  
  .logo {
    padding: 28px 20px;
  }
  
  .logo h2 {
    font-size: 16px;
  }
  
  .sidebar-menu .el-menu-item {
    margin: 6px 10px;
    height: 44px;
    line-height: 44px;
    font-size: 13px;
  }
  
  .logout {
    padding: 20px;
  }
  
  .header {
    padding: 20px 24px;
  }
  
  .header h1 {
    font-size: 20px;
  }
  
  .content {
    padding: 24px;
  }
}

@media (max-width: 480px) {
  .sidebar {
    width: 180px;
  }
  
  .logo {
    padding: 24px 16px;
  }
  
  .logo h2 {
    font-size: 14px;
  }
  
  .sidebar-menu .el-menu-item {
    margin: 4px 8px;
    height: 40px;
    line-height: 40px;
    font-size: 12px;
  }
  
  .logout {
    padding: 16px;
  }
  
  .header {
    padding: 16px 20px;
  }
  
  .header h1 {
    font-size: 18px;
  }
  
  .content {
    padding: 20px;
  }
}

/* 动画效果 */
@keyframes pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(0, 255, 234, 0.7);
    transform: translateY(-50%) scale(1);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(0, 255, 234, 0);
    transform: translateY(-50%) scale(1.1);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(0, 255, 234, 0);
    transform: translateY(-50%) scale(1);
  }
}

@keyframes gradient-shift {
  0% {
    background-position: 0% 0%;
  }
  50% {
    background-position: 0% 100%;
  }
  100% {
    background-position: 0% 0%;
  }
}
</style>