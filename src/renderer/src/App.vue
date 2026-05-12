<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { defineStore } from 'pinia'
import dayjs from 'dayjs'
import isBetween from 'dayjs/plugin/isBetween'
dayjs.extend(isBetween)

const useStore = defineStore('main', {
  state: () => ({ 
    todos: [], 
    selectedDate: dayjs().format('YYYY-MM-DD'),
    viewMode: 'daily',
    selectedForDelete: [] 
  }),
  persist: true
})
const store = useStore()

const taskTitle = ref('')
const endDate = ref(dayjs().format('YYYY-MM-DD'))
const currentTime = ref(dayjs().format('YYYY-MM-DD HH:mm:ss'))

let timer
onMounted(() => {
  timer = setInterval(() => {
    currentTime.value = dayjs().format('YYYY-MM-DD HH:mm:ss')
  }, 1000)
})
onUnmounted(() => clearInterval(timer))

const currentTasks = computed(() => {
  return store.todos.filter(t => 
    dayjs(store.selectedDate).isBetween(t.start, t.end, 'day', '[]')
  )
})

const addTask = () => {
  if (!taskTitle.value.trim()) return
  store.todos.push({
    id: Date.now(),
    text: taskTitle.value,
    start: store.selectedDate,
    end: endDate.value,
    done: false
  })
  taskTitle.value = ''
}

const deleteSelected = () => {
  if (confirm(`确定删除选中的 ${store.selectedForDelete.length} 项吗？`)) {
    store.todos = store.todos.filter(t => !store.selectedForDelete.includes(t.id))
    store.selectedForDelete = [] 
  }
}
</script>

