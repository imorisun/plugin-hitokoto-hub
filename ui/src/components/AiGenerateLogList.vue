<template>
  <VCard flush>
    <template #header>
      <div class="sentence-card-header">
        <div class="min-w-0">
          <div class="text-base font-semibold text-foreground">AI 生成日志</div>
          <div class="mt-0.5 text-xs text-foreground-muted">
            共 {{ total }} 条记录
          </div>
        </div>
        <div class="flex shrink-0 items-center gap-2">
          <VButton
                  size="sm"
                  color="primary"
                  :loading="triggering"
                  @click="handleTriggerGenerate"
          >
            <template #icon>
              <IconMagic/>
            </template>
            立即生成
          </VButton>
          <VFilterDropdown
                  v-model="statusFilter"
                  label="状态"
                  show-clear-option
                  clear-label="全部"
                  :options="statusFilterOptions"
                  @select="handleStatusChange"
          />
          <VButton label="刷新" variant="ghost" shape="circle" size="sm" @click="fetchLogs">
            <template #icon>
              <IconRefreshLine/>
            </template>
          </VButton>
        </div>
      </div>
    </template>

    <div>
      <VTable
              :columns="logColumns"
              :data="logs"
              :row-key="getRowKey"
              :loading="loading"
              empty-text="暂无日志，AI 生成句子后会在此显示记录"
              :ui="{ root: 'max-h-[600px] overflow-y-auto' }"
              sticky
      >
          <template #cell-createdAt="{ row }">
            <span class="text-sm text-foreground-secondary">
              {{ formatTime(row.original.metadata.creationTimestamp) }}
            </span>
          </template>
          <template #cell-topic="{ row }">
            <span
                    v-tooltip="{ content: row.original.spec.topic || '', disabled: !row.original.spec.topic }"
                    class="log-cell-ellipsis text-sm font-medium text-foreground"
            >
              {{ row.original.spec.topic || '-' }}
            </span>
          </template>
          <template #cell-modelName="{ row }">
            <span
                    v-tooltip="{ content: row.original.spec.modelName || '', disabled: !row.original.spec.modelName }"
                    class="log-cell-ellipsis text-sm text-foreground-secondary"
            >
              {{ row.original.spec.modelName || '-' }}
            </span>
          </template>
          <template #cell-category="{ row }">
            <span
                    v-tooltip="{ content: getCategoryName(row.original.spec.categoryName), disabled: !row.original.spec.categoryName }"
                    class="log-cell-ellipsis text-sm text-foreground-secondary"
            >
              {{ getCategoryName(row.original.spec.categoryName) }}
            </span>
          </template>
          <template #cell-counts="{ row }">
            <div class="flex items-center gap-1.5 text-sm">
              <span class="text-foreground-muted">{{ row.original.spec.requestCount }}</span>
              <span class="text-foreground-subtle">/</span>
              <span class="font-medium text-success">{{ row.original.spec.successCount }}</span>
              <span class="text-foreground-subtle">/</span>
              <span class="font-medium text-danger">{{ row.original.spec.failedCount }}</span>
            </div>
          </template>
          <template #cell-duration="{ row }">
            <span class="text-sm text-foreground-secondary">{{ formatDuration(row.original.spec.durationMs) }}</span>
          </template>
          <template #cell-autoPublish="{ row }">
            <VTag :color="row.original.spec.autoPublish ? 'success' : 'neutral'" size="sm">
              {{ row.original.spec.autoPublish ? '是' : '否' }}
            </VTag>
          </template>
          <template #cell-status="{ row }">
            <VStatusDot
                    v-if="isDeleting(row.original)"
                    animate
                    color="warning"
                    text="删除中"
            />
            <VTag
                    v-else
                    :color="getStatusColor(row.original.spec.status)"
                    size="sm"
            >
              {{ getStatusLabel(row.original.spec.status) }}
            </VTag>
          </template>
          <template #cell-actions="{ row }">
            <VDropdown placement="bottom-end">
              <VButton label="更多操作" variant="ghost" size="sm">
                <template #icon>
                  <IconMore/>
                </template>
              </VButton>
              <template #popper>
                <VDropdownItem @click="handleRowAction('detail', row.original)">查看详情</VDropdownItem>
                <VDropdownItem type="danger" @click="handleRowAction('delete', row.original)">删除</VDropdownItem>
              </template>
            </VDropdown>
          </template>
        </VTable>
    </div>
    <div class="sentence-list-pagination">
      <VPagination
              v-model:page="page"
              v-model:size="size"
              page-label="页"
              size-label="条 / 页"
              :total-label="`共 ${total} 项数据`"
              :total="total"
              :size-options="[20, 30, 50, 100]"
      />
    </div>

    <!-- 日志详情弹窗 -->
    <VModal
            v-model:visible="showDetailModal"
            title="AI 生成日志详情"
            :width="640"
    >
      <div v-if="detailLog" class="form-modal-body">
        <div class="mb-3 rounded-lg border border-border bg-surface-subtle p-3">
          <div class="grid grid-cols-2 gap-2 text-sm">
            <div>
              <span class="text-foreground-muted">时间：</span>
              <span class="text-foreground">{{ formatTime(detailLog.metadata.creationTimestamp) }}</span>
            </div>
            <div>
              <span class="text-foreground-muted">状态：</span>
              <VTag :color="getStatusColor(detailLog.spec.status)" size="sm">
                {{ getStatusLabel(detailLog.spec.status) }}
              </VTag>
            </div>
            <div>
              <span class="text-foreground-muted">主题：</span>
              <span class="text-foreground">{{ detailLog.spec.topic || '-' }}</span>
            </div>
            <div>
              <span class="text-foreground-muted">模型：</span>
              <span class="text-foreground">{{ detailLog.spec.modelName || '-' }}</span>
            </div>
            <div>
              <span class="text-foreground-muted">分类：</span>
              <span class="text-foreground">{{ getCategoryName(detailLog.spec.categoryName) }}</span>
            </div>
            <div>
              <span class="text-foreground-muted">耗时：</span>
              <span class="text-foreground">{{ formatDuration(detailLog.spec.durationMs) }}</span>
            </div>
            <div>
              <span class="text-foreground-muted">请求/成功/失败：</span>
              <span class="text-foreground">
                {{ detailLog.spec.requestCount }} /
                <span class="text-success">{{ detailLog.spec.successCount }}</span> /
                <span class="text-danger">{{ detailLog.spec.failedCount }}</span>
              </span>
            </div>
            <div>
              <span class="text-foreground-muted">自动发布：</span>
              <span class="text-foreground">{{ detailLog.spec.autoPublish ? '是' : '否' }}</span>
            </div>
          </div>
        </div>

        <div v-if="detailLog.spec.errorMessage" class="mb-3 rounded-lg border border-danger/30 bg-danger/5 p-3">
          <div class="mb-1 text-xs text-danger">错误信息</div>
          <div class="text-sm text-danger">{{ detailLog.spec.errorMessage }}</div>
        </div>

        <div class="rounded-lg border border-border bg-surface-subtle p-3">
          <div class="mb-2 text-xs text-foreground-muted">AI 生成的源数据</div>
          <div v-if="parsedGeneratedData.length > 0" class="space-y-2">
            <div
                    v-for="(item, index) in parsedGeneratedData"
                    :key="index"
                    class="rounded-md border border-border bg-white p-2.5"
            >
              <div class="text-sm text-foreground">{{ item.content || '-' }}</div>
              <div class="mt-1 flex items-center gap-3 text-xs text-foreground-muted">
                <span>作者：{{ item.author || '匿名' }}</span>
                <span>来源：{{ item.source || '未知' }}</span>
              </div>
            </div>
          </div>
          <div v-else class="py-4 text-center text-sm text-foreground-subtle">
            无源数据（该日志可能生成失败或未保存源数据）
          </div>
        </div>
      </div>
    </VModal>
  </VCard>
