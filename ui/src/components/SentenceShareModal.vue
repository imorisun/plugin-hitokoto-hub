<template>
  <VModal
    v-model:visible="modalVisible"
    title="分享句子"
    :width="480"
  >
    <div class="share-modal-body">
      <!-- 分享卡片预览 -->
      <div class="share-preview-wrap" :data-theme="displayedTheme">
        <div class="share-preview-stage">
          <Transition name="share-card-fade">
            <img
              v-if="displayedSrc && !cardError"
              :key="displayedSrc"
              :src="displayedSrc"
              class="share-card-preview"
              alt="分享卡片预览"
              @load="handleCardLoaded"
              @error="handleCardError"
            />
          </Transition>
          <Transition name="share-status-fade">
            <div v-if="loading" class="share-preview-status">
              <VLoading />
              <span>卡片生成中...</span>
            </div>
            <div v-else-if="cardError" class="share-preview-status share-preview-status--error">
              卡片生成失败，请稍后重试
            </div>
          </Transition>
        </div>
        <VButton
          class="share-theme-toggle"
          :label="cardTheme === 'dark' ? '切换到日间卡片' : '切换到夜间卡片'"
          shape="circle"
          variant="soft"
          size="sm"
          @click="toggleCardTheme"
        >
          <template #icon>
            <IconSunny v-if="cardTheme === 'dark'"/>
            <IconMoon v-else/>
          </template>
        </VButton>
      </div>

      <!-- 分享操作 -->
      <div class="share-actions">
        <VButton class="w-full" :loading="copying" @click="handleCopyLink">
          <template #icon>
            <IconLink />
          </template>
          复制链接
        </VButton>
        <VButton class="w-full" @click="handleDownloadCard">
          <template #icon>
            <IconArrowDownCircleLine />
          </template>
          保存图片
        </VButton>
        <VButton class="w-full" :loading="copying" @click="handleCopyText">
          <template #icon>
            <IconClipboardLine />
          </template>
          复制内容
        </VButton>
      </div>
    </div>
    <template #footer>
      <div class="modal-footer">
        <VButton @click="modalVisible = false">关闭</VButton>
      </div>
    </template>
  </VModal>
</template>

<script setup lang="ts">
import {
  IconArrowDownCircleLine,
  IconClipboardLine,
  IconLink,
  VButton,
  VLoading,
  VModal,
} from '@halo-dev/components'
import IconMoon from '~icons/ri/moon-line'
import IconSunny from '~icons/ri/sun-line'
import {computed, ref, watch} from 'vue'
import {sentenceShareConsoleApiClient} from '@/api'
import type {SharePayload} from '@/api'
import type {Sentence} from '@/api/generated'
import {useToast} from '@/composables/useToast'

const props = defineProps<{
  visible: boolean
  sentence: Sentence | null
}>()

const emit = defineEmits<{
  (e: 'update:visible', value: boolean): void
}>()

const toast = useToast()

const modalVisible = computed({
  get: () => props.visible,
  set: (value: boolean) => emit('update:visible', value),
})

const payload = ref<SharePayload | null>(null)
const loading = ref(false)
const cardError = ref(false)
const cardLoaded = ref(false)
const copying = ref(false)
/* 卡片主题：dark（夜间）/ light（日间），默认夜间与品牌调性一致 */
const cardTheme = ref<'dark' | 'light'>('dark')
/* 当前实际展示的卡片主题与地址，切换时先预加载新图再交叉渐变替换 */
const displayedTheme = ref<'dark' | 'light'>('dark')
const displayedSrc = ref('')
let loadToken = 0
let cardLoadToken = 0

const cardSrc = computed(() =>
  props.sentence?.metadata?.name
    ? sentenceShareConsoleApiClient.getShareCardUrl(
        props.sentence.metadata.name,
        cardTheme.value,
      )
    : '',
)

/** 切换卡片日间/夜间主题：预加载新卡片，加载完成后交叉渐变切换 */
const toggleCardTheme = () => {
  const nextTheme = cardTheme.value === 'dark' ? 'light' : 'dark'
  cardTheme.value = nextTheme
  const nextSrc = cardSrc.value
  if (!nextSrc) return
  const token = ++cardLoadToken
  cardError.value = false
  const img = new Image()
  img.onload = () => {
    if (token !== cardLoadToken) return
    displayedSrc.value = nextSrc
    displayedTheme.value = nextTheme
    cardLoaded.value = true
    loading.value = false
    cardError.value = false
  }
  img.onerror = () => {
    if (token !== cardLoadToken) return
    cardTheme.value = displayedTheme.value
    cardError.value = true
  }
  img.src = nextSrc
}

const resetState = () => {
  loadToken++
  cardLoadToken++
  payload.value = null
  loading.value = false
  cardError.value = false
  cardLoaded.value = false
  cardTheme.value = 'dark'
  displayedTheme.value = 'dark'
  displayedSrc.value = ''
}

const loadShareData = async () => {
  const name = props.sentence?.metadata?.name
  if (!name) return
  resetState()
  const token = loadToken
  loading.value = true
  const initialSrc = cardSrc.value
  if (initialSrc) {
    displayedSrc.value = initialSrc
  }
  try {
    const {data} = await sentenceShareConsoleApiClient.getShare(name)
    if (token !== loadToken) return
    payload.value = data
    if (cardLoaded.value) {
      loading.value = false
    }
  } catch (e) {
    console.error('获取分享数据失败', e)
    if (token === loadToken) {
      toast.error('获取分享数据失败')
      cardError.value = true
      loading.value = false
    }
  }
}

