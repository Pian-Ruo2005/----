<template>
  <div class="user-management">
    <el-card>
      <template #header>
        <div class="card-header">
          <span>用户管理</span>
          <el-button type="primary" @click="handleAddUser">添加用户</el-button>
        </div>
      </template>
      <el-table :data="users" style="width: 100%">
        <el-table-column prop="id" label="用户ID" width="80"></el-table-column>
        <el-table-column prop="username" label="用户名"></el-table-column>
        <el-table-column prop="role" label="角色" width="100">
          <template #default="scope">
            <el-tag :type="scope.row.role === 'admin' ? 'primary' : 'info'">
              {{ scope.row.role === 'admin' ? '管理员' : '普通用户' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="group" label="组别"></el-table-column>
        <el-table-column prop="subGroup" label="小组"></el-table-column>
        <el-table-column label="操作" width="200">
          <template #default="scope">
            <el-button type="primary" size="small" @click="handleEditUser(scope.row)">编辑</el-button>
            <el-button type="danger" size="small" @click="handleDeleteUser(scope.row.id)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
      <div class="pagination">
        <el-pagination
          layout="prev, pager, next"
          :total="users.length"
          :page-size="10"
          @current-change="handleCurrentChange"
        ></el-pagination>
      </div>
    </el-card>

    <!-- 添加/编辑用户对话框 -->
    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="500px"
    >
      <el-form :model="form" :rules="rules" ref="formRef">
        <el-form-item label="用户名" prop="username">
          <el-input v-model="form.username"></el-input>
        </el-form-item>
        <el-form-item label="密码" prop="password">
          <el-input v-model="form.password" type="password"></el-input>
        </el-form-item>
        <el-form-item label="角色" prop="role">
          <el-select v-model="form.role" placeholder="请选择角色">
            <el-option label="管理员" value="admin"></el-option>
            <el-option label="普通用户" value="user"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="组别" prop="group">
          <el-select v-model="form.group" placeholder="请选择组别">
            <el-option label="建模组" value="建模组"></el-option>
            <el-option label="游戏组" value="游戏组"></el-option>
            <el-option label="动画组" value="动画组"></el-option>
            <el-option label="前后端组" value="前后端组"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="小组" prop="subGroup">
          <el-select v-model="form.subGroup" placeholder="请选择小组">
            <el-option v-for="i in 5" :key="i" :label="form.group + i + '组'" :value="form.group + i + '组'"></el-option>
          </el-select>
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" @click="handleSubmit">确定</el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import { ElMessage } from 'element-plus'

// 从本地存储读取用户数据，默认包含管理员账号
const users = ref(() => {
  const storedUsers = JSON.parse(localStorage.getItem('users') || '[]')
  // 确保管理员账号存在
  const adminExists = storedUsers.some(user => user.username === 'admin' && user.role === 'admin')
  if (!adminExists) {
    storedUsers.unshift({ id: 1, username: 'admin', role: 'admin', group: '建模组', subGroup: '建模1组' })
    localStorage.setItem('users', JSON.stringify(storedUsers))
  }
  return storedUsers
})

const dialogVisible = ref(false)
const dialogTitle = ref('添加用户')
const formRef = ref(null)

const form = reactive({
  id: '',
  username: '',
  password: '',
  role: 'user',
  group: '',
  subGroup: ''
})

const rules = {
  username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
  password: [{ required: true, message: '请输入密码', trigger: 'blur' }],
  role: [{ required: true, message: '请选择角色', trigger: 'change' }],
  group: [{ required: true, message: '请选择组别', trigger: 'change' }],
  subGroup: [{ required: true, message: '请选择小组', trigger: 'change' }]
}

const handleAddUser = () => {
  dialogTitle.value = '添加用户'
  form.id = ''
  form.username = ''
  form.password = ''
  form.role = 'user'
  form.group = ''
  form.subGroup = ''
  dialogVisible.value = true
}

const handleEditUser = (row) => {
  dialogTitle.value = '编辑用户'
  form.id = row.id
  form.username = row.username
  form.password = ''
  form.role = row.role
  form.group = row.group
  form.subGroup = row.subGroup
  dialogVisible.value = true
}

const handleDeleteUser = (id) => {
  // 禁止删除管理员账号
  if (id === 1) {
    ElMessage.warning('管理员账号不能删除')
    return
  }
  
  ElMessage.confirm('确定要删除该用户吗？', '删除确认', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    const index = users.value.findIndex(user => user.id === id)
    if (index !== -1) {
      users.value.splice(index, 1)
      // 更新本地存储
      localStorage.setItem('users', JSON.stringify(users.value))
      ElMessage.success('删除成功')
    }
  })
}

const handleSubmit = () => {
  formRef.value.validate((valid) => {
    if (valid) {
      if (form.id) {
        // 编辑用户
        const index = users.value.findIndex(user => user.id === form.id)
        if (index !== -1) {
          users.value[index] = {
            ...users.value[index],
            username: form.username,
            role: form.role,
            group: form.group,
            subGroup: form.subGroup
          }
          // 更新本地存储
          localStorage.setItem('users', JSON.stringify(users.value))
          ElMessage.success('编辑成功')
        }
      } else {
        // 添加用户
        const newUser = {
          id: Date.now(),
          username: form.username,
          role: form.role,
          group: form.group,
          subGroup: form.subGroup
        }
        users.value.push(newUser)
        // 更新本地存储
        localStorage.setItem('users', JSON.stringify(users.value))
        ElMessage.success('添加成功')
      }
      dialogVisible.value = false
    }
  })
}

const handleCurrentChange = (current) => {
  console.log('当前页码:', current)
}
</script>

<style scoped>
.user-management {
  display: flex;
  flex-direction: column;
  gap: 32px;
  position: relative;
  z-index: 1;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 1px solid var(--border-color);
  position: relative;
}

.card-header::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--accent-color), transparent);
}

