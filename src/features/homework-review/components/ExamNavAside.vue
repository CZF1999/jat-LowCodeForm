<!-- 题号导航：放在试卷上方，不参与 PDF 导出 -->
<script setup lang="ts">
import { computed } from 'vue'
import type { PaperDetail } from '../paperTypes'
import { resolveQuesType } from '../quesTypeMap'

const props = defineProps<{
  paper: PaperDetail
}>()

const groups = computed(() => props.paper.yjtxxx || [])

function handleItemBoxClick(tmid: number) {
  document.querySelector(`#box_${tmid}`)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<template>
  <aside class="exam-nav">
    <div v-for="(item, gIndex) in groups" :key="`nav_${item.tmlxdm}_${gIndex}`" class="nav-group">
      <div class="item-list">
        {{ resolveQuesType(item.tmlxdm).lxmc }}
        <span class="item-num">（每题{{ item.fs }}分，共{{ item.dgtmlxzf }}分）</span>
      </div>
      <div class="item-boxes">
        <button
          v-for="(tm, index) in item.tmxx"
          :key="tm.tmid"
          type="button"
          class="tm-box"
          :class="{ 'no-df': tm.df == null }"
          @click="handleItemBoxClick(tm.tmid)"
        >
          {{ index + 1 }}
        </button>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.exam-nav {
  /* position: sticky; */
  top: 0;
  z-index: 5;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
  align-items: flex-start;
  padding: 10px 12px;
  margin-bottom: 12px;
  background: #fff;
  border: 1px solid #a9adb5;
  border-radius: 4px;
  box-shadow: 0 1px 0 rgba(15, 23, 42, 0.04);
}

.nav-group {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px 8px;
  min-width: 0;
}

.item-list {
  font-size: 13px;
  color: #333;
  white-space: nowrap;
}

.item-num {
  font-size: 12px;
  color: #999;
}

.item-boxes {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
}

.tm-box {
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  margin: 2px;
  border-radius: 2px;
  background: rgba(13, 155, 126, 0.1);
  border: 1px solid #0d9b7e;
  color: #009865;
  font-size: 12px;
}

.tm-box.no-df {
  border-color: rgb(155, 13, 13);
}
</style>