const handleCardLoaded = () => {
  cardLoaded.value = true
  loading.value = false
  cardError.value = false
}

const handleCardError = () => {
  cardLoaded.value = false
  cardError.value = true
  loading.value = false
}

const copyToClipboard = async (text: string): Promise<boolean> => {
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text)
      return true
    }
    throw new Error('clipboard api unavailable')
  } catch (e) {
    try {
      const ta = document.createElement('textarea')
      ta.value = text
      ta.style.position = 'fixed'
      ta.style.opacity = '0'
      document.body.appendChild(ta)
      ta.focus()
      ta.select()
      const ok = document.execCommand('copy')
      ta.remove()
      if (ok) return true
    } catch (e2) {
      /* 忽略降级失败 */
    }
    return false
  }
}

const handleCopyLink = async () => {
  if (!payload.value?.sharePath) {
    toast.warning('分享链接暂不可用')
    return
  }
  copying.value = true
  try {
    const link = window.location.origin + payload.value.sharePath
    const ok = await copyToClipboard(link)
    ok ? toast.success('分享链接已复制') : toast.error('复制失败，请手动复制')
  } finally {
    copying.value = false
  }
}

const handleCopyText = async () => {
  if (!payload.value) {
    toast.warning('分享内容暂不可用')
    return
  }
  copying.value = true
  try {
    let text = payload.value.content || ''
    if (payload.value.author) {
      text += ` —— ${payload.value.author}`
    }
    if (payload.value.source) {
      text += `《${payload.value.source}》`
    }
    const ok = await copyToClipboard(text)
    ok ? toast.success('句子内容已复制') : toast.error('复制失败，请手动复制')
  } finally {
    copying.value = false
  }
}

const handleDownloadCard = () => {
  if (!cardLoaded.value) {
    toast.warning('卡片尚未生成完成')
    return
  }
  try {
    /* SVG 绘制到 canvas 再导出 PNG，保证跨浏览器下载效果一致 */
    const img = document.querySelector('.share-card-preview') as HTMLImageElement | null
    if (!img) return
    const canvas = document.createElement('canvas')
    canvas.width = img.naturalWidth || 600
    canvas.height = img.naturalHeight || 800
    const ctx = canvas.getContext('2d')
    if (!ctx) return
    /* 背景色与当前展示的卡片主题一致，避免导出 PNG 出现黑色底板 */
    ctx.fillStyle = displayedTheme.value === 'dark' ? '#0a0606' : '#fdf8f7'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    ctx.drawImage(img, 0, 0, canvas.width, canvas.height)
    const a = document.createElement('a')
    a.download = `hitokoto-card-${props.sentence?.metadata?.name || 'share'}.png`
    a.href = canvas.toDataURL('image/png')
    a.click()
    toast.success('卡片已保存')
  } catch (e) {
    console.error('保存卡片失败', e)
    toast.error('图片生成失败，请稍后再试')
  }
}

watch(
  () => props.visible,
  (visible) => {
    if (visible) {
      loadShareData()
    } else {
      loadToken++
      resetState()
    }
  },
)
</script>

<style scoped>
.share-modal-body {
  padding: 4px 0;
}

.share-preview-wrap {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 200px;
  max-height: 46vh;
  overflow: hidden;
  border: 1px solid var(--ui-color-border);
  border-radius: 8px;
  /* 日间底色；夜间通过 ::before 叠加渐变并做透明度过渡，实现平滑变色 */
  background: linear-gradient(160deg, #fffaf8 0%, #f4ebe7 100%);
  margin-bottom: 16px;
  /* 内边距让卡片四周留白，上下边距均匀 */
  padding: 8px;
  transition: border-color 0.5s ease;
}

.share-preview-wrap::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(160deg, #1c1413 0%, #0a0606 100%);
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
}

.share-preview-wrap[data-theme='dark']::before {
  opacity: 1;
}

.share-preview-stage {
  position: relative;
  z-index: 1;
  display: grid;
  place-items: center;
  width: 100%;
}

.share-card-preview {
  grid-area: 1 / 1;
  display: block;
  max-width: 100%;
  max-height: calc(46vh - 16px);
  width: 100%;
  object-fit: contain;
}

/* 主题切换时新旧卡片交叉渐变，避免闪烁与跳动 */
.share-card-fade-enter-active,
.share-card-fade-leave-active {
  transition: opacity 0.5s ease, transform 0.5s ease;
}

.share-card-fade-enter-from,
.share-card-fade-leave-to {
  opacity: 0;
  transform: scale(0.985);
}

/* 卡片日间/夜间主题切换按钮：悬浮于预览右上角 */
.share-theme-toggle {
  position: absolute;
  top: 8px;
  right: 8px;
  z-index: 2;
}

.share-preview-status {
  grid-area: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 200px;
  width: 100%;
  color: var(--ui-color-foreground-secondary);
  font-size: 13px;
  border-radius: 6px;
  background: color-mix(in oklab, var(--ui-color-surface) 86%, transparent);
  backdrop-filter: blur(2px);
}

.share-status-fade-enter-active,
.share-status-fade-leave-active {
  transition: opacity 0.3s ease;
}

.share-status-fade-enter-from,
.share-status-fade-leave-to {
  opacity: 0;
}

.share-preview-status--error {
  color: var(--ui-color-danger);
}

.share-actions {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
