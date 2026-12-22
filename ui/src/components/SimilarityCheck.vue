<template>
  <div class="sim-page">
    <!-- ======================== 控制面板 ======================== -->
    <VCard class="sim-panel">
      <template #title>
        <span class="flex flex-wrap items-center gap-2.5">
          句子相似度检查
          <VStatusDot
            v-if="latestLog"
            :color="getStatusColor(latestLog.spec.status)"
            :animate="latestLog.spec.status === 'RUNNING'"
            :text="getStatusLabel(latestLog.spec.status)"
          />
        </span>
      </template>

      <p class="mb-4 text-sm text-foreground-secondary">
        对所有已保存的句子进行两两相似度比对，发现重复或高度相似的内容
      </p>

      <div class="sim-panel-controls">
        <div class="sim-field">
          <label class="sim-field-label">算法</label>
          <VSegmentedControl
            v-model="checkAlgorithm"
            aria-label="相似度算法"
            :options="algorithmOptions"
          />
        </div>

        <div class="sim-field sim-field--grow">
          <label class="sim-field-label">
            相似度阈值
            <VTag size="xs" variant="soft" color="primary">{{ (checkThreshold * 100).toFixed(0) }}%</VTag>
          </label>
          <div class="sim-slider-wrap">
            <input
              v-model.number="checkThreshold"
              class="sim-slider"
              type="range"
              min="0.1"
              max="1"
              step="0.05"
              aria-label="相似度阈值"
            />
          </div>
        </div>

        <VButton
          color="primary"
          :loading="triggering"
          class="sim-trigger-btn"
          @click="handleTriggerCheck"
        >
          <template #icon>
            <IconSearch/>
          </template>
          立即检查
        </VButton>
      </div>

      <!-- 检查进度 -->
      <Transition name="sim-collapse">
        <div v-if="isChecking" class="sim-progress">
          <div class="sim-progress-track"><div class="sim-progress-fill"></div></div>
          <span class="sim-progress-label">正在执行检查...</span>
        </div>
      </Transition>
    </VCard>

    <!-- ======================== 结果指标 ======================== -->
    <Transition name="sim-fade">
      <div
        v-if="latestLog"
        class="overflow-hidden rounded-base bg-surface"
      >
        <VDescription :columns="4" size="sm" bordered>
          <VDescriptionItem label="句子总数" :content="latestLog.spec.totalSentences"/>
          <VDescriptionItem label="比较对数" :content="latestLog.spec.totalPairs.toLocaleString()"/>
          <VDescriptionItem label="相似对数">
            <span
              class="font-medium"
              :class="latestLog.spec.similarPairCount > 0 ? 'text-danger' : 'text-success'"
            >{{ latestLog.spec.similarPairCount }}</span>
          </VDescriptionItem>
          <VDescriptionItem label="算法" :content="latestLog.spec.algorithm"/>
          <VDescriptionItem label="阈值" :content="`${(latestLog.spec.threshold * 100).toFixed(0)}%`"/>
          <VDescriptionItem label="耗时" :content="formatDuration(latestLog.spec.durationMs)"/>
          <VDescriptionItem
            label="触发方式"
            :content="latestLog.spec.triggerType === 'MANUAL' ? '手动触发' : '定时触发'"
          />
          <VDescriptionItem label="检查时间" :content="formatTime(latestLog.metadata.creationTimestamp)"/>
        </VDescription>
      </div>
    </Transition>

    <!-- ======================== 结果展示 ======================== -->
    <VCard v-if="latestLog && latestLog.spec.status === 'SUCCESS'" flush>
      <template #title>
        <span class="flex items-center gap-2">
          检查结果
          <VTag
            size="sm"
            variant="soft"
            :color="latestLog.spec.similarPairCount > 0 ? 'danger' : 'success'"
          >
            {{ latestLog.spec.similarPairCount > 0 ? `${latestLog.spec.similarPairCount} 组相似` : '无相似' }}
          </VTag>
        </span>
      </template>
      <template #actions>
        <VSegmentedControl
          v-model="viewMode"
          aria-label="结果视图"
          size="sm"
          :options="viewModeOptions"
        />
      </template>

      <div class="p-4">
        <Transition name="sim-slide" mode="out-in">
          <!-- 分组视图 -->
          <div v-if="viewMode === 'group'" key="group" class="flex flex-col gap-3">
            <VEmpty
              v-if="groups.length === 0 && !groupLoading"
              size="sm"
              :show-image="false"
              title="未发现相似句子"
              message="所有内容均为唯一"
            />
            <template v-else>
              <!-- 批量操作栏 -->
              <div
                v-if="groups.length > 0"
                class="flex flex-wrap items-center justify-between gap-3 rounded-base border border-border bg-surface-subtle px-3.5 py-2.5"
              >
                <span class="text-sm text-foreground-secondary">
                  共 <strong class="font-semibold text-foreground">{{ groupTotal }}</strong> 组相似句子
                </span>
                <VButton
                  size="sm"
                  color="danger"
                  variant="outline"
                  :loading="batchDeleting"
                  @click="handleBatchDeleteNonOptimal"
                >
                  <template #icon><IconDeleteBin/></template>
                  批量删除非最优句子
                </VButton>
              </div>
              <!-- 加载中 -->
              <div v-if="groupLoading" class="flex flex-col items-center gap-3 py-12">
                <VLoading/>
                <p class="text-sm text-foreground-secondary">正在加载分组数据...</p>
              </div>
              <!-- 分组列表 -->
              <div v-else class="max-h-[520px] overflow-y-auto">
                <div class="flex flex-col gap-3 p-0.5">
                  <VCard
                    v-for="(group, gi) in groups"
                    :key="group.groupId"
                    variant="soft"
                    flush
                  >
                    <!-- 最优句子 -->
                    <div class="flex items-start gap-2.5 border-b border-border bg-primary/5 px-3.5 py-3">
                      <span class="mt-0.5 flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-primary text-xs font-semibold text-white">
                        {{ (groupPage - 1) * groupSize + gi + 1 }}
                      </span>
                      <div class="flex min-w-0 flex-1 flex-col gap-2">
                        <div class="flex flex-wrap items-center gap-2">
                          <VTag size="xs" variant="soft" color="primary">最优</VTag>
                          <span
                            class="min-w-0 flex-1 text-sm font-medium leading-relaxed text-foreground"
                            :title="group.bestSentence.content"
                          >{{ group.bestSentence.content }}</span>
                          <span class="inline-flex shrink-0 items-center gap-1 text-xs text-foreground-muted">
                            <IconLink class="h-3 w-3"/>
                            关联 {{ group.similarCount }} 个句子
                          </span>
                        </div>
                        <div class="flex flex-wrap items-center gap-1.5">
                          <VTag size="sm" variant="soft">作者：{{ group.bestSentence.author || '匿名' }}</VTag>
                          <VTag size="sm" variant="soft">分类：{{ getCategoryName(group.bestSentence.category) }}</VTag>
                          <VTag size="sm" variant="soft">来源：{{ group.bestSentence.source || '未知' }}</VTag>
                          <VTag size="sm" variant="soft" :color="group.bestSentence.published ? 'success' : 'neutral'">
                            {{ group.bestSentence.published ? '已发布' : '未发布' }}
                          </VTag>
                          <VTag size="sm" variant="soft" color="primary">评分 {{ group.bestSentenceScore.toFixed(1) }}</VTag>
                        </div>
                      </div>
                    </div>
                    <!-- 相似句子列表 -->
                    <div class="flex flex-col">
                      <div
                        v-for="item in group.similarSentences"
                        :key="item.name"
                        class="flex flex-wrap items-center justify-between gap-3 border-b border-border px-3.5 py-2.5 transition-colors last:border-b-0 hover:bg-surface-hover sm:flex-nowrap"
                      >
                        <div class="flex min-w-0 flex-1 flex-col gap-1.5">
                          <span
                            class="line-clamp-2 text-sm leading-relaxed text-foreground-secondary"
                            :title="item.content"
                          >{{ item.content }}</span>
                          <div class="flex flex-wrap items-center gap-1.5">
                            <VTag size="sm" variant="soft">作者：{{ item.author || '匿名' }}</VTag>
                            <VTag size="sm" variant="soft">分类：{{ getCategoryName(item.category) }}</VTag>
                            <VTag size="sm" variant="soft" :color="item.published ? 'success' : 'neutral'">
                              {{ item.published ? '已发布' : '未发布' }}
                            </VTag>
                            <VTag size="sm" variant="soft">评分 {{ item.score.toFixed(1) }}</VTag>
                          </div>
                        </div>
                        <div class="flex shrink-0 items-center gap-2.5">
                          <span
                            class="w-12 text-right text-xs font-semibold"
                            :class="getSimTextClass(item.similarity)"
                          >{{ (item.similarity * 100).toFixed(1) }}%</span>
                          <div class="h-1.5 w-16 overflow-hidden rounded-full bg-surface-muted">
                            <div
                              class="h-full rounded-full transition-all"
                              :class="getSimBarClass(item.similarity)"
                              :style="{ width: `${item.similarity * 100}%` }"
                            ></div>
                          </div>
                          <VButton
                            label="删除"
                            color="danger"
                            variant="ghost"
                            size="sm"
                            :loading="deletingSentence === item.name"
                            @click="handleDeleteSentence(item.name, item.content)"
                          >
                            <template #icon>
                              <IconDeleteBin/>
                            </template>
                          </VButton>
                        </div>
                      </div>
                    </div>
                    <!-- 组统计 -->
                    <div class="flex flex-wrap items-center gap-4 border-t border-border px-3.5 py-2.5 text-xs text-foreground-muted">
                      <span>最高相似度 <strong class="font-semibold text-foreground">{{ (group.maxSimilarity * 100).toFixed(1) }}%</strong></span>
                      <span>平均相似度 <strong class="font-semibold text-foreground">{{ (group.avgSimilarity * 100).toFixed(1) }}%</strong></span>
                    </div>
                  </VCard>
                </div>
              </div>
              <!-- 分页 -->
              <div class="flex justify-center pt-1">
                <VPagination
                  v-model:page="groupPage"
                  v-model:size="groupSize"
                  :total="groupTotal"
                  :size-options="[5, 10, 20]"
                  @change="fetchGroups"
                />
              </div>
            </template>
          </div>

          <!-- 热力图视图 -->
          <div v-else key="heatmap" class="min-h-[160px]">
            <VEmpty
              v-if="groups.length === 0"
              size="sm"
              :show-image="false"
              title="未发现相似句子"
              message="无需生成热力图"
            />
            <div v-else>
              <VAlert
                color="info"
                :closable="false"
                class="mb-3"
                :title="`展示前 ${heatmapSentences.length} 个句子的关联矩阵，颜色越深相似度越高`"
              />
              <VChart
                v-if="heatmapOption"
                :option="heatmapOption"
                :style="{ height: '480px', width: '100%' }"
                autoresize
              />
            </div>
          </div>
        </Transition>
      </div>
    </VCard>

    <!-- 检查中 -->
    <VCard v-else-if="latestLog && latestLog.spec.status === 'RUNNING'">
      <div class="flex flex-col items-center gap-3 py-12">
        <VLoading/>
        <p class="text-sm text-foreground-secondary">正在执行相似度检查...</p>
      </div>
    </VCard>

    <!-- 检查失败 -->
    <VAlert
      v-else-if="latestLog && latestLog.spec.status === 'FAILED'"
      color="danger"
      :closable="false"
      title="检查失败"
      :description="latestLog.spec.errorMessage || '未知错误'"
    >
      <template #actions>
        <VButton
          size="sm"
          color="danger"
          variant="outline"
          :loading="triggering"
          @click="handleTriggerCheck"
        >
          重新检查
        </VButton>
      </template>
    </VAlert>

    <!-- 无检查记录 -->
    <VCard v-else>
      <VEmpty
        size="sm"
        :show-image="false"
        title="暂无检查结果"
        message="点击上方「立即检查」按钮，对所有句子进行相似度比对"
      />
    </VCard>
  </div>
