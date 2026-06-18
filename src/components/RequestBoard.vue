<script setup>
import { computed, ref } from 'vue'
import { CheckCircle2, CircleDollarSign, Copy, Search, Star, Trophy } from 'lucide-vue-next'
import { requestStatuses } from '../constants/serviceCatalog'
import BidForm from './BidForm.vue'
import ReviewForm from './ReviewForm.vue'

const props = defineProps({
  requests: {
    type: Array,
    required: true
  },
  providers: {
    type: Array,
    required: true
  },
  reviews: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['bid', 'accept-bid', 'complete', 'review'])

const searchText = ref('')
const statusFilter = ref('all')

const filteredRequests = computed(() => {
  const keyword = searchText.value.trim()
  return props.requests.filter((request) => {
    const matchedStatus = statusFilter.value === 'all' || request.status === statusFilter.value
    const matchedKeyword =
      !keyword ||
      [request.type, request.description, request.area, request.budget, request.ownerName].some((field) =>
        String(field || '').includes(keyword)
      )
    return matchedStatus && matchedKeyword
  })
})

function selectedBid(request) {
  return request.bids.find((bid) => bid.id === request.selectedBidId)
}

function hasReview(request, authorType, targetType) {
  return props.reviews.some(
    (review) => review.requestId === request.id && review.authorType === authorType && review.targetType === targetType
  )
}

const toastMessage = ref('')
const toastType = ref('success')
let toastTimer = null

function showToast(message, type = 'success') {
  toastMessage.value = message
  toastType.value = type
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 2400)
}

function buildShareText(request) {
  const lines = []
  lines.push(`【服务需求】${request.type}`)
  lines.push(`📍位置：${request.area}`)
  lines.push(`⏰期望时间：${request.expectedTime}`)
  lines.push(`💰预算：${request.budget}`)
  lines.push(`📝详情：${request.description}`)
  if (!['matched', 'completed'].includes(request.status)) {
    lines.push(`👤联系人：${request.ownerName}`)
    lines.push(`📞联系方式：${request.contact}`)
  } else {
    lines.push(`（该需求已${requestStatuses[request.status]}，联系方式已隐藏）`)
  }
  return lines.join('\n')
}

function copyRequest(request) {
  const text = buildShareText(request)
  const suffix = ['matched', 'completed'].includes(request.status) ? '（不含联系方式）' : ''

  const fallbackCopy = () => {
    try {
      const textarea = document.createElement('textarea')
      textarea.value = text
      textarea.style.position = 'fixed'
      textarea.style.left = '-9999px'
      textarea.style.top = '0'
      textarea.setAttribute('readonly', '')
      document.body.appendChild(textarea)
      textarea.focus()
      textarea.select()
      textarea.setSelectionRange(0, text.length)
      const ok = document.execCommand('copy')
      document.body.removeChild(textarea)
      if (ok) {
        showToast(`已复制到剪贴板${suffix}`)
      } else {
        showToast('复制失败，请手动复制', 'error')
      }
    } catch (e) {
      showToast('复制失败，请手动复制', 'error')
    }
  }

  if (navigator.clipboard && window.isSecureContext) {
    navigator.clipboard
      .writeText(text)
      .then(() => showToast(`已复制到剪贴板${suffix}`))
      .catch(() => fallbackCopy())
  } else {
    fallbackCopy()
  }
}
</script>

<template>
  <div class="board-column">
    <div class="board-tools">
      <label class="search-box">
        <Search :size="18" />
        <input v-model.trim="searchText" placeholder="搜索类型、小区、预算或描述" />
      </label>
      <select v-model="statusFilter">
        <option value="all">全部状态</option>
        <option v-for="(label, value) in requestStatuses" :key="value" :value="value">{{ label }}</option>
      </select>
    </div>

    <article v-for="request in filteredRequests" :key="request.id" class="request-card">
      <header>
        <div>
          <span class="type-badge">{{ request.type }}</span>
          <h3>{{ request.area }}</h3>
        </div>
        <div class="card-header-right">
          <span :class="['status-pill', request.status]">{{ requestStatuses[request.status] }}</span>
          <button
            class="copy-button compact"
            type="button"
            :title="['matched', 'completed'].includes(request.status) ? '复制需求信息（不含联系方式）' : '复制需求信息到剪贴板'"
            @click="copyRequest(request)"
          >
            <Copy :size="16" />
            复制
          </button>
        </div>
      </header>

      <p class="description">{{ request.description }}</p>

      <dl class="meta-grid">
        <div>
          <dt>期望时间</dt>
          <dd>{{ request.expectedTime }}</dd>
        </div>
        <div>
          <dt>预算</dt>
          <dd>{{ request.budget }}</dd>
        </div>
        <div>
          <dt>需求方</dt>
          <dd>{{ request.ownerName }}</dd>
        </div>
        <div>
          <dt>联系方式</dt>
          <dd>{{ request.contact }}</dd>
        </div>
      </dl>

      <BidForm
        v-if="!['matched', 'completed'].includes(request.status)"
        :providers="providers"
        :request-id="request.id"
        @submit="emit('bid', $event)"
      />

      <section class="bid-list">
        <div class="subheading">
          <CircleDollarSign :size="18" />
          <strong>报价列表</strong>
          <span>{{ request.bids.length }} 条</span>
        </div>

        <div v-if="!request.bids.length" class="empty-state">还没有服务者报价。</div>

        <article v-for="bid in request.bids" :key="bid.id" :class="['bid-item', { selected: bid.id === request.selectedBidId }]">
          <div>
            <strong>{{ bid.provider?.name || '未知服务者' }}</strong>
            <span>{{ bid.provider?.priceGuide }}</span>
          </div>
          <p>{{ bid.promise }}</p>
          <div class="bid-action-row">
            <b>{{ bid.amount }}</b>
            <button
              v-if="!request.selectedBidId"
              class="secondary-button compact"
              type="button"
              @click="emit('accept-bid', request.id, bid.id)"
            >
              <Trophy :size="16" />
              选 TA 成交
            </button>
          </div>
        </article>
      </section>

      <section v-if="request.selectedBidId" class="deal-panel">
        <div>
          <CheckCircle2 :size="20" />
          <span>已选择 {{ selectedBid(request)?.provider?.name }}，报价 {{ selectedBid(request)?.amount }}</span>
        </div>
        <button
          v-if="request.status === 'matched'"
          class="primary-button compact"
          type="button"
          @click="emit('complete', request.id)"
        >
          标记已完成
        </button>
      </section>

      <section v-if="request.status === 'completed' && selectedBid(request)" class="review-grid">
        <ReviewForm
          v-if="!hasReview(request, 'requester', 'provider')"
          title="需求方评价服务方"
          author-type="requester"
          target-type="provider"
          :request-id="request.id"
          :target-id="selectedBid(request).providerId"
          @submit="emit('review', $event)"
        />
        <ReviewForm
          v-if="!hasReview(request, 'provider', 'requester')"
          title="服务方反评需求方"
          author-type="provider"
          target-type="requester"
          :request-id="request.id"
          :target-id="request.id"
          @submit="emit('review', $event)"
        />
        <div v-if="hasReview(request, 'requester', 'provider') && hasReview(request, 'provider', 'requester')" class="review-done">
          <Star :size="18" />
          双方评价已完成
        </div>
      </section>
    </article>

    <div v-if="!filteredRequests.length" class="empty-state large">没有符合筛选条件的需求。</div>

    <transition name="toast-fade">
      <div v-if="toastMessage" :class="['toast', toastType]">{{ toastMessage }}</div>
    </transition>
  </div>
</template>
