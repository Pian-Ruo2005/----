<template>
  <div class="admin-dashboard">
    <div class="stats-grid">
      <div class="stat-card" :class="{ 'hover': isHovered1 }" @mouseenter="isHovered1 = true" @mouseleave="isHovered1 = false">
        <div class="stat-icon">
          <el-icon><UserFilled /></el-icon>
        </div>
        <div class="stat-content">
          <div class="stat-value">{{ userCount }}</div>
          <div class="stat-label">总用户数</div>
        </div>
      </div>
      <div class="stat-card" :class="{ 'hover': isHovered2 }" @mouseenter="isHovered2 = true" @mouseleave="isHovered2 = false">
        <div class="stat-icon">
          <el-icon><Collection /></el-icon>
        </div>
        <div class="stat-content">
          <div class="stat-value">{{ groupCount }}</div>
          <div class="stat-label">总组数</div>
        </div>
      </div>
      <div class="stat-card" :class="{ 'hover': isHovered3 }" @mouseenter="isHovered3 = true" @mouseleave="isHovered3 = false">
        <div class="stat-icon">
          <el-icon><Clock /></el-icon>
        </div>
        <div class="stat-content">
          <div class="stat-value">{{ checkinCount }}</div>
          <div class="stat-label">今日打卡</div>
        </div>
      </div>
      <div class="stat-card" :class="{ 'hover': isHovered4 }" @mouseenter="isHovered4 = true" @mouseleave="isHovered4 = false">
        <div class="stat-icon">
          <el-icon><DataAnalysis /></el-icon>
        </div>
        <div class="stat-content">
          <div class="stat-value">{{ attendanceRate }}%</div>
          <div class="stat-label">出勤率</div>
        </div>
      </div>
    </div>
    
    <div class="recent-activities">
      <div class="glass-card" :class="{ 'hover': isHovered5 }" @mouseenter="isHovered5 = true" @mouseleave="isHovered5 = false">
        <div class="card-header">
          <h3 class="section-title">最近打卡记录</h3>
        </div>
        <div class="activity-list">
          <div class="activity-item" v-for="activity in recentActivities" :key="activity.id">
            <div class="activity-user">
              <div class="user-avatar">{{ activity.username.charAt(0).toUpperCase() }}</div>
              <div class="user-info">
                <div class="username">{{ activity.username }}</div>
                <div class="user-group">{{ activity.group }} - {{ activity.subGroup }}</div>
              </div>
            </div>
            <div class="activity-time">{{ formatDate(activity.checkinTime) }}</div>
            <div :class="['activity-status', getStatusClass(activity.status)]">
              {{ getStatusText(activity.status) }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { UserFilled, Collection, Clock, DataAnalysis } from '@element-plus/icons-vue'

const isHovered1 = ref(false)
const isHovered2 = ref(false)
const isHovered3 = ref(false)
const isHovered4 = ref(false)
const isHovered5 = ref(false)

const userCount = ref(42)
const groupCount = ref(8)
const checkinCount = ref(38)
const attendanceRate = ref(90)

const recentActivities = ref([
  { id: 1, username: 'user', group: '建模组', subGroup: '建模1组', checkinTime: new Date('2026-03-30 08:30:00'), status: 'normal' },
  { id: 2, username: 'user2', group: '游戏组', subGroup: '游戏2组', checkinTime: new Date('2026-03-30 09:15:00'), status: 'late' },
  { id: 3, username: 'user3', group: '动画组', subGroup: '动画3组', checkinTime: new Date('2026-03-30 08:45:00'), status: 'normal' },
  { id: 4, username: 'user4', group: '前后端组', subGroup: '前后端4组', checkinTime: new Date('2026-03-30 09:30:00'), status: 'late' },
  { id: 5, username: 'user5', group: '建模组', subGroup: '建模1组', checkinTime: new Date('2026-03-30 08:20:00'), status: 'normal' }
])

const formatDate = (date) => {
  if (!date) return ''
  const d = new Date(date)
  return d.toLocaleString('zh-CN', {
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const getStatusClass = (status) => {
  switch (status) {
    case 'normal': return 'status-normal'
    case 'late': return 'status-late'
    case 'absent': return 'status-absent'
    default: return 'status-info'
  }
}

const getStatusText = (status) => {
  switch (status) {
    case 'normal': return '正常'
    case 'late': return '迟到'
    case 'absent': return '缺勤'
    default: return '未知'
  }
}
</script>

<style scoped>
.admin-dashboard {
  display: flex;
  flex-direction: column;
  gap: 24px;
  min-height: 100vh;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 24px;
}

.stat-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  padding: 24px;
  display: flex;
  align-items: center;
  gap: 16px;
  transition: all 0.3s ease-in-out;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.5), transparent);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.stat-card:hover::before {
  transform: scaleX(1);
}

.stat-card.hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 255, 255, 0.2);
  border-color: rgba(0, 255, 255, 0.3);
}