</template>

<script setup lang="ts">
import {
  Dialog,
  IconDashboard,
  IconDeleteBin,
  IconLink,
  IconSearch,
  VAlert,
  VButton,
  VCard,
  VDescription,
  VDescriptionItem,
  VEmpty,
  VLoading,
  VSegmentedControl,
  VStatusDot,
  VTag,
  VPagination,
} from '@halo-dev/components'
import {computed, markRaw, onMounted, onUnmounted, ref} from 'vue'
import {axiosInstance} from '@halo-dev/api-client'
import VChart from 'vue-echarts'
import {use} from 'echarts/core'
import {HeatmapChart} from 'echarts/charts'
import {GridComponent, TooltipComponent, VisualMapComponent} from 'echarts/components'
import {CanvasRenderer} from 'echarts/renderers'
import {categoryCoreApiClient, sentenceCoreApiClient} from '@/api'
import type {Category} from '@/api/generated'
import {useToast} from '@/composables/useToast'

const toast = useToast()

use([HeatmapChart, GridComponent, TooltipComponent, VisualMapComponent, CanvasRenderer])

// ============== 类型定义 ==============

interface SentenceInfo {
  name: string
  content: string
  category: string
  author: string
  source: string
  published: boolean
  likeCount: number
  viewCount: number
  score: number
  similarity: number
}

