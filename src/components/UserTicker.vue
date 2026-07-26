<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[策划生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  { text: '用户 137****9021 完成了新茶饮品牌夏日跨界联名快闪活动策划' },
  { text: '用户 176****3819 完成了智能硬件新品全网上市发布与种草全案' },
  { text: '用户 188****1029 完成了快消品双11线上整合营销与裂变玩法设计' },
  { text: '用户 132****6671 完成了新能源车展线下互动体验展台全案' },
  { text: '用户 155****4928 完成了连锁餐饮品牌十周年庆典活动策划' },
]);
</script>