<template>
  <div class="obs-container">
    <aside class="obs-sidebar">
      <div class="obs-nav">
        <div class="nav-group">
          <div class="nav-item" :class="{active: store.viewMode === 'daily'}" @click="store.viewMode = 'daily'">
            <span class="nav-icon">📅</span> 今日计划
          </div>
          <div class="nav-item" :class="{active: store.viewMode === 'all'}" @click="store.viewMode = 'all'">
            <span class="nav-icon">📊</span> 任务全集
          </div>
        </div>
      </div>
      <div class="obs-status">{{ currentTime }}</div>
    </aside>

    <main class="obs-main">
      <div v-if="store.viewMode === 'daily'" class="obs-split">
        <div class="obs-panel calendar-panel">
          <div class="panel-header">日历视图</div>
          <VDatePicker 
            expanded borderless transparent
            v-model="store.selectedDate" 
            mode="date"
            @dayclick="d => store.selectedDate = d.id" 
            class="obs-calendar-ui"
          />
        </div>

        <div class="obs-panel task-panel">
          <div class="panel-header">
            <span class="date-title">{{ dayjs(store.selectedDate).format('YYYY-MM-DD') }}</span>
          </div>

          <div class="obs-editor">
            <input 
              v-model="taskTitle" 
              @keyup.enter="addTask" 
              placeholder="在此开始记录你的任务..." 
              class="obs-input-title"
            >
            <div class="obs-input-meta">
              <span>预计结束于:</span>
              <input type="date" v-model="endDate" class="obs-input-date">
              <button @click="addTask" class="obs-btn-primary">保存任务</button>
            </div>
          </div>

          <div class="obs-list">
            <div v-for="t in currentTasks" :key="t.id" class="obs-item">
              <label class="obs-checkbox-wrapper">
                <input type="checkbox" v-model="t.done">
                <span class="obs-checkbox"></span>
              </label>
              <span class="obs-text" :class="{is_done: t.done}">{{ t.text }}</span>
            </div>
          </div>
        </div>
      </div>

      <div v-else class="obs-full-view">
        <div class="obs-panel">
          <div class="panel-header between">
            <span>所有存档任务</span>
            <button class="obs-btn-danger" :disabled="!store.selectedForDelete.length" @click="deleteSelected">
              批量删除 ({{ store.selectedForDelete.length }})
            </button>
          </div>
          
          <div class="table-scroll">
            <table class="obs-table">
              <thead>
                <tr>
                  <th width="80">选中</th>
                  <th width="80">状态</th>
                  <th>任务详情</th>
                  <th>时间跨度</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="t in store.todos" :key="t.id">
                  <td>
                    <label class="obs-checkbox-wrapper small">
                      <input type="checkbox" :value="t.id" v-model="store.selectedForDelete">
                      <span class="obs-checkbox"></span>
                    </label>
                  </td>
                  <td>
                    <label class="obs-checkbox-wrapper small">
                      <input type="checkbox" v-model="t.done">
                      <span class="obs-checkbox"></span>
                    </label>
                  </td>
                  <td :class="{is_done: t.done}" class="obs-table-text">{{ t.text }}</td>
                  <td class="obs-table-date">{{ t.start }} - {{ t.end }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style>
/* --- Obsidian 核心变量 --- */
:root {
  --nav-width: 240px;
  --bg-sidebar: #f2f3f5;
  --bg-main: #ffffff;
  --text-title: #2e3338;
  --text-body: #4c5157;
  --text-muted: #8e969f;
  --accent: #757575; /* Obsidian 经典的暗灰装饰色 */
  --border-ui: rgba(0,0,0,0.06);
  --hover-ui: rgba(0,0,0,0.04);
}

* { box-sizing: border-box; margin: 0; padding: 0; }
body { 
  font-family: -apple-system, "Segoe UI", "Source Han Sans CN", sans-serif; 
  background-color: var(--bg-main);
  color: var(--text-title);
  overflow: hidden;
}

/* --- 顶级布局 --- */
.obs-container { display: flex; width: 100vw; height: 100vh; }

.obs-sidebar {
  width: var(--nav-width);
  background: var(--bg-sidebar);
  border-right: 1px solid var(--border-ui);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
}

.obs-main { flex: 1; min-width: 0; overflow: hidden; }

/* --- 侧边栏样式 --- */
.nav-header { padding: 32px 24px; font-size: 12px; font-weight: 700; color: var(--text-muted); letter-spacing: 1.5px; }
.nav-group { flex: 1; padding: 0 8px; }
.nav-item {
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 15px;
  display: flex; align-items: center; gap: 12px;
  color: var(--text-body);
  transition: 0.1s;
}
.nav-item:hover { background: var(--hover-ui); }
.nav-item.active { background: var(--hover-ui); font-weight: 600; color: #000; }
.obs-status { padding: 16px; font-size: 26px; font-family: monospace; color: var(--text-muted); border-top: 1px solid var(--border-ui); }

/* --- 主界面分割布局 --- */
.obs-split { display: flex; height: 100%; }
.obs-panel { display: flex; flex-direction: column; padding: 40px; }
.calendar-panel { flex: 0 0 420px; border-right: 1px solid var(--border-ui); background: #fafafa; }
.task-panel { flex: 1; min-width: 400px; overflow: hidden; }

.panel-header { margin-bottom: 32px; font-size: 14px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; }
.panel-header.between { display: flex; justify-content: space-between; align-items: center; }

/* --- 字体大小关系的重点把控 --- */
.date-title { font-size: 36px; font-weight: 700; color: var(--text-title); display: block; }

/* 输入区打磨 */
.obs-editor { margin-bottom: 40px; }
.obs-input-title {
  width: 100%; border: none; outline: none;
  font-size: 28px; font-weight: 600;
  margin-bottom: 20px; color: var(--text-title);
}
.obs-input-title::placeholder { color: #ccc; }
.obs-input-meta { display: flex; align-items: center; gap: 12px; color: var(--text-muted); font-size: 15px; }
.obs-input-date { border: 1px solid var(--border-ui); border-radius: 4px; padding: 4px 8px; font-family: inherit; }

/* 任务项打磨 */
.obs-list { overflow-y: auto; flex: 1; }
.obs-item { display: flex; align-items: flex-start; gap: 16px; padding: 14px 0; border-bottom: 1px solid #f9f9f9; }
.obs-text { font-size: 20px; line-height: 1.4; color: var(--text-body); }
.is_done { text-decoration: line-through; color: var(--text-muted); }

/* --- 复选框大号适配 --- */
.obs-checkbox-wrapper { display: inline-block; position: relative; width: 30px; height: 30px; flex-shrink: 0; cursor: pointer; }
.obs-checkbox-wrapper input { opacity: 0; width: 0; height: 0; position: absolute; }
.obs-checkbox {
  position: absolute; top: 0; left: 0; height: 30px; width: 30px;
  background: #fff; border: 2px solid #ddd; border-radius: 6px;
}
.obs-checkbox-wrapper:hover .obs-checkbox { border-color: var(--accent); }
.obs-checkbox-wrapper input:checked ~ .obs-checkbox { background: var(--accent); border-color: var(--accent); }
.obs-checkbox:after {
  content: ""; position: absolute; display: none;
  left: 9px; top: 3px; width: 8px; height: 16px;
  border: solid white; border-width: 0 4px 4px 0; transform: rotate(45deg);
}
.obs-checkbox-wrapper input:checked ~ .obs-checkbox:after { display: block; }

/* 复选框表格缩放版 */
.obs-checkbox-wrapper.small { width: 24px; height: 24px; }
.obs-checkbox-wrapper.small .obs-checkbox { width: 24px; height: 24px; }
.obs-checkbox-wrapper.small .obs-checkbox:after { left: 7px; top: 2px; width: 6px; height: 12px; }

/* --- 全部任务表格版打磨 --- */
.obs-full-view { padding: 40px; height: 100%; }
.table-scroll { flex: 1; overflow-y: auto; background: #fff; border-radius: 8px; border: 1px solid var(--border-ui); }
.obs-table { width: 100%; border-collapse: collapse; min-width: 800px; }
.obs-table th { padding: 16px; text-align: left; font-size: 14px; color: var(--text-muted); background: #fafafa; border-bottom: 1px solid var(--border-ui); position: sticky; top: 0; }
.obs-table td { padding: 20px 16px; border-bottom: 1px solid #f2f3f5; font-size: 18px; }
.obs-table-date { font-family: monospace; font-size: 15px; color: var(--text-muted); }

/* 按钮 */
.obs-btn-primary { background: var(--accent); color: white; border: none; padding: 8px 16px; border-radius: 4px; cursor: pointer; font-weight: 600; }
.obs-btn-danger { background: #fff1f1; color: #d32f2f; border: 1px solid #ffcfcf; padding: 8px 16px; border-radius: 4px; cursor: pointer; }
.obs-btn-danger:disabled { opacity: 0.3; }

/* --- 适配与调大日历 --- */
.obs-calendar-ui { transform: scale(1.1); transform-origin: top left; width: 100% !important; }
.vc-container { font-family: inherit !important; border: none !important; }

/* 窗口极小时的宽容度 */
@media (max-width: 1000px) {
  .obs-split { flex-direction: column; overflow-y: auto; }
  .calendar-panel { flex: none; border-right: none; border-bottom: 1px solid var(--border-ui); }
  .obs-sidebar { width: 60px; }
  .nav-header, .nav-item span:not(.nav-icon) { display: none; }
}
</style>