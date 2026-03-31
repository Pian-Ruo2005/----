<template>
  <div class="group-management">
    <el-card>
      <template #header>
        <div class="card-header">
          <span>组别管理</span>
          <el-button type="primary" @click="handleAddGroup">添加大组</el-button>
        </div>
      </template>
      <div class="group-tree">
        <el-tree
          :data="groups"
          node-key="id"
          :props="defaultProps"
          default-expand-all
        >
          <template #default="{ node, data }">
            <span class="group-node">
              <span>{{ data.label }}</span>
              <span class="group-actions">
                <el-button v-if="!data.isSubGroup" type="primary" size="small" @click="handleAddSubGroup(data.id)">添加小组</el-button>
                <el-button type="warning" size="small" @click="handleEditGroup(data)">编辑</el-button>
                <el-button type="danger" size="small" @click="handleDeleteGroup(data.id)">删除</el-button>
              </span>
            </span>
          </template>
        </el-tree>
      </div>
    </el-card>

    <!-- 添加/编辑组别对话框 -->
    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="400px"
    >
      <el-form :model="form" :rules="rules" ref="formRef">
        <el-form-item label="组别名称" prop="label">
          <el-input v-model="form.label"></el-input>
        </el-form-item>
        <el-form-item v-if="!form.isSubGroup" label="组别类型" prop="type">
          <el-select v-model="form.type" placeholder="请选择组别类型">
            <el-option label="建模组" value="建模组"></el-option>
            <el-option label="游戏组" value="游戏组"></el-option>
            <el-option label="动画组" value="动画组"></el-option>
            <el-option label="前后端组" value="前后端组"></el-option>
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
import { ref, reactive } from 'vue'
import { ElMessage } from 'element-plus'

const groups = ref([
  {
    id: 1,
    label: '建模组',
    type: '建模组',
    children: [
      { id: 11, label: '建模1组', isSubGroup: true },
      { id: 12, label: '建模2组', isSubGroup: true },
      { id: 13, label: '建模3组', isSubGroup: true },
      { id: 14, label: '建模4组', isSubGroup: true },
      { id: 15, label: '建模5组', isSubGroup: true }
    ]
  },
  {
    id: 2,
    label: '游戏组',
    type: '游戏组',
    children: [
      { id: 21, label: '游戏1组', isSubGroup: true },
      { id: 22, label: '游戏2组', isSubGroup: true },
      { id: 23, label: '游戏3组', isSubGroup: true },
      { id: 24, label: '游戏4组', isSubGroup: true },
      { id: 25, label: '游戏5组', isSubGroup: true }
    ]
  },
  {
    id: 3,
    label: '动画组',
    type: '动画组',
    children: [
      { id: 31, label: '动画1组', isSubGroup: true },
      { id: 32, label: '动画2组', isSubGroup: true },
      { id: 33, label: '动画3组', isSubGroup: true },
      { id: 34, label: '动画4组', isSubGroup: true },
      { id: 35, label: '动画5组', isSubGroup: true }
    ]
  },
  {
    id: 4,
    label: '前后端组',
    type: '前后端组',
    children: [
      { id: 41, label: '前后端1组', isSubGroup: true },
      { id: 42, label: '前后端2组', isSubGroup: true },
      { id: 43, label: '前后端3组', isSubGroup: true },
      { id: 44, label: '前后端4组', isSubGroup: true },
      { id: 45, label: '前后端5组', isSubGroup: true }
    ]
  }
])

const defaultProps = {
  children: 'children',
  label: 'label'
}

const dialogVisible = ref(false)
const dialogTitle = ref('添加大组')
const formRef = ref(null)

const form = reactive({
  id: '',
  label: '',
  type: '',
  isSubGroup: false,
  parentId: ''
})

const rules = {
  label: [{ required: true, message: '请输入组别名称', trigger: 'blur' }],
  type: [{ required: true, message: '请选择组别类型', trigger: 'change' }]
}

const handleAddGroup = () => {
  dialogTitle.value = '添加大组'
  form.id = ''
  form.label = ''
  form.type = ''
  form.isSubGroup = false
  form.parentId = ''
  dialogVisible.value = true
}

const handleAddSubGroup = (parentId) => {
  dialogTitle.value = '添加小组'
  form.id = ''
  form.label = ''
  form.isSubGroup = true
  form.parentId = parentId
  dialogVisible.value = true
}