interface SimilarityGroup {
  groupId: string
  bestSentence: SentenceInfo
  bestSentenceScore: number
  similarSentences: SentenceInfo[]
  similarCount: number
  maxSimilarity: number
  avgSimilarity: number
}

interface GroupResult {
  page: number
  size: number
  total: number
  groups: SimilarityGroup[]
}

interface SimilarityCheckLog {
  apiVersion: string
  kind: string
  metadata: {
    name: string
    creationTimestamp: string
  }
  spec: {
    triggerType: 'MANUAL' | 'SCHEDULED'
    triggeredBy: string
    algorithm: string
    threshold: number
    totalSentences: number
    totalPairs: number
    similarPairCount: number
    durationMs: number
    status: 'RUNNING' | 'SUCCESS' | 'FAILED'
    errorMessage?: string
  }
}

interface SimilarityCheckLogList {
  page: number
  size: number
  total: number
  items: SimilarityCheckLog[]
}

// ============== 状态 ==============
const checkAlgorithm = ref('COSINE')
const algorithmOptions = [
  {value: 'COSINE', label: '余弦（TF-IDF）'},
  {value: 'JACCARD', label: 'Jaccard'},
]
const checkThreshold = ref(0.8)
const triggering = ref(false)
const latestLog = ref<SimilarityCheckLog | null>(null)
const viewMode = ref<'group' | 'heatmap'>('group')
const viewModeOptions = [
  {value: 'group', label: '分组', icon: markRaw(IconLink)},
  {value: 'heatmap', label: '热力图', icon: markRaw(IconDashboard)},
]

