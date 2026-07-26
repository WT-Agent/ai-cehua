<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">项目策划与活动方案实战模板库</h2>
        <p class="showcase-subtitle">精选品牌营销、新品发布与线下快闪展会，点击“一键套用”生成全案</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个策划方案模板</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次应用</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const emit = defineEmits<{
  (e: 'apply-template', payload: { prompt: string; planType?: string; industry?: string }): void;
}>();

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  planType?: string;
  industry?: string;
  usageCount: string;
}

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'cehua-1',
    tag: '快闪联名',
    title: '新茶饮品牌夏日跨界 IP 联名快闪策划',
    prompt: '策划一场新茶饮与知名动漫 IP 的夏日限时快闪店活动，包含限定周边打卡、社交媒体传播话题及核销转化路径。',
    planType: '品牌营销活动策划',
    industry: '消费零售与电商',
    usageCount: '58.9k'
  },
  {
    id: 'cehua-2',
    tag: '新品发布',
    title: '智能硬件旗舰新品全网发布与种草全案',
    prompt: '为一款智能降噪耳机编写新品上市全案，规划发布会直播节点、小红书/抖音 KOL 种草策略及预售膨胀裂变机制。',
    planType: '新品上市发布推广',
    industry: '互联网与科技',
    usageCount: '49.1k'
  },
  {
    id: 'cehua-3',
    tag: '电商大促',
    title: '快消品双11全渠道整合营销与私域裂变',
    prompt: '针对快消护肤品牌，策划双 11 期间线上电商直播间打法与微信私域“买一赠一”邀请好友拆盲盒裂变全案。',
    planType: '品牌营销活动策划',
    industry: '消费零售与电商',
    usageCount: '63.4k'
  },
  {
    id: 'cehua-4',
    tag: '线下展会',
    title: '国际车展新能源汽车互动展区全案',
    prompt: '在 A 级国际车展中为新能源汽车品牌搭建 500 平米互动体验展台，包含 AR 试驾区、现场打卡抽奖及线上下订转化。',
    planType: '线下展会与沙龙策划',
    industry: '互联网与科技',
    usageCount: '37.8k'
  },
  {
    id: 'cehua-5',
    tag: '餐饮庆典',
    title: '连锁餐饮十周年庆典全城霸王餐营销',
    prompt: '策划连锁火锅品牌 10 周年感恩回馈，设计“寻找全城幸运霸王餐”锦鲤抽取、线下门店排队互动与口碑爆单方案。',
    planType: '品牌营销活动策划',
    industry: '餐饮与大健康',
    usageCount: '42.6k'
  },
  {
    id: 'cehua-6',
    tag: '商业全案',
    title: '共享办公空间商业模式与运营招商策划',
    prompt: '为一线城市 3000 平米创客空间撰写商业策划书，包含客户定位、盈利模式（租金+企业服务+创投分成）及招商实施路径。',
    planType: '商业项目全案策划',
    industry: '教育与企业服务',
    usageCount: '31.5k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    planType: item.planType,
    industry: item.industry
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
