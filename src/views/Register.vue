<template>
  <div class="register-container">
    <div class="register-form">
      <div class="form-header">
        <h2>用户注册</h2>
        <p class="form-subtitle">请填写以下信息完成注册</p>
      </div>
      <el-form :model="registerForm" :rules="rules" ref="registerFormRef" class="register-form-content">
        <el-form-item label="用户名" prop="username" class="form-item">
          <div class="input-wrapper">
            <el-input v-model="registerForm.username" placeholder="请输入用户名" class="register-input">
              <template #prefix>
                <el-icon class="input-icon"><User /></el-icon>
              </template>
            </el-input>
          </div>
        </el-form-item>
        <el-form-item label="密码" prop="password" class="form-item">
          <div class="input-wrapper">
            <el-input v-model="registerForm.password" type="password" placeholder="请输入密码" class="register-input">
              <template #prefix>
                <el-icon class="input-icon"><Lock /></el-icon>
              </template>
            </el-input>
          </div>
        </el-form-item>
        <el-form-item label="确认密码" prop="confirmPassword" class="form-item">
          <div class="input-wrapper">
            <el-input v-model="registerForm.confirmPassword" type="password" placeholder="请确认密码" class="register-input">
              <template #prefix>
                <el-icon class="input-icon"><Lock /></el-icon>
              </template>
            </el-input>
          </div>
        </el-form-item>
        <el-form-item label="组别" prop="group" class="form-item">
          <div class="input-wrapper">
            <el-select v-model="registerForm.group" placeholder="请选择组别" class="register-select">
              <el-option v-for="group in groups" :key="group" :label="group" :value="group"></el-option>
            </el-select>
          </div>
        </el-form-item>
        <el-form-item label="小组" prop="subGroup" class="form-item">
          <div class="input-wrapper">
            <el-select v-model="registerForm.subGroup" placeholder="请选择小组" class="register-select" :disabled="!registerForm.group">
              <el-option v-for="subGroup in subGroups" :key="subGroup" :label="subGroup" :value="subGroup"></el-option>
            </el-select>
          </div>
        </el-form-item>
        <el-form-item class="form-item submit-item">
          <el-button type="primary" @click="handleRegister" class="register-btn">注册</el-button>
          <el-button @click="goToLogin" class="login-btn">已有账号？去登录</el-button>
        </el-form-item>
      </el-form>
      <div class="form-footer">
        <p class="copyright">© 2026 实验室打卡管理系统</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { User, Lock } from '@element-plus/icons-vue'

const router = useRouter()
const registerFormRef = ref(null)

const groups = ['建模组', '游戏组', '动画组', '前后端组']
const subGroups = ref([])

const registerForm = reactive({
  username: '',
  password: '',
  confirmPassword: '',
  group: '',
  subGroup: ''
})

const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 3, max: 20, message: '用户名长度应在3-20个字符之间', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, message: '密码长度至少为6个字符', trigger: 'blur' }
  ],
  confirmPassword: [
    { required: true, message: '请确认密码', trigger: 'blur' },
    {
      validator: (rule, value, callback) => {
        if (value !== registerForm.password) {
          callback(new Error('两次输入的密码不一致'))
        } else {
          callback()
        }
      },
      trigger: 'blur'
    }
  ],
  group: [
    { required: true, message: '请选择组别', trigger: 'change' }
  ],
  subGroup: [
    { required: true, message: '请选择小组', trigger: 'change' }
  ]
}

// 监听组别变化，动态加载对应小组
watch(() => registerForm.group, (newGroup) => {
  if (newGroup) {
    // 根据所选组别生成对应的小组选项
    subGroups.value = []
    for (let i = 1; i <= 5; i++) {
      subGroups.value.push(`${newGroup}${i}组`)
    }
    // 重置小组选择
    registerForm.subGroup = ''
  } else {
    subGroups.value = []
    registerForm.subGroup = ''
  }
})

const handleRegister = () => {
  registerFormRef.value.validate((valid) => {
    if (valid) {
      // 模拟注册逻辑
      const newUser = {
        id: Date.now(),
        username: registerForm.username,
        role: 'user', // 新注册用户默认角色为普通用户
        group: registerForm.group,
        subGroup: registerForm.subGroup
      }
      
      // 保存用户数据到本地存储
      const existingUsers = JSON.parse(localStorage.getItem('users') || '[]')
      existingUsers.push(newUser)
      localStorage.setItem('users', JSON.stringify(existingUsers))
      
      ElMessage.success('注册成功！请登录')
      router.push('/login')
    }
  })
}

const goToLogin = () => {
  router.push('/login')
}
</script>

<style scoped>
.register-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: var(--background-color);
  padding: 20px;
  position: relative;
  overflow: hidden;
}

/* 背景装饰元素 */
.register-container::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(0, 255, 234, 0.1) 0%, transparent 70%);
  animation: pulse 8s ease-in-out infinite;
  z-index: 0;
}

.register-form {
  width: 100%;
  max-width: 480px;
  padding: 48px;
  background-color: var(--surface-color);
  border-radius: 16px;
  border: 1px solid var(--border-color);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(15px);
  position: relative;
  z-index: 1;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.register-form::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-color-secondary));
  animation: gradient-shift 3s ease-in-out infinite;
  background-size: 200% 200%;
}