// 分组数据
const groups = ref<SimilarityGroup[]>([])
const groupPage = ref(1)
const groupSize = ref(5)
const groupTotal = ref(0)
const groupLoading = ref(false)
const batchDeleting = ref(false)

const categories = ref<Category[]>([])

const deletingSentence = ref<string | null>(null)

let checkPollTimer: ReturnType<typeof setTimeout> | null = null

// ==================== 计算属性 ====================
const isChecking = computed(() =>
  latestLog.value?.spec.status === 'RUNNING' || triggering.value,
)

const categoryMap = computed(() => {
  const map = new Map<string, string>()
  for (const c of categories.value) {
    map.set(c.metadata.name, c.spec.name)
  }
  return map
})

// ==================== 热力图 ====================
const HEATMAP_MAX = 30

const heatmapSentences = computed(() => {
  const seen = new Set<string>()
  const result: { name: string; content: string }[] = []
  for (const group of groups.value) {
    if (!seen.has(group.bestSentence.name)) {
      seen.add(group.bestSentence.name)
      result.push({name: group.bestSentence.name, content: group.bestSentence.content})
      if (result.length >= HEATMAP_MAX) break
    }
    for (const item of group.similarSentences) {
      if (!seen.has(item.name)) {
        seen.add(item.name)
        result.push({name: item.name, content: item.content})
        if (result.length >= HEATMAP_MAX) break
      }
    }
    if (result.length >= HEATMAP_MAX) break
  }
  return result
})