.card-header span {
  font-size: 16px;
  font-weight: 700;
  color: var(--primary-color);
  text-shadow: 0 0 10px rgba(0, 255, 234, 0.3);
  position: relative;
  display: inline-block;
}

.card-header span::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), transparent);
  border-radius: 2px;
}

.pagination {
  margin-top: 28px;
  display: flex;
  justify-content: flex-end;
}

.dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 16px;
}

/* 表格样式 */
.el-table {
  margin-top: 20px;
  border-radius: var(--border-radius) !important;
  overflow: hidden;
  position: relative;
  background-color: #2a2a2a !important;
  backdrop-filter: blur(10px) !important;
  border: 1px solid var(--border-color) !important;
}

.el-table::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-color-secondary));
  animation: gradient-shift 3s ease-in-out infinite;
  background-size: 200% 200%;
  z-index: 1;
}

.el-table th {
  background-color: rgba(0, 255, 234, 0.15) !important;
  color: var(--accent-color) !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  border-bottom: 1px solid var(--border-color) !important;
  padding: 14px 16px !important;
  text-shadow: 0 0 5px rgba(0, 255, 234, 0.3);
}

.el-table td {
  color: var(--primary-color) !important;
  font-weight: 600 !important;
  font-size: 15px !important;
  border-bottom: 1px solid var(--border-color) !important;
  padding: 14px 16px !important;
  background-color: #2a2a2a !important;
  transition: var(--transition) !important;
  text-shadow: 0 0 3px rgba(255, 255, 255, 0.2);
}

.el-table__row {
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.el-table__row:hover {
  background-color: rgba(0, 255, 234, 0.1) !important;
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.2);
}

.el-table__row:hover td {
  color: var(--accent-color) !important;
  background-color: rgba(0, 255, 234, 0.05) !important;
  text-shadow: 0 0 8px rgba(0, 255, 234, 0.5);
}

/* 按钮样式 */
.el-button {
  font-size: 13px;
  padding: 8px 16px;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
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

.el-button:hover {
  transform: translateY(-2px);
  box-shadow: var(--box-shadow);
}

.el-button--primary:hover {
  box-shadow: var(--glow-effect);
}

/* 标签样式 */
.el-tag {
  border-radius: var(--border-radius) !important;
  font-size: 12px !important;
  padding: 4px 12px !important;
  border: 1px solid var(--border-color) !important;
  background-color: rgba(26, 26, 26, 0.8) !important;
  color: var(--primary-color) !important;
  transition: var(--transition) !important;
}

.el-tag:hover {
  transform: scale(1.05) !important;
  box-shadow: var(--box-shadow) !important;
  border-color: var(--accent-color) !important;
}

/* 表单样式 */
.el-form-item__label {
  color: var(--secondary-color) !important;
  font-weight: 600 !important;
  font-size: 14px !important;
}

.el-form-item:focus-within .el-form-item__label {
  color: var(--accent-color) !important;
  text-shadow: 0 0 5px rgba(0, 255, 234, 0.5) !important;
}

.el-input__wrapper {
  background-color: rgba(26, 26, 26, 0.8) !important;
  backdrop-filter: blur(10px) !important;
  border: 1px solid var(--border-color) !important;
  transition: var(--transition) !important;
}

.el-input__wrapper:hover {
  border-color: var(--accent-color) !important;
  box-shadow: 0 0 10px rgba(0, 255, 234, 0.2) !important;
}

.el-input__wrapper.is-focus {
  border-color: var(--accent-color) !important;
  box-shadow: var(--glow-effect) !important;
  transform: scale(1.02) !important;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .user-management {
    gap: 24px;
  }
  
  .card-header {
    padding: 16px 20px;
  }
  
  .card-header span {
    font-size: 14px;
  }
  
  .pagination {
    margin-top: 24px;
  }
  
  .el-table {
    font-size: 13px;
  }
  
  .el-button {
    font-size: 12px;
    padding: 6px 12px;
  }
}

@media (max-width: 480px) {
  .card-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  
  .card-header .el-button {
    width: 100%;
  }
  
  .el-table {
    font-size: 12px;
  }
  
  .el-table-column {
    padding: 8px 4px;
  }
  
  .dialog-footer {
    flex-direction: column;
    gap: 8px;
  }
  
  .dialog-footer .el-button {
    width: 100%;
  }
}

/* 动画效果 */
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
</style>