.stat-icon {
  width: 50px;
  height: 50px;
  background: rgba(0, 255, 255, 0.1);
  border: 1px solid rgba(0, 255, 255, 0.3);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #00ffff;
  font-size: 20px;
  transition: all 0.3s ease;
}

.stat-card:hover .stat-icon {
  background: rgba(0, 255, 255, 0.2);
  box-shadow: 0 0 15px rgba(0, 255, 255, 0.5);
  transform: scale(1.1);
}

.stat-content {
  flex: 1;
}

.stat-value {
  font-size: 24px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 4px;
  text-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
}

.stat-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.7);
}

.recent-activities {
  flex: 1;
}

.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease-in-out;
  position: relative;
  overflow: hidden;
}

.glass-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.5), transparent);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.glass-card:hover::before {
  transform: scaleX(1);
}

.glass-card.hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 255, 255, 0.2);
  border-color: rgba(0, 255, 255, 0.3);
}

.card-header {
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.section-title {
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  margin: 0;
  text-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
  position: relative;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, #00ffff, transparent);
  border-radius: 1px;
}

.activity-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.activity-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  transition: all 0.3s ease;
}

.activity-item:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(0, 255, 255, 0.2);
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.activity-user {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
}

.user-avatar {
  width: 40px;
  height: 40px;
  background: rgba(0, 255, 255, 0.1);
  border: 1px solid rgba(0, 255, 255, 0.3);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #00ffff;
  font-weight: 600;
  font-size: 16px;
}

.user-info {
  flex: 1;
}

.username {
  font-size: 14px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 2px;
}

.user-group {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
}

.activity-time {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
  white-space: nowrap;
}

.activity-status {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  text-align: center;
  min-width: 60px;
  transition: all 0.3s ease;
}

.status-normal {
  background: rgba(0, 255, 128, 0.2);
  color: #00ff80;
  border: 1px solid rgba(0, 255, 128, 0.4);
  box-shadow: 0 0 8px rgba(0, 255, 128, 0.3);
}

.status-late {
  background: rgba(255, 204, 0, 0.2);
  color: #ffcc00;
  border: 1px solid rgba(255, 204, 0, 0.4);
  box-shadow: 0 0 8px rgba(255, 204, 0, 0.3);
}

.status-absent {
  background: rgba(255, 69, 0, 0.2);
  color: #ff4500;
  border: 1px solid rgba(255, 69, 0, 0.4);
  box-shadow: 0 0 8px rgba(255, 69, 0, 0.3);
}

.status-info {
  background: rgba(100, 149, 237, 0.2);
  color: #6495ed;
  border: 1px solid rgba(100, 149, 237, 0.4);
  box-shadow: 0 0 8px rgba(100, 149, 237, 0.3);
}

/* 响应式调整 */
@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
  
  .stat-card {
    padding: 20px;
  }
  
  .stat-value {
    font-size: 20px;
  }
  
  .stat-label {
    font-size: 13px;
  }
  
  .glass-card {
    padding: 20px;
  }
  
  .activity-item {
    padding: 14px;
  }
  
  .user-avatar {
    width: 36px;
    height: 36px;
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .stat-card {
    padding: 16px;
  }
  
  .stat-icon {
    width: 40px;
    height: 40px;
    font-size: 16px;
  }
  
  .stat-value {
    font-size: 18px;
  }
  
  .glass-card {
    padding: 16px;
  }
  
  .section-title {
    font-size: 16px;
  }
  
  .activity-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
  
  .activity-time {
    align-self: flex-end;
  }
}
</style>