const heatmapOption = computed(() => {
  const sentences = heatmapSentences.value
  if (sentences.length === 0) return null

  // 从所有分组中构建相似度矩阵
  const simMap = new Map<string, number>()
  for (const group of groups.value) {
    const best = group.bestSentence
    for (const item of group.similarSentences) {
      simMap.set(`${best.name}|${item.name}`, item.similarity)
    }
  }

  const labels = sentences.map((_, i) => `#${i + 1}`)
  const data: [number, number, number][] = []

  for (let i = 0; i < sentences.length; i++) {
    for (let j = i; j < sentences.length; j++) {
      const key1 = `${sentences[i].name}|${sentences[j].name}`
      const key2 = `${sentences[j].name}|${sentences[i].name}`
      const sim = simMap.get(key1) ?? simMap.get(key2)
      data.push([i, j, sim ?? (i === j ? 1 : 0)])
    }
  }

  return {
    tooltip: {
      position: 'top',
      formatter: (params: any) => {
        const [i, j, val] = params.data
        const s1 = sentences[i]
        const s2 = sentences[j]
        return `<div style="max-width:400px">
          <div style="font-weight:bold;margin-bottom:4px">相似度: ${(val * 100).toFixed(1)}%</div>
          <div style="margin-bottom:2px">A: ${s1.content.slice(0, 40)}${s1.content.length > 40 ? '...' : ''}</div>
          <div>B: ${s2.content.slice(0, 40)}${s2.content.length > 40 ? '...' : ''}</div>
        </div>`
      },
    },
    grid: {top: 30, bottom: 80, left: 60, right: 30},
    xAxis: {type: 'category', data: labels, splitArea: {show: true}, axisLabel: {fontSize: 11}},
    yAxis: {type: 'category', data: labels, splitArea: {show: true}, axisLabel: {fontSize: 11}},
    visualMap: {
      min: 0, max: 1, calculable: true, orient: 'horizontal',
      left: 'center', bottom: 10,
      inRange: {color: ['#f0f9ff', '#fda4af', '#e11d48']},
      text: ['高', '低'],
    },
    series: [{
      type: 'heatmap', data,
      label: {show: false},
      emphasis: {itemStyle: {shadowBlur: 10, shadowColor: 'rgba(0, 0, 0, 0.5)'}},
    }],
  }
})

// ==================== 数据获取 ====================

const BASE = '/apis/console.api.hitokotohub.puresky.top/v1alpha1'

const getCategoryName = (categoryId: string): string => {
  return categoryMap.value.get(categoryId) || categoryId || '-'
}

const initCategories = async () => {
  try {
    const {data} = await categoryCoreApiClient.category.listCategory({page: 1, size: 100})
    categories.value = data.items || []
  } catch (e) {
    console.error('获取分类列表失败', e)
  }
}

const fetchLatestLog = async (silent = false) => {
  try {
    const {data} = await axiosInstance.get<SimilarityCheckLogList>(
      `${BASE}/similarity-check-logs`,
      {params: {page: 1, size: 1}},
    )
    if (data.items?.length > 0) {
      latestLog.value = data.items[0]
    } else {
      latestLog.value = null
    }
  } catch (e) {
    if (!silent) console.error('获取检查日志失败', e)
  }
}

const fetchGroups = async () => {
  groupLoading.value = true
  try {
    const {data} = await axiosInstance.get<GroupResult>(
      `${BASE}/similarity-check-groups`,
      {params: {page: groupPage.value, size: groupSize.value}},
    )
    groups.value = data.groups || []
    groupTotal.value = data.total || 0
  } catch (e) {
    console.error('获取分组数据失败', e)
    groups.value = []
    groupTotal.value = 0
  } finally {
    groupLoading.value = false
  }
}

// ==================== 检查触发 ====================
const handleTriggerCheck = async () => {
  triggering.value = true
  try {
    await axiosInstance.post(
      `${BASE}/similarity-check-logs/-/trigger`,
      null,
      {params: {algorithm: checkAlgorithm.value, threshold: checkThreshold.value}},
    )
    toast.success('检查任务已触发')
    await fetchLatestLog()
    startCheckPolling()
  } catch (e: any) {
    toast.error(e?.response?.data?.message || '触发检查失败')
  } finally {
    triggering.value = false
  }
}

const startCheckPolling = () => {
  if (checkPollTimer) clearTimeout(checkPollTimer)
  let count = 0
  const poll = async () => {
    if (++count > 90) { stopCheckPolling(); return }
    await fetchLatestLog(true)
    if (latestLog.value && latestLog.value.spec.status !== 'RUNNING') {
      stopCheckPolling()
      // 检查完成后重新加载数据
      groupPage.value = 1
      await fetchGroups()
      return
    }
    // 递增间隔：前10次1s，之后3s
    const interval = count <= 10 ? 1000 : 3000
    checkPollTimer = setTimeout(poll, interval)
  }
  checkPollTimer = setTimeout(poll, 1000)
}

const stopCheckPolling = () => {
  if (checkPollTimer) { clearTimeout(checkPollTimer); checkPollTimer = null }
}

