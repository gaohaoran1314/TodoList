<script setup>
import { ref, computed, nextTick, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Search, Delete, EditPen, Plus, Sort } from '@element-plus/icons-vue'

// ---------------- 常量 ----------------
const STORAGE_KEY = 'todolist_tasks_v1'

// 优先级映射：标签颜色与排序权重
const PRIORITY_MAP = {
  high: { label: '高', tag: 'danger', weight: 3 },
  medium: { label: '中', tag: 'warning', weight: 2 },
  low: { label: '低', tag: 'info', weight: 1 }
}

// ---------------- 响应式状态 ----------------
const tasks = ref([])            // 全部任务
const newContent = ref('')       // 录入框内容
const newPriority = ref('medium')// 录入框优先级
const inputRef = ref(null)       // 录入框实例，用于聚焦

const activeFilter = ref('all')  // 状态筛选：all / active / done
const searchKeyword = ref('')    // 关键字搜索
const sortBy = ref('default')    // 排序方式：default / priority / date
const sortOrder = ref('desc')    // 排序方向：asc / desc

// 编辑弹窗
const editDialogVisible = ref(false)
const editForm = ref({ id: '', content: '', priority: 'medium' })
const editInputRef = ref(null)

// ---------------- 本地持久化 ----------------
function loadTasks() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    tasks.value = raw ? JSON.parse(raw) : []
    if (!Array.isArray(tasks.value)) tasks.value = []
  } catch (e) {
    tasks.value = []
  }
}

function saveTasks() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks.value))
}

// ---------------- 统计 ----------------
const totalCount = computed(() => tasks.value.length)
const doneCount = computed(() => tasks.value.filter(t => t.done).length)
const activeCount = computed(() => totalCount.value - doneCount.value)
const completionRate = computed(() =>
  totalCount.value === 0 ? 0 : Math.round((doneCount.value / totalCount.value) * 100)
)

// ---------------- 筛选 + 搜索 + 排序 ----------------
const visibleTasks = computed(() => {
  let list = tasks.value.slice()

  // 状态筛选
  if (activeFilter.value === 'active') list = list.filter(t => !t.done)
  else if (activeFilter.value === 'done') list = list.filter(t => t.done)

  // 关键字搜索（与状态筛选叠加）
  const kw = searchKeyword.value.trim().toLowerCase()
  if (kw) list = list.filter(t => t.content.toLowerCase().includes(kw))

  // 排序
  if (sortBy.value === 'priority') {
    const factor = sortOrder.value === 'asc' ? 1 : -1
    list.sort((a, b) => factor * (PRIORITY_MAP[a.priority].weight - PRIORITY_MAP[b.priority].weight))
  } else if (sortBy.value === 'date') {
    const factor = sortOrder.value === 'asc' ? 1 : -1
    list.sort((a, b) => factor * (new Date(a.createdAt) - new Date(b.createdAt)))
  }

  return list
})

// ---------------- 新增 ----------------
function addTask() {
  const content = newContent.value.trim()
  if (!content) {
    ElMessage.error('任务内容不能为空')
    nextTick(() => inputRef.value?.focus())
    return
  }
  tasks.value.unshift({
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
    content,
    priority: newPriority.value,
    done: false,
    createdAt: formatTime(new Date())
  })
  saveTasks()
  newContent.value = ''
  ElMessage.success('任务添加成功')
  nextTick(() => inputRef.value?.focus())
}

// ---------------- 编辑 ----------------
function openEdit(task) {
  editForm.value = { id: task.id, content: task.content, priority: task.priority }
  editDialogVisible.value = true
  nextTick(() => editInputRef.value?.focus())
}

function saveEdit() {
  const content = editForm.value.content.trim()
  if (!content) {
    ElMessage.error('任务内容不能为空')
    return
  }
  const task = tasks.value.find(t => t.id === editForm.value.id)
  if (task) {
    task.content = content
    task.priority = editForm.value.priority
    saveTasks()
    ElMessage.success('修改成功')
    editDialogVisible.value = false
  }
}

