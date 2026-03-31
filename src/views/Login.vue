<template>
  <div class="login-container">
    <div class="login-form">
      <div class="form-header">
        <h2>实验室打卡管理系统</h2>
        <p class="form-subtitle">请输入您的账号和密码</p>
      </div>
      <el-form :model="loginForm" :rules="rules" ref="loginFormRef" class="login-form-content">
        <el-form-item label="用户名" prop="username" class="form-item">
          <div class="input-wrapper">
            <el-input v-model="loginForm.username" placeholder="请输入用户名" class="login-input">
              <template #prefix>
                <el-icon class="input-icon"><User /></el-icon>
              </template>
            </el-input>
          </div>
        </el-form-item>
        <el-form-item label="密码" prop="password" class="form-item">
          <div class="input-wrapper">
            <el-input v-model="loginForm.password" type="password" placeholder="请输入密码" class="login-input">
              <template #prefix>
                <el-icon class="input-icon"><Lock /></el-icon>
              </template>
            </el-input>
          </div>
        </el-form-item>
        <el-form-item class="form-item submit-item">
          <el-button type="primary" @click="handleLogin" class="login-btn">登录</el-button>
          <el-button @click="goToRegister" class="register-btn">新用户？去注册</el-button>
        </el-form-item>
      </el-form>
      <div class="form-footer">
        <p class="copyright">© 2026 实验室打卡管理系统</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { User, Lock } from '@element-plus/icons-vue'

const router = useRouter()
const loginFormRef = ref(null)

const loginForm = reactive({
  username: '',
  password: ''
})

const rules = {
  username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
  password: [{ required: true, message: '请输入密码', trigger: 'blur' }]
}

const handleLogin = () => {
  loginFormRef.value.validate((valid) => {
    if (valid) {
      // 从本地存储获取用户数据
      let storedUsers = JSON.parse(localStorage.getItem('users') || '[]')
      
      // 确保管理员账号存在
      const adminExists = storedUsers.some(user => user.username === 'admin' && user.role === 'admin')
      if (!adminExists) {
        storedUsers.unshift({ id: 1, username: 'admin', role: 'admin', group: '建模组', subGroup: '建模1组' })
        localStorage.setItem('users', JSON.stringify(storedUsers))
      }
      
      // 查找用户
      const user = storedUsers.find(u => u.username === loginForm.username)
      
      if (user) {
        // 简单验证：如果是管理员，密码固定为admin；如果是普通用户，密码固定为user
        // 实际项目中应该使用加密密码
        if ((user.role === 'admin' && loginForm.password === 'admin') || (user.role === 'user' && loginForm.password === 'user')) {
          // 登录成功，保存用户信息
          localStorage.setItem('userRole', user.role)
          localStorage.setItem('username', user.username)
          localStorage.setItem('userId', user.id.toString())
          localStorage.setItem('group', user.group)
          localStorage.setItem('subGroup', user.subGroup)
          
          // 根据角色跳转到对应页面
          if (user.role === 'admin') {
            router.push('/admin/dashboard')
          } else {
            router.push('/user/dashboard')
          }
        } else {
          ElMessage.error('密码错误')
        }
      } else {
        ElMessage.error('用户名不存在')
      }
    }
  })
}

const goToRegister = () => {
  router.push('/register')
}
</script>

<style scoped>
.login-container {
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
.login-container::before {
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

.login-form {
  width: 100%;
  max-width: 420px;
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

.login-form::before {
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

.login-form:hover {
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

.login-form-content {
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

.login-input {
  width: 100%;
  font-size: 14px;
}

.el-input__wrapper {
  box-shadow: none !important;
  background-color: var(--surface-color) !important;
  backdrop-filter: blur(10px) !important;
  border: 1px solid var(--border-color) !important;
  border-radius: 10px !important;
  transition: var(--transition) !important;
  height: 52px !important;
  padding: 0 16px !important;
}

.el-input__wrapper:hover {
  border-color: var(--accent-color) !important;
  box-shadow: 0 0 12px rgba(0, 255, 234, 0.2) !important;
}

.el-input__wrapper.is-focus {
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

.login-btn,
.register-btn {
  width: 100%;
  height: 52px;
  font-size: 16px;
  font-weight: 600;
  position: relative;
  overflow: hidden;
  transition: var(--transition);
  border-radius: 10px !important;
}

.login-btn {
  background-color: var(--accent-color) !important;
  border-color: var(--accent-color) !important;
  color: var(--background-color) !important;
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.3);
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 255, 234, 0.4);
  background-color: var(--accent-color-secondary) !important;
  border-color: var(--accent-color-secondary) !important;
}

.register-btn {
  background-color: transparent !important;
  border-color: var(--border-color) !important;
  color: var(--primary-color) !important;
}

.register-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 255, 234, 0.2);
  border-color: var(--accent-color) !important;
  color: var(--accent-color) !important;
}

.login-btn:active,
.register-btn:active {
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
  .login-form {
    padding: 40px;
    gap: 28px;
  }
  
  .form-header h2 {
    font-size: 22px;
  }
  
  .form-header h2::after {
    bottom: -6px;
  }
  
  .login-form-content {
    gap: 18px;
  }
  
  .el-input__wrapper {
    height: 48px !important;
  }
  
  .login-btn {
    height: 48px;
    font-size: 15px;
  }
}

@media (max-width: 480px) {
  .login-form {
    padding: 32px 24px;
    gap: 24px;
  }
  
  .form-header h2 {
    font-size: 20px;
  }
  
  .form-subtitle {
    font-size: 13px;
  }
  
  .login-form-content {
    gap: 16px;
  }
  
  .el-form-item__label {
    font-size: 13px;
  }
  
  .el-input__wrapper {
    height: 44px !important;
    padding: 0 14px !important;
  }
  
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