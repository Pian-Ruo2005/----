<template>
  <div class="checkin-management">
    <div class="glass-card" :class="{ 'hover': isHovered }" @mouseenter="isHovered = true" @mouseleave="isHovered = false">
      <div class="card-header">
        <h3 class="section-title">打卡管理</h3>
        <el-button type="primary" class="neon-button" @click="handleExport">
          <span class="button-text">导出数据</span>
          <div class="button-glow"></div>
        </el-button>
      </div>
      <div class="filter-container">
        <el-date-picker
          v-model="dateRange"
          type="daterange"
          range-separator="至"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          @change="handleDateChange"
          class="input-element"
        />
        <el-select v-model="groupFilter" placeholder="选择组别" @change="handleFilterChange" class="input-element">
          <el-option label="全部" value=""></el-option>
          <el-option label="建模组" value="建模组"></el-option>
          <el-option label="游戏组" value="游戏组"></el-option>
          <el-option label="动画组" value="动画组"></el-option>
          <el-option label="前后端组" value="前后端组"></el-option>
        </el-select>
        <el-input v-model="userFilter" placeholder="搜索用户" @input="handleFilterChange" class="input-element"></el-input>
      </div>
      <div class="table-container">
        <table class="tactile-table">
          <thead>
            <tr>
              <th class="table-header">打卡ID</th>
              <th class="table-header">用户名</th>
              <th class="table-header">组别</th>
              <th class="table-header">小组</th>
              <th class="table-header">打卡时间</th>
              <th class="table-header">状态</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="checkin in filteredCheckins" :key="checkin.id" class="table-row">
              <td>{{ checkin.id }}</td>
              <td>{{ checkin.username }}</td>
              <td>{{ checkin.group }}</td>
              <td>{{ checkin.subGroup }}</td>
              <td>{{ formatDate(checkin.checkinTime) }}</td>
              <td>
                <span :class="['status-tag', getStatusClass(checkin.status)]">
                  {{ getStatusText(checkin.status) }}
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <div class="pagination">
        <div class="pagination-controls">
          <button class="pagination-button" @click="prevPage" :disabled="currentPage === 1">
            <span class="button-icon">‹</span>
          </button>
          <div class="page-numbers">
            <span class="page-number" :class="{ active: page === currentPage }" v-for="page in totalPages" :key="page" @click="currentPage = page">
              {{ page }}
            </span>
          </div>
          <button class="pagination-button" @click="nextPage" :disabled="currentPage === totalPages">
            <span class="button-icon">›</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, reactive } from 'vue'
import { ElMessage } from 'element-plus'

const checkins = ref([
  { id: 1, username: 'user', group: '建模组', subGroup: '建模1组', checkinTime: new Date('2026-03-30 08:30:00'), status: 'normal' },
  { id: 2, username: 'user2', group: '游戏组', subGroup: '游戏2组', checkinTime: new Date('2026-03-30 09:15:00'), status: 'late' },
  { id: 3, username: 'user3', group: '动画组', subGroup: '动画3组', checkinTime: new Date('2026-03-30 08:45:00'), status: 'normal' },
  { id: 4, username: 'user4', group: '前后端组', subGroup: '前后端4组', checkinTime: new Date('2026-03-30 09:30:00'), status: 'late' },
  { id: 5, username: 'user', group: '建模组', subGroup: '建模1组', checkinTime: new Date('2026-03-29 08:20:00'), status: 'normal' },
  { id: 6, username: 'user2', group: '游戏组', subGroup: '游戏2组', checkinTime: new Date('2026-03-29 08:50:00'), status: 'normal' },
  { id: 7, username: 'user3', group: '动画组', subGroup: '动画3组', checkinTime: new Date('2026-03-29 09:20:00'), status: 'late' },
  { id: 8, username: 'user4', group: '前后端组', subGroup: '前后端4组', checkinTime: new Date('2026-03-29 08:35:00'), status: 'normal' }
])

const dateRange = ref([])
const groupFilter = ref('')
const userFilter = ref('')
const isHovered = ref(false)
const currentPage = ref(1)
const pageSize = ref(10)

const filteredCheckins = computed(() => {
  let result = [...checkins.value]
  
  // 日期过滤
  if (dateRange.value && dateRange.value.length === 2) {
    const startDate = new Date(dateRange.value[0])
    const endDate = new Date(dateRange.value[1])
    endDate.setHours(23, 59, 59, 999)
    
    result = result.filter(checkin => {
      const checkinDate = new Date(checkin.checkinTime)
      return checkinDate >= startDate && checkinDate <= endDate
    })
  }
  
  // 组别过滤
  if (groupFilter.value) {
    result = result.filter(checkin => checkin.group === groupFilter.value)
  }
  
  // 用户过滤
  if (userFilter.value) {
    result = result.filter(checkin => checkin.username.includes(userFilter.value))
  }
  
  return result
})