// 弹窗关闭后重置表单，避免残留
function resetEditForm() {
  editForm.value = { id: '', content: '', priority: 'medium' }
}

// ---------------- 删除 ----------------
function deleteTask(task) {
  ElMessageBox.confirm(
    `确定要删除任务「${task.content}」吗？此操作不可恢复。`,
    '删除确认',
    { confirmButtonText: '确认删除', cancelButtonText: '取消', type: 'warning' }
  ).then(() => {
    tasks.value = tasks.value.filter(t => t.id !== task.id)
    saveTasks()
    ElMessage.success('已删除')
  }).catch(() => {
    // 取消删除，不做处理
  })
}

// ---------------- 状态切换 ----------------
function toggleDone(task, checked) {
  // 用复选框传来的最新值显式赋值，避免与 v-model 重复翻转
  if (typeof checked === 'boolean') task.done = checked
  saveTasks()
}

// ---------------- 选做：清除已完成 ----------------
function clearCompleted() {
  if (doneCount.value === 0) {
    ElMessage.info('当前没有已完成的任务')
    return
  }
  ElMessageBox.confirm(
    `确定要清除全部 ${doneCount.value} 条已完成任务吗？此操作不可恢复。`,
    '清除确认',
    { confirmButtonText: '确认清除', cancelButtonText: '取消', type: 'warning' }
  ).then(() => {
    tasks.value = tasks.value.filter(t => !t.done)
    saveTasks()
    ElMessage.success('已清除已完成任务')
  }).catch(() => {})
}

// ---------------- 工具 ----------------
function formatTime(date) {
  const p = n => String(n).padStart(2, '0')
  return `${date.getFullYear()}-${p(date.getMonth() + 1)}-${p(date.getDate())} ${p(date.getHours())}:${p(date.getMinutes())}`
}

function priorityTag(prio) {
  return PRIORITY_MAP[prio]?.tag || 'info'
}
function priorityLabel(prio) {
  return PRIORITY_MAP[prio]?.label || prio
}

onMounted(() => {
  loadTasks()
})
</script>

