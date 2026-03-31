<template>
  <div class="user-dashboard">
    <el-card class="info-card">
      <template #header>
        <div class="card-header">
          <span>个人信息</span>
        </div>
      </template>
      <div class="user-info">
        <div class="info-item">
          <span class="label">用户名：</span>
          <span class="value">{{ username }}</span>
        </div>
        <div class="info-item">
          <span class="label">所属组别：</span>
          <span class="value">{{ group }}</span>
        </div>
        <div class="info-item">
          <span class="label">所属小组：</span>
          <span class="value">{{ subGroup }}</span>
        </div>
        <div class="info-item">
          <span class="label">今日状态：</span>
          <span class="value">
            <el-tag :type="todayStatus.type">{{ todayStatus.text }}</el-tag>
          </span>
        </div>
      </div>
    </el-card>
    <el-card class="checkin-card">
      <template #header>
        <div class="card-header">
          <span>每日打卡</span>
        </div>
      </template>
      <div class="checkin-container">
        <div class="checkin-info">
          <p>当前时间：{{ currentTime }}</p>
          <p v-if="lastCheckin">上次打卡时间：{{ formatDate(lastCheckin) }}</p>
        </div>
        <el-button 
          v-if="!hasCheckedInToday" 
          type="primary" 
          size="large" 
          @click="handleCheckin"
          class="checkin-btn"
        >
          立即打卡
        </el-button>
        <el-button 
          v-else 
          type="success" 
          size="large" 
          disabled
          class="checkin-btn"
        >
          今日已打卡
        </el-button>
      </div>
    </el-card>
    <el-card class="stats-card">
      <template #header>
        <div class="card-header">
          <span>打卡统计</span>
        </div>
      </template>
      <div class="stats-container">
        <div class="stat-item">
          <div class="stat-value">{{ totalCheckins }}</div>
          <div class="stat-label">总打卡次数</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">{{ normalCheckins }}</div>
          <div class="stat-label">正常打卡</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">{{ lateCheckins }}</div>
          <div class="stat-label">迟到次数</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">{{ attendanceRate }}%</div>
          <div class="stat-label">出勤率</div>
        </div>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { ElMessage } from 'element-plus'

const username = ref(localStorage.getItem('username') || '')
const group = ref(localStorage.getItem('group') || '')
const subGroup = ref(localStorage.getItem('subGroup') || '')
const currentTime = ref('')
const hasCheckedInToday = ref(false)
const lastCheckin = ref(null)
const todayStatus = ref({ type: 'info', text: '未打卡' })

// 模拟打卡数据
const checkins = ref([
  { id: 1, checkinTime: new Date('2026-03-30 08:30:00'), status: 'normal' },
  { id: 2, checkinTime: new Date('2026-03-29 08:20:00'), status: 'normal' },
  { id: 3, checkinTime: new Date('2026-03-28 09:15:00'), status: 'late' },
  { id: 4, checkinTime: new Date('2026-03-27 08:45:00'), status: 'normal' },
  { id: 5, checkinTime: new Date('2026-03-26 08:30:00'), status: 'normal' }
])

const totalCheckins = computed(() => checkins.value.length)
const normalCheckins = computed(() => checkins.value.filter(c => c.status === 'normal').length)
const lateCheckins = computed(() => checkins.value.filter(c => c.status === 'late').length)
const attendanceRate = computed(() => {
  // 假设本月有30天
  return Math.round((checkins.value.length / 30) * 100)
})

const updateCurrentTime = () => {
  currentTime.value = new Date().toLocaleString('zh-CN')
}

const checkTodayStatus = () => {
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  
  const todayCheckin = checkins.value.find(c => {
    const checkinDate = new Date(c.checkinTime)
    checkinDate.setHours(0, 0, 0, 0)
    return checkinDate.getTime() === today.getTime()
  })
  
  if (todayCheckin) {
    hasCheckedInToday.value = true
    todayStatus.value = {
      type: todayCheckin.status === 'normal' ? 'success' : 'warning',
      text: todayCheckin.status === 'normal' ? '已打卡（正常）' : '已打卡（迟到）'
    }
  } else {
    hasCheckedInToday.value = false
    todayStatus.value = { type: 'info', text: '未打卡' }
  }
  
  // 获取最后一次打卡记录
  if (checkins.value.length > 0) {
    const sortedCheckins = [...checkins.value].sort((a, b) => new Date(b.checkinTime) - new Date(a.checkinTime))
    lastCheckin.value = sortedCheckins[0].checkinTime
  }
}

const handleCheckin = () => {
  const now = new Date()
  const checkinTime = now.getHours() * 60 + now.getMinutes()
  const lateTime = 9 * 60 // 9:00 为迟到时间
  
  const status = checkinTime <= lateTime ? 'normal' : 'late'
  
  const newCheckin = {
    id: checkins.value.length + 1,
    checkinTime: now,
    status: status
  }
  
  checkins.value.push(newCheckin)
  hasCheckedInToday.value = true
  todayStatus.value = {
    type: status === 'normal' ? 'success' : 'warning',
    text: status === 'normal' ? '已打卡（正常）' : '已打卡（迟到）'
  }
  lastCheckin.value = now
  
  ElMessage.success('打卡成功！')
}

const formatDate = (date) => {
  if (!date) return ''
  const d = new Date(date)
  return d.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
}

onMounted(() => {
  updateCurrentTime()
  checkTodayStatus()
  const timer = setInterval(updateCurrentTime, 1000)
  onUnmounted(() => clearInterval(timer))
})
</script>

<style scoped>
.user-dashboard {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color);
}

.card-header span {
  font-size: 14px;
  font-weight: 600;
  color: var(--primary-color);
}

.user-info {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 24px;
  background-color: var(--surface-color);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  border: 1px solid var(--border-color);
  box-shadow: 0 4px 20px rgba(0, 255, 234, 0.1);
}

.info-item {
  display: flex;
  align-items: center;
  padding: 16px 20px;
  border-radius: 8px;
  background-color: rgba(0, 255, 234, 0.08);
  border: 1px solid rgba(0, 255, 234, 0.15);
  transition: var(--transition);
}

.info-item:hover {
  background-color: rgba(0, 255, 234, 0.15);
  border-color: rgba(0, 255, 234, 0.3);
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.2);
}

.label {
  width: 120px;
  font-weight: 700;
  color: var(--accent-color);
  font-size: 15px;
  transition: var(--transition);
  text-shadow: 0 0 5px rgba(0, 255, 234, 0.3);
}

.value {
  color: var(--primary-color);
  font-weight: 600;
  font-size: 15px;
  transition: var(--transition);
  text-shadow: 0 0 3px rgba(255, 255, 255, 0.2);
}

.info-item:hover .label {
  color: var(--accent-color);
  text-shadow: 0 0 8px rgba(0, 255, 234, 0.6);
}

.info-item:hover .value {
  color: var(--accent-color);
  text-shadow: 0 0 8px rgba(0, 255, 234, 0.6);
}

.checkin-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  padding: 32px 20px;
  background-color: var(--surface-color);
  border-radius: var(--border-radius);
  margin: 16px 0;
}

.checkin-info {
  text-align: center;
  color: var(--secondary-color);
}

.checkin-info p {
  margin: 8px 0;
  font-size: 14px;
}

.checkin-btn {
  width: 200px;
  height: 48px;
  font-size: 16px;
  font-weight: 500;
  transition: var(--transition);
}

.checkin-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 112, 243, 0.2);
}

.stats-container {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 20px;
  padding: 0 4px;
}

.stat-item {
  flex: 1;
  min-width: 120px;
  text-align: center;
  padding: 20px 16px;
  background-color: var(--surface-color);
  border-radius: var(--border-radius);
  border: 1px solid var(--border-color);
  transition: var(--transition);
}

.stat-item:hover {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  transform: translateY(-2px);
}

.stat-value {
  font-size: 20px;
  font-weight: 600;
  color: var(--accent-color);
  margin-bottom: 8px;
}

.stat-label {
  font-size: 13px;
  color: var(--secondary-color);
}

/* 响应式调整 */
@media (max-width: 768px) {
  .card-header {
    padding: 14px 16px;
  }
  
  .user-info {
    gap: 10px;
  }
  
  .checkin-container {
    padding: 24px 16px;
    gap: 20px;
  }
  
  .checkin-btn {
    width: 180px;
    height: 44px;
    font-size: 15px;
  }
  
  .stats-container {
    gap: 12px;
  }
  
  .stat-item {
    min-width: 100px;
    padding: 16px 12px;
  }
  
  .stat-value {
    font-size: 18px;
  }
}

@media (max-width: 480px) {
  .info-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }
  
  .label {
    width: 100%;
  }
  
  .checkin-btn {
    width: 100%;
  }
  
  .stats-container {
    flex-direction: column;
  }
  
  .stat-item {
    min-width: 100%;
  }
}
</style>