const totalPages = computed(() => {
  return Math.ceil(filteredCheckins.value.length / pageSize.value)
})

const handleDateChange = () => {
  currentPage.value = 1
}

const handleFilterChange = () => {
  currentPage.value = 1
}

const handleCurrentChange = (current) => {
  currentPage.value = current
}

const prevPage = () => {
  if (currentPage.value > 1) {
    currentPage.value--
  }
}

const nextPage = () => {
  if (currentPage.value < totalPages.value) {
    currentPage.value++
  }
}

const handleExport = () => {
  ElMessage.success('数据导出成功')
  // 实际项目中这里会实现Excel导出功能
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
.checkin-management {
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding: 20px;
  min-height: 100vh;
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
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
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.section-title {
  font-size: 20px;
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

.neon-button {
  position: relative;
  background: rgba(0, 255, 255, 0.1);
  border: 1px solid rgba(0, 255, 255, 0.3);
  color: #00ffff;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
}

.neon-button:hover {
  background: rgba(0, 255, 255, 0.2);
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
  transform: translateY(-2px);
}

.neon-button .button-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.2), transparent);
  transition: left 0.6s ease;
}

.neon-button:hover .button-glow {
  left: 100%;
}

.filter-container {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.input-element {
  flex: 1;
  min-width: 200px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: #ffffff;
  transition: all 0.3s ease;
}

.input-element:hover,
.input-element:focus {
  border-color: rgba(0, 255, 255, 0.5);
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
}

.table-container {
  overflow-x: auto;
  margin-bottom: 24px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(8px);
}

.tactile-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.table-header {
  background: rgba(0, 255, 255, 0.1);
  color: #00ffff;
  padding: 14px 16px;
  text-align: left;
  font-weight: 600;
  border-bottom: 1px solid rgba(0, 255, 255, 0.3);
  position: sticky;
  top: 0;
  z-index: 10;
}

.table-row {
  transition: all 0.3s ease;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.table-row:hover {
  background: rgba(0, 255, 255, 0.05);
  transform: scale(1.01);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.tactile-table td {
  padding: 12px 16px;
  color: #ffffff;
}

.status-tag {
  display: inline-block;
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

.pagination {
  margin-top: 24px;
  display: flex;
  justify-content: center;
}

.pagination-controls {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.05);
  padding: 8px 16px;
  border-radius: 25px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.pagination-button {
  background: rgba(0, 255, 255, 0.1);
  border: 1px solid rgba(0, 255, 255, 0.3);
  color: #00ffff;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 16px;
  font-weight: bold;
}

.pagination-button:hover:not(:disabled) {
  background: rgba(0, 255, 255, 0.2);
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
  transform: scale(1.1);
}

.pagination-button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.page-numbers {
  display: flex;
  gap: 8px;
}

.page-number {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #ffffff;
  width: 32px;
  height: 32px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 14px;
}

.page-number:hover {
  background: rgba(0, 255, 255, 0.1);
  border-color: rgba(0, 255, 255, 0.3);
  color: #00ffff;
}

.page-number.active {
  background: rgba(0, 255, 255, 0.2);
  border-color: rgba(0, 255, 255, 0.5);
  color: #00ffff;
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
}

/* 响应式调整 */
@media (max-width: 768px) {
  .checkin-management {
    padding: 16px;
  }
  
  .glass-card {
    padding: 20px;
  }
  
  .card-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  
  .neon-button {
    width: 100%;
    text-align: center;
  }
  
  .filter-container {
    flex-direction: column;
    gap: 12px;
  }
  
  .input-element {
    width: 100%;
    min-width: unset;
  }
  
  .tactile-table {
    font-size: 13px;
  }
  
  .table-header,
  .tactile-table td {
    padding: 10px 12px;
  }
  
  .pagination-controls {
    flex-wrap: wrap;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .checkin-management {
    padding: 12px;
  }
  
  .glass-card {
    padding: 16px;
  }
  
  .section-title {
    font-size: 18px;
  }
  
  .tactile-table {
    font-size: 12px;
  }
  
  .table-header,
  .tactile-table td {
    padding: 8px 10px;
  }
  
  .status-tag {
    padding: 2px 8px;
    font-size: 11px;
    min-width: 50px;
  }
}
</style>