<template>
  <div class="page">
    <el-card class="box-card" shadow="always">

      <!-- 顶部标题 -->
      <template #header>
        <div class="card-header">
          <span>个人任务管理系统（TodoList）增强版</span>
        </div>
      </template>

      <!-- 统计区 + 完成率提示（选做3） -->
      <div class="stats">
        <el-statistic title="全部任务" :value="totalCount" />
        <el-statistic title="已完成" :value="doneCount" />
        <el-statistic title="未完成" :value="activeCount" />
        <el-statistic title="完成率" :value="completionRate" suffix="%" />
      </div>
      <el-alert
        v-if="activeCount >= 5"
        class="reminder"
        type="warning"
        show-icon
        :closable="false"
        :title="`还有 ${activeCount} 项任务未完成，加油！`"
      />

      <!-- 录入区（要求2） -->
      <div class="section input-area">
        <el-input
          ref="inputRef"
          v-model="newContent"
          placeholder="请输入任务内容"
          clearable
          maxlength="100"
          show-word-limit
          @keyup.enter="addTask"
        />
        <el-select v-model="newPriority" placeholder="优先级" class="priority-select">
          <el-option label="高优先级" value="high" />
          <el-option label="中优先级" value="medium" />
          <el-option label="低优先级" value="low" />
        </el-select>
        <el-button type="primary" :icon="Plus" @click="addTask">新增任务</el-button>
      </div>

      <!-- 筛选区（要求5 + 选做2/4） -->
      <div class="section filter-area">
        <el-button-group>
          <el-button :type="activeFilter === 'all' ? 'primary' : ''" @click="activeFilter = 'all'">全部</el-button>
          <el-button :type="activeFilter === 'active' ? 'primary' : ''" @click="activeFilter = 'active'">未完成</el-button>
          <el-button :type="activeFilter === 'done' ? 'primary' : ''" @click="activeFilter = 'done'">已完成</el-button>
        </el-button-group>

        <el-input
          v-model="searchKeyword"
          class="search-input"
          placeholder="搜索任务关键字"
          clearable
          :prefix-icon="Search"
        />

        <div class="sort-controls">
          <el-select v-model="sortBy" placeholder="排序" class="sort-select">
            <el-option label="默认顺序" value="default" />
            <el-option label="按优先级" value="priority" />
            <el-option label="按创建时间" value="date" />
          </el-select>
          <el-button
            v-if="sortBy !== 'default'"
            :icon="Sort"
            @click="sortOrder = sortOrder === 'asc' ? 'desc' : 'asc'"
          >{{ sortOrder === 'asc' ? '升序' : '降序' }}</el-button>
          <el-button :icon="Delete" :disabled="doneCount === 0" @click="clearCompleted">清除已完成</el-button>
        </div>
      </div>

      <!-- 列表区（要求3/4/5） -->
      <el-table :data="visibleTasks" border stripe style="width: 100%" row-key="id">
        <el-table-column label="状态" width="80" align="center">
          <template #default="{ row }">
            <el-checkbox v-model="row.done" @change="toggleDone(row, $event)" />
          </template>
        </el-table-column>

        <el-table-column prop="content" label="任务内容" min-width="220">
          <template #default="{ row }">
            <span :class="{ 'done-text': row.done }">{{ row.content }}</span>
          </template>
        </el-table-column>

        <el-table-column label="优先级" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="priorityTag(row.priority)" effect="light" size="small">
              {{ priorityLabel(row.priority) }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column label="状态" width="90" align="center">
          <template #default="{ row }">
            <el-tag :type="row.done ? 'success' : 'info'" effect="plain" size="small">
              {{ row.done ? '已完成' : '未完成' }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column prop="createdAt" label="创建时间" width="170" align="center" />

        <el-table-column label="操作" width="160" align="center">
          <template #default="{ row }">
            <el-button type="primary" link :icon="EditPen" @click="openEdit(row)">编辑</el-button>
            <el-button type="danger" link :icon="Delete" @click="deleteTask(row)">删除</el-button>
          </template>
        </el-table-column>

        <template #empty>
          <el-empty description="暂无任务，快去添加吧" />
        </template>
      </el-table>
    </el-card>

    <!-- 编辑弹窗（要求4） -->
    <el-dialog v-model="editDialogVisible" title="编辑任务" width="480px" @closed="resetEditForm">
      <el-form label-width="70px">
        <el-form-item label="内容">
          <el-input
            ref="editInputRef"
            v-model="editForm.content"
            placeholder="请输入任务内容"
            maxlength="100"
            show-word-limit
            @keyup.enter="saveEdit"
          />
        </el-form-item>
        <el-form-item label="优先级">
          <el-select v-model="editForm.priority" class="priority-select">
            <el-option label="高优先级" value="high" />
            <el-option label="中优先级" value="medium" />
            <el-option label="低优先级" value="low" />
          </el-select>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="editDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="saveEdit">保存</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<style scoped>
.page {
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px 16px;
  box-sizing: border-box;
}
.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 18px;
  font-weight: 600;
}
.stats {
  display: flex;
  gap: 40px;
  padding: 8px 0 16px;
  flex-wrap: wrap;
}
.reminder {
  margin-bottom: 16px;
}
.section {
  margin-bottom: 16px;
}
.input-area {
  display: flex;
  gap: 12px;
}
.input-area .el-input {
  flex: 1;
}
.priority-select {
  width: 140px;
}
.filter-area {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.search-input {
  width: 240px;
}
.sort-controls {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-left: auto;
}
.sort-select {
  width: 140px;
}
.done-text {
  text-decoration: line-through;
  color: #a8abb2;
}
</style>