const handleEditGroup = (data) => {
  dialogTitle.value = data.isSubGroup ? '编辑小组' : '编辑大组'
  form.id = data.id
  form.label = data.label
  form.type = data.type
  form.isSubGroup = data.isSubGroup
  form.parentId = data.parentId
  dialogVisible.value = true
}

const handleDeleteGroup = (id) => {
  ElMessage.confirm('确定要删除该组别吗？', '删除确认', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    // 递归删除组别
    const deleteNode = (nodes) => {
      for (let i = 0; i < nodes.length; i++) {
        if (nodes[i].id === id) {
          nodes.splice(i, 1)
          return true
        }
        if (nodes[i].children && nodes[i].children.length > 0) {
          if (deleteNode(nodes[i].children)) {
            return true
          }
        }
      }
      return false
    }
    if (deleteNode(groups.value)) {
      ElMessage.success('删除成功')
    }
  })
}

const handleSubmit = () => {
  formRef.value.validate((valid) => {
    if (valid) {
      if (form.id) {
        // 编辑组别
        const updateNode = (nodes) => {
          for (let i = 0; i < nodes.length; i++) {
            if (nodes[i].id === form.id) {
              nodes[i].label = form.label
              if (!form.isSubGroup) {
                nodes[i].type = form.type
              }
              return true
            }
            if (nodes[i].children && nodes[i].children.length > 0) {
              if (updateNode(nodes[i].children)) {
                return true
              }
            }
          }
          return false
        }
        if (updateNode(groups.value)) {
          ElMessage.success('编辑成功')
        }
      } else {
        // 添加组别
        if (form.isSubGroup) {
          // 添加小组
          const addSubGroup = (nodes) => {
            for (let i = 0; i < nodes.length; i++) {
              if (nodes[i].id === form.parentId) {
                const newSubGroup = {
                  id: Date.now(),
                  label: form.label,
                  isSubGroup: true
                }
                nodes[i].children.push(newSubGroup)
                return true
              }
              if (nodes[i].children && nodes[i].children.length > 0) {
                if (addSubGroup(nodes[i].children)) {
                  return true
                }
              }
            }
            return false
          }
          if (addSubGroup(groups.value)) {
            ElMessage.success('添加小组成功')
          }
        } else {
          // 添加大组
          const newGroup = {
            id: Date.now(),
            label: form.label,
            type: form.type,
            children: []
          }
          groups.value.push(newGroup)
          ElMessage.success('添加大组成功')
        }
      }
      dialogVisible.value = false
    }
  })
}
</script>

<style scoped>
.group-management {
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

.group-tree {
  margin-top: 20px;
  position: relative;
}

.group-tree::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: var(--grid-pattern);
  background-size: var(--grid-size) var(--grid-size);
  opacity: 0.3;
  pointer-events: none;
  z-index: 0;
}

.group-node {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  padding: 12px 0;
  position: relative;
  z-index: 1;
}

.group-actions {
  display: flex;
  gap: 10px;
  opacity: 0;
  transition: var(--transition);
  position: relative;
  z-index: 1;
}

.group-node:hover .group-actions {
  opacity: 1;
}

.dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 16px;
}

/* 树形组件样式 */
.el-tree {
  background-color: transparent !important;
  position: relative;
  z-index: 1;
}

.el-tree-node {
  padding: 8px 0;
  position: relative;
  z-index: 1;
}

.el-tree-node__content {
  height: 44px;
  align-items: center;
  border-radius: var(--border-radius);
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.el-tree-node__content::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 234, 0.1), transparent);
  transition: var(--transition);
}

.el-tree-node__content:hover::before {
  left: 100%;
}

.el-tree-node__content:hover {
  background-color: rgba(0, 255, 234, 0.05) !important;
  transform: translateX(5px);
  box-shadow: 0 2px 10px rgba(0, 255, 234, 0.1);
}

/* 按钮样式 */
.el-button {
  font-size: 12px;
  padding: 6px 12px;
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
  .group-management {
    gap: 24px;
  }
  
  .card-header {
    padding: 16px 20px;
  }
  
  .card-header span {
    font-size: 14px;
  }
  
  .group-tree {
    margin-top: 16px;
  }
  
  .group-actions {
    opacity: 1;
  }
  
  .el-button {
    font-size: 11px;
    padding: 4px 8px;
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
  
  .group-node {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
    padding: 16px 0;
    border-bottom: 1px solid var(--border-color);
  }
  
  .group-actions {
    width: 100%;
    justify-content: flex-start;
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