.register-form:hover {
  box-shadow: 0 12px 48px rgba(0, 255, 234, 0.2);
  transform: translateY(-8px) scale(1.02);
}

.form-header {
  text-align: center;
  margin-bottom: 8px;
}

.form-header h2 {
  margin: 0 0 12px 0;
  color: var(--primary-color);
  font-size: 24px;
  font-weight: 700;
  position: relative;
  text-shadow: 0 0 10px rgba(0, 255, 234, 0.5);
}

.form-header h2::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-color-secondary));
  border-radius: 1px;
}

.form-subtitle {
  margin: 0;
  color: var(--secondary-color);
  font-size: 14px;
  line-height: 1.4;
}

.register-form-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-item {
  margin-bottom: 0 !important;
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.el-form-item__label {
  font-weight: 600;
  color: var(--secondary-color);
  font-size: 14px;
  transition: var(--transition);
  padding: 0 !important;
  line-height: 1.4;
}

.el-form-item:focus-within .el-form-item__label {
  color: var(--accent-color);
  text-shadow: 0 0 5px rgba(0, 255, 234, 0.5);
}

.input-wrapper {
  position: relative;
  width: 100%;
}

.register-input,
.register-select {
  width: 100%;
  font-size: 14px;
}

.el-input__wrapper,
.el-select .el-input__wrapper {
  box-shadow: none !important;
  background-color: var(--surface-color) !important;
  backdrop-filter: blur(10px) !important;
  border: 1px solid var(--border-color) !important;
  border-radius: 10px !important;
  transition: var(--transition) !important;
  height: 52px !important;
  padding: 0 16px !important;
}

.el-input__wrapper:hover,
.el-select .el-input__wrapper:hover {
  border-color: var(--accent-color) !important;
  box-shadow: 0 0 12px rgba(0, 255, 234, 0.2) !important;
}

.el-input__wrapper.is-focus,
.el-select .el-input__wrapper.is-focus {
  border-color: var(--accent-color) !important;
  box-shadow: 0 0 16px rgba(0, 255, 234, 0.4) !important;
  transform: scale(1.02) !important;
}

.el-input__inner {
  color: var(--primary-color) !important;
  font-size: 14px !important;
  height: 20px !important;
  line-height: 20px !important;
  padding: 0 !important;
}

.input-icon {
  color: var(--secondary-color);
  font-size: 16px;
  margin-right: 12px;
  transition: var(--transition);
}

.el-input__wrapper.is-focus .input-icon {
  color: var(--accent-color);
}

.submit-item {
  margin-top: 8px !important;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.register-btn,
.login-btn {
  width: 100%;
  height: 52px;
  font-size: 16px;
  font-weight: 600;
  position: relative;
  overflow: hidden;
  transition: var(--transition);
  border-radius: 10px !important;
}

.register-btn {
  background-color: var(--accent-color) !important;
  border-color: var(--accent-color) !important;
  color: var(--background-color) !important;
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.3);
}

.register-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 255, 234, 0.4);
  background-color: var(--accent-color-secondary) !important;
  border-color: var(--accent-color-secondary) !important;
}

.login-btn {
  background-color: transparent !important;
  border-color: var(--border-color) !important;
  color: var(--primary-color) !important;
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.2);
  border-color: var(--accent-color) !important;
  color: var(--accent-color) !important;
}

.register-btn:active,
.login-btn:active {
  transform: translateY(0);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.3);
}

/* 错误提示样式 */
.el-form-item__error {
  color: var(--danger-color) !important;
  font-size: 12px !important;
  margin-top: 4px !important;
  text-shadow: 0 0 5px rgba(255, 0, 234, 0.3) !important;
  position: absolute;
  bottom: -20px;
  left: 0;
}

.form-footer {
  text-align: center;
  margin-top: 8px;
}

.copyright {
  margin: 0;
  color: var(--secondary-color);
  font-size: 12px;
  line-height: 1.4;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .register-form {
    padding: 40px;
    gap: 28px;
  }
  
  .form-header h2 {
    font-size: 22px;
  }
  
  .form-header h2::after {
    bottom: -6px;
  }
  
  .register-form-content {
    gap: 18px;
  }
  
  .el-input__wrapper,
  .el-select .el-input__wrapper {
    height: 48px !important;
  }
  
  .register-btn,
  .login-btn {
    height: 48px;
    font-size: 15px;
  }
}

@media (max-width: 480px) {
  .register-form {
    padding: 32px 24px;
    gap: 24px;
  }
  
  .form-header h2 {
    font-size: 20px;
  }
  
  .form-subtitle {
    font-size: 13px;
  }
  
  .register-form-content {
    gap: 16px;
  }
  
  .el-form-item__label {
    font-size: 13px;
  }
  
  .el-input__wrapper,
  .el-select .el-input__wrapper {
    height: 44px !important;
    padding: 0 14px !important;
  }
  
  .register-btn,
  .login-btn {
    height: 44px;
    font-size: 14px;
  }
  
  .copyright {
    font-size: 11px;
  }
}

/* 动画效果 */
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

@keyframes pulse {
  0% {
    transform: scale(1);
    opacity: 0.3;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.5;
  }
  100% {
    transform: scale(1);
    opacity: 0.3;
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
</style>