</template>

<script setup lang="ts">
import {
  Dialog,
  IconMagic,
  IconMore,
  IconRefreshLine,
  VButton,
  VCard,
  VDropdown,
  VDropdownItem,
  VFilterDropdown,
  VModal,
  VPagination,
  VStatusDot,
  VTable,
  VTag,
  createTableColumnHelper,
  type FilterDropdownValue,
} from '@halo-dev/components'
import {computed, onMounted, onUnmounted, ref, watch} from 'vue'
import {axiosInstance} from '@halo-dev/api-client'
import {categoryCoreApiClient} from '@/api'
import {useToast} from '@/composables/useToast'

const toast = useToast()

interface AiGenerateLog {
  apiVersion: string
  kind: string
  metadata: {
    name: string
    creationTimestamp: string
    deletionTimestamp?: string
  }
  spec: {
    modelName?: string
    topic?: string
    requestCount: number
    successCount: number
    failedCount: number
    categoryName?: string
    autoPublish: boolean
    status: 'RUNNING' | 'SUCCESS' | 'PARTIAL_SUCCESS' | 'FAILED'
    errorMessage?: string
    durationMs: number
    generatedData?: string
  }
}

interface AiGenerateLogList {
  page: number
  size: number
  total: number
  items: AiGenerateLog[]
}