// ==================== 删除 ====================
const handleDeleteSentence = (name: string, content: string) => {
  if (deletingSentence.value) return  // 防重复点击
  Dialog.warning({
    title: '删除确认',
    description: `确定要删除「${content.slice(0, 30)}${content.length > 30 ? '...' : ''}」吗？此操作不可撤销。`,
    confirmType: 'danger',
    confirmText: '删除',
    cancelText: '取消',
    onConfirm: async () => {
      deletingSentence.value = name
      try {
        await sentenceCoreApiClient.sentence.deleteSentence({name})
        toast.success('删除成功')
        // 乐观更新：直接从本地 groups 中移除该句子，保持排序不变
        removeSentenceFromGroups(name)
      } catch (e) {
        console.error('删除失败', e)
        toast.error('删除失败')
      } finally {
        deletingSentence.value = null
      }
    },
  })
}

/**
 * 从本地 groups 中移除指定句子（乐观更新）
 * - 如果删除的是相似句子：从 similarSentences 中移除，更新 similarCount
 * - 如果删除的是最优句子：从相似句子中选评分最高的作为新最优
 * - 如果删除后组内不足 2 个句子，移除整个组
 */
const removeSentenceFromGroups = (name: string) => {
  const newGroups: SimilarityGroup[] = []
  for (const group of groups.value) {
    // 删除的是最优句子
    if (group.bestSentence.name === name) {
      if (group.similarSentences.length === 0) {
        // 组内没有其他句子，移除整个组
        groupTotal.value--
        continue
      }
      // 从相似句子中选评分最高的作为新最优
      const sorted = [...group.similarSentences].sort((a, b) => b.score - a.score)
      const newBest = sorted[0]
      const newSimilar = sorted.slice(1)
      newGroups.push({
        ...group,
        bestSentence: newBest,
        bestSentenceScore: newBest.score,
        similarSentences: newSimilar,
        similarCount: newSimilar.length,
      })
      continue
    }

    // 删除的是相似句子
    const idx = group.similarSentences.findIndex(s => s.name === name)
    if (idx >= 0) {
      const newSimilar = group.similarSentences.filter(s => s.name !== name)
      if (newSimilar.length === 0) {
        // 组内只剩最优句子，移除整个组
        groupTotal.value--
        continue
      }
      newGroups.push({
        ...group,
        similarSentences: newSimilar,
        similarCount: newSimilar.length,
      })
      continue
    }

    // 该组不包含被删除的句子，保持不变
    newGroups.push(group)
  }
  groups.value = newGroups
}

/**
 * 乐观更新：批量移除所有非最优句子（仅保留每组最优）
 * - 每组仅保留最优句子，similarSentences 清空 → 组内不足 2 句 → 移除整个组
 * - 直接修改 groups.value，触发响应式更新，无需等待后端返回
 */
const removeAllNonOptimalFromGroups = () => {
  const newGroups: SimilarityGroup[] = []
  for (const group of groups.value) {
    if (group.similarSentences.length > 0) {
      continue
    }
    newGroups.push(group)
  }
  groups.value = newGroups
  groupTotal.value = newGroups.length
}

const handleBatchDeleteNonOptimal = () => {
  if (groupTotal.value === 0) {
    toast.info('没有可删除的非最优句子')
    return
  }
  Dialog.warning({
    title: '批量删除确认',
    description: `将删除全部 ${groupTotal.value} 组相似中的非最优句子，仅保留每组的最优句子。此操作不可撤销，确定继续？`,
    confirmType: 'danger',
    confirmText: '全部删除',
    cancelText: '取消',
    onConfirm: async () => {
      batchDeleting.value = true
      try {
        const {data} = await axiosInstance.post<{message: string; deleted: number}>(
          `${BASE}/similarity-check-groups/-/delete-nonoptimal`,
        )
        toast.success(data.message || '批量删除完成')
        removeAllNonOptimalFromGroups()
        groupPage.value = 1
        await fetchLatestLog()
        await fetchGroups()
      } catch (e: any) {
        toast.error(e?.response?.data?.message || '批量删除失败')
      } finally {
        batchDeleting.value = false
      }
    },
  })
}

// ==================== 格式化工具 ====================
const formatTime = (ts: string): string => {
  if (!ts) return '-'
  try {
    return new Date(ts).toLocaleString('zh-CN', {
      year: 'numeric', month: '2-digit', day: '2-digit',
      hour: '2-digit', minute: '2-digit', second: '2-digit',
    })
  } catch { return ts }
}