const page = ref(1)
const size = ref(20)
const total = ref(0)
const loading = ref(false)
const logs = ref<AiGenerateLog[]>([])
const statusFilter = ref<FilterDropdownValue>()
const statusFilterOptions = [
  {label: '进行中', value: 'RUNNING'},
  {label: '成功', value: 'SUCCESS'},
  {label: '部分成功', value: 'PARTIAL_SUCCESS'},
  {label: '失败', value: 'FAILED'},
]
const triggering = ref(false)
const categories = ref<any[]>([])

const getRowKey = (row: AiGenerateLog) => row.metadata.name

const logColumn = createTableColumnHelper<AiGenerateLog>()
const logColumns = logColumn.columns([
  logColumn.display({id: 'createdAt', header: '时间'}),
  logColumn.display({id: 'topic', header: '主题'}),
  logColumn.display({id: 'modelName', header: '模型'}),
  logColumn.display({id: 'category', header: '分类', minSize: 100}),
  logColumn.display({id: 'counts', header: '请求/成功/失败'}),
  logColumn.display({id: 'duration', header: '耗时'}),
  logColumn.display({id: 'autoPublish', header: '自动发布'}),
  logColumn.display({id: 'status', header: '状态'}),
  logColumn.display({id: 'actions', header: '操作', size: 80, meta: {align: 'right'}}),
])

// 详情弹窗状态
const showDetailModal = ref(false)
const detailLog = ref<AiGenerateLog | null>(null)

// 删除轮询
let deletionRefetchTimer: ReturnType<typeof setInterval> | null = null
// 生成轮询
let generatePollTimer: ReturnType<typeof setInterval> | null = null
// 跳过下一次加载态（用于无感刷新时切换页码）
let skipLoadingFetch = false

const isDeleting = (log: AiGenerateLog): boolean => {
  return !!log.metadata?.deletionTimestamp
}

const hasDeletingLogs = computed(() => logs.value.some((log) => isDeleting(log)))

const hasRunningLogs = computed(() =>
  logs.value.some((log) => log.spec.status === 'RUNNING'),
)

const parsedGeneratedData = computed<Array<{ content?: string; author?: string; source?: string }>>(() => {
  if (!detailLog.value?.spec?.generatedData) return []
  try {
    return JSON.parse(detailLog.value.spec.generatedData)
  } catch {
    return []
  }
})

const getCategoryName = (categoryName?: string): string => {
  if (!categoryName) return '-'
  const category = categories.value.find((c) => c.metadata.name === categoryName)
  return category?.spec?.name || categoryName
}

const initCategories = async () => {
  try {
    const {data} = await categoryCoreApiClient.category.listCategory({page: 1, size: 100})
    categories.value = data.items || []
  } catch (e) {
    console.error('获取分类列表失败', e)
  }
}

const fetchLogs = async () => {
  loading.value = true
  try {
    const params: any = {page: page.value, size: size.value}
    if (statusFilter.value) {
      params.status = statusFilter.value
    }
    const {data} = await axiosInstance.get<AiGenerateLogList>(
            '/apis/console.api.hitokotohub.puresky.top/v1alpha1/ai-generate-logs',
            {params}
    )
    logs.value = data.items || []
    total.value = data.total || 0
  } catch (e) {
    console.error('获取AI生成日志失败', e)
    toast.error('加载AI生成日志失败')
  } finally {
    loading.value = false
  }
}

const fetchLogsSilently = async () => {
  try {
    const params: any = {page: page.value, size: size.value}
    if (statusFilter.value) {
      params.status = statusFilter.value
    }
    const {data} = await axiosInstance.get<AiGenerateLogList>(
            '/apis/console.api.hitokotohub.puresky.top/v1alpha1/ai-generate-logs',
            {params}
    )
    logs.value = data.items || []
    total.value = data.total || 0
  } catch (e) {
    console.error('静默刷新日志列表失败', e)
  }
}

const startDeletionRefetch = () => {
  if (deletionRefetchTimer) {
    clearInterval(deletionRefetchTimer)
  }
  deletionRefetchTimer = setInterval(async () => {
    if (hasDeletingLogs.value) {
      await fetchLogsSilently()
    } else {
      stopDeletionRefetch()
      await fetchLogsSilently()
    }
  }, 1000)
}

const stopDeletionRefetch = () => {
  if (deletionRefetchTimer) {
    clearInterval(deletionRefetchTimer)
    deletionRefetchTimer = null
  }
}

/* AI 生成轮询：静默刷新日志直到没有 RUNNING 状态的记录 */
const startGeneratePolling = () => {
  if (generatePollTimer) {
    clearInterval(generatePollTimer)
  }
  let pollCount = 0
  const maxPollCount = 150 /* 最多轮询 5 分钟（每 2 秒一次） */
  generatePollTimer = setInterval(async () => {
    pollCount++
    if (pollCount > maxPollCount) {
      stopGeneratePolling()
      return
    }
    await fetchLogsSilently()
    if (!hasRunningLogs.value) {
      stopGeneratePolling()
    }
  }, 2000)
}

const stopGeneratePolling = () => {
  if (generatePollTimer) {
    clearInterval(generatePollTimer)
    generatePollTimer = null
  }
}

const handleStatusChange = () => {
  page.value = 1
  fetchLogs()
}

const handleTriggerGenerate = async () => {
  triggering.value = true
  try {
    await axiosInstance.post(
      '/apis/console.api.hitokotohub.puresky.top/v1alpha1/ai-generate-logs/-/trigger'
    )
    toast.success('AI生成任务已触发，请稍后查看日志')
    /* 无感刷新：回到第一页静默拉取，然后轮询直到生成完成 */
    if (page.value !== 1) {
      skipLoadingFetch = true
      page.value = 1
    } else {
      await fetchLogsSilently()
    }
    startGeneratePolling()
  } catch (e: any) {
    const msg = e?.response?.data?.message || '触发AI生成失败'
    toast.error(msg)
  } finally {
    triggering.value = false
  }
}

const handleDetail = (log: AiGenerateLog) => {
  detailLog.value = log
  showDetailModal.value = true
}

const handleRowAction = (command: string, log: AiGenerateLog) => {
  if (command === 'detail') {
    handleDetail(log)
  } else if (command === 'delete') {
    handleDelete(log)
  }
}

const handleDelete = (log: AiGenerateLog) => {
  Dialog.warning({
    title: '删除确认',
    description: `确定要删除该AI生成日志吗？该操作不可撤销。`,
    confirmType: 'danger',
    confirmText: '删除',
    cancelText: '取消',
    onConfirm: async () => {
      try {
        await axiosInstance.delete(
          `/apis/console.api.hitokotohub.puresky.top/v1alpha1/ai-generate-logs/${log.metadata.name}`,
        )
        toast.success('删除成功')
        await fetchLogsSilently()
        startDeletionRefetch()
      } catch (e: any) {
        const msg = e?.response?.data?.message || '删除失败'
        toast.error(msg)
      }
    },
  })
}

const formatTime = (timestamp: string): string => {
  if (!timestamp) return '-'
  try {
    const date = new Date(timestamp)
    return date.toLocaleString('zh-CN', {
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit'
    })
  } catch {
    return timestamp
  }
}

const formatDuration = (ms: number): string => {
  if (!ms) return '-'
  if (ms < 1000) return `${ms}ms`
  return `${(ms / 1000).toFixed(1)}s`
}

const getStatusColor = (status: string): 'success' | 'warning' | 'danger' | 'info' => {
  switch (status) {
    case 'SUCCESS':
      return 'success'
    case 'PARTIAL_SUCCESS':
      return 'warning'
    case 'FAILED':
      return 'danger'
    default:
      return 'info'
  }
}

const getStatusLabel = (status: string): string => {
  switch (status) {
    case 'RUNNING':
      return '进行中'
    case 'SUCCESS':
      return '成功'
    case 'PARTIAL_SUCCESS':
      return '部分成功'
    case 'FAILED':
      return '失败'
    default:
      return status
  }
}

watch(page, () => {
  if (skipLoadingFetch) {
    skipLoadingFetch = false
    fetchLogsSilently()
  } else {
    fetchLogs()
  }
})
watch(size, () => {
  page.value = 1
  fetchLogs()
})

onMounted(() => {
  initCategories()
  fetchLogs()
})

onUnmounted(() => {
  stopDeletionRefetch()
  stopGeneratePolling()
})
</script>

<style scoped>
.sentence-card-header {
  display: flex;
  flex: 1 1 auto;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  gap: 16px;
  padding: 12px 16px;
}

.sentence-list-pagination {
  padding: 12px 16px;
  border-top: 1px solid var(--ui-color-border);
}

.log-cell-ellipsis {
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 240px;
}
</style>