const formatDuration = (ms: number): string => {
  if (!ms) return '-'
  if (ms < 1000) return `${ms}ms`
  return `${(ms / 1000).toFixed(1)}s`
}

const getStatusLabel = (status: string): string => {
  switch (status) {
    case 'RUNNING': return '进行中'
    case 'SUCCESS': return '成功'
    case 'FAILED': return '失败'
    default: return status
  }
}

const getStatusColor = (status: string): 'success' | 'warning' | 'danger' => {
  switch (status) {
    case 'RUNNING': return 'warning'
    case 'SUCCESS': return 'success'
    case 'FAILED': return 'danger'
    default: return 'warning'
  }
}

const getSimTextClass = (sim: number): string => {
  if (sim >= 0.9) return 'text-danger'
  if (sim >= 0.7) return 'text-warning'
  return 'text-info'
}

const getSimBarClass = (sim: number): string => {
  if (sim >= 0.9) return 'bg-danger'
  if (sim >= 0.7) return 'bg-warning'
  return 'bg-info'
}

// ==================== 生命周期 ====================
onMounted(() => {
  initCategories()
  fetchLatestLog().then(() => {
    if (latestLog.value && latestLog.value.spec.status === 'SUCCESS') {
      fetchGroups()
    } else if (latestLog.value?.spec.status === 'RUNNING') {
      startCheckPolling()
    }
  })
})

onUnmounted(() => {
  stopCheckPolling()
})
</script>

<style scoped lang="scss">
/* ============================ 基础 ============================ */
.sim-page {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* ============================ 控制面板 ============================ */
.sim-panel {
  --v-card-padding-x: 24px;
  --v-card-padding-y: 20px;
}

.sim-panel-controls {
  display: flex;
  align-items: flex-end;
  gap: 16px;
  flex-wrap: wrap;
}

.sim-field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.sim-field--grow {
  flex: 1 1 200px;
  max-width: 280px;
}

.sim-field-label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  font-weight: 500;
  color: var(--ui-color-foreground-muted);
}

.sim-slider-wrap {
  padding: 0 4px;
}

.sim-slider {
  width: 100%;
  margin: 10px 0;
  accent-color: var(--ui-color-primary);
  cursor: pointer;
}

.sim-trigger-btn {
  margin-left: auto;
}

/* 检查进度 */
.sim-progress {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 14px;
  padding: 8px 12px;
  border-radius: 8px;
  background: color-mix(in oklab, var(--ui-color-primary) 8%, transparent);
}

.sim-progress-track {
  position: relative;
  flex: 1;
  height: 3px;
  border-radius: 2px;
  background: color-mix(in oklab, var(--ui-color-primary) 15%, transparent);
  overflow: hidden;
}

.sim-progress-fill {
  position: absolute;
  inset: 0;
  border-radius: 2px;
  background: linear-gradient(
    90deg,
    var(--ui-color-primary),
    color-mix(in oklab, var(--ui-color-primary) 60%, white),
    var(--ui-color-primary)
  );
  background-size: 200% 100%;
  animation: sim-shimmer 1.5s linear infinite;
}

@keyframes sim-shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.sim-progress-label {
  font-size: 12px;
  color: var(--ui-color-foreground-muted);
  white-space: nowrap;
}

/* ============================ 过渡 ============================ */
.sim-fade-enter-active { transition: all 0.3s ease; }
.sim-fade-enter-from { opacity: 0; transform: translateY(8px); }

.sim-collapse-enter-active,
.sim-collapse-leave-active {
  transition: all 0.25s ease;
  overflow: hidden;
}
.sim-collapse-enter-from,
.sim-collapse-leave-to { opacity: 0; max-height: 0; margin-top: 0 !important; }
.sim-collapse-enter-to,
.sim-collapse-leave-from { opacity: 1; max-height: 50px; }

.sim-slide-enter-active,
.sim-slide-leave-active { transition: all 0.2s ease; }
.sim-slide-enter-from { opacity: 0; transform: translateX(10px); }
.sim-slide-leave-to { opacity: 0; transform: translateX(-10px); }

/* ============================ 响应式 ============================ */
@media (max-width: 768px) {
  .sim-panel {
    --v-card-padding-x: 16px;
    --v-card-padding-y: 16px;
  }

  .sim-panel-controls {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
  }

  .sim-field--grow {
    width: 100%;
    max-width: none;
  }

  .sim-trigger-btn {
    margin-left: 0;
    width: 100%;
  }
}
</style>
