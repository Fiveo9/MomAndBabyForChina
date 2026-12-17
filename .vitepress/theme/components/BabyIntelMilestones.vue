<script setup>
import { ref } from 'vue'

const activeGroup = ref('all')

const FILTER_OPTIONS = [
  { key: 'all', label: '全部月龄' },
  { key: '1-3', label: '1~3个月' },
  { key: '4-6', label: '4~6个月' },
  { key: '7-9', label: '7~9个月' },
  { key: '10-12', label: '10~12个月' },
]

const MILESTONES = [
  {
    group: '1-3',
    month: '1个月',
    gross: '拉着手腕可以坐起，头可竖直片刻（约2秒）',
    fine: '触碰手掌时，会紧握拳头（原始握持反射）',
    adaptive: '目光容易追随红球或亮灯等移动，喜欢看人脸，对声音有反应（变安静或惊跳）',
    language: '自己会发出细小的声音',
    social: '眼睛注视走动的人',
  },
  {
    group: '1-3',
    month: '2个月',
    gross: '俯卧时头部稍微抬起，拉着手腕可以坐起，头可竖直片刻（约5秒）',
    fine: '拨浪鼓在手中能留握片刻',
    adaptive: '喜欢看活动的物体和鲜艳的大玩具，开始注意物体，并对人说话做出反应',
    language: '能发出“啊”“哦”“喔”的声音',
    social: '逗引时有反应',
  },
  {
    group: '1-3',
    month: '3个月',
    gross: '俯卧时可抬头45°，抱直时头稳',
    fine: '两手可握在一起，拨浪鼓在手中握半分钟',
    adaptive: '能追踪移动物体转头（从一边转到另一边），开始寻找声源',
    language: '能笑出声',
    social: '模仿表情，见人会笑',
  },
  {
    group: '4-6',
    month: '4个月',
    gross: '俯卧时可抬头90°，扶腋可站片刻',
    fine: '能摇动并注视拨浪鼓',
    adaptive: '视线可跟随物体上下左右移动，会把玩具放入口中，能找到声源',
    language: '高声叫，咿呀作声',
    social: '能认出亲人',
  },
  {
    group: '4-6',
    month: '5个月',
    gross: '轻拉手腕即可坐起，扶坐或独坐时头身向前倾',
    fine: '能抓住近处玩具',
    adaptive: '手眼协调，能抓移动的玩具，会把头转向声源',
    language: '对人及物发声',
    social: '见食物兴奋',
  },
  {
    group: '4-6',
    month: '6个月',
    gross: '能仰卧翻身',
    fine: '会撕纸，能把积木移动位置',
    adaptive: '能拿住并玩弄玩具，会寻找失落的玩具，会躲猫猫',
    language: '听到有人叫自己的名字会转头',
    social: '会双手捧扶奶瓶，开始认生；在看护下可尝试抓握易溶手指食物',
  },
  {
    group: '7-9',
    month: '7个月',
    gross: '独坐自如',
    fine: '能用全掌或拇指与其余指耙抓小物体，两手各握一块积木并可倒手',
    adaptive: '换手拿积木，伸手够远处玩具',
    language: '发 da-da、ma-ma，无所指',
    social: '对镜子有游戏反应，能分辨出生熟人',
  },
  {
    group: '7-9',
    month: '8个月',
    gross: '双手扶物可站立',
    fine: '尝试用拇指、食指捏住小丸（直径约0.5厘米，仅限看护下观察，防误吞）；手中拿2块积木并能拿取第3块（边长约2厘米）',
    adaptive: '持续用手追逐玩具，有意识地摇铃',
    language: '模仿声音',
    social: '懂得大人的面部表情',
  },
  {
    group: '7-9',
    month: '9个月',
    gross: '会爬，拉其双手会走',
    fine: '能用拇指和食指较稳地捏住小丸（注意看护防误吞）',
    adaptive: '能从杯中取出积木（边长约2厘米），拿积木对敲',
    language: '会做“欢迎”“再见”的手势',
    social: '会表示“不要”',
  },
  {
    group: '10-12',
    month: '10个月',
    gross: '会拉住栏杆站起身，扶住栏杆可以走',
    fine: '拇指、食指对捏动作娴熟',
    adaptive: '能拿掉扣住积木的杯子并玩积木，找盒内的东西',
    language: '模仿发语声',
    social: '见到常见物品会有表示',
  },
  {
    group: '10-12',
    month: '11个月',
    gross: '能扶物蹲下取物，独站片刻',
    fine: '能打开包积木的纸',
    adaptive: '能把积木放入杯中，模仿推玩具小车',
    language: '有意识地发一个字音',
    social: '懂得“不”的含义，模仿拍娃娃',
  },
  {
    group: '10-12',
    month: '12个月',
    gross: '独自站立稳，牵其一只手可以走',
    fine: '能把小丸投入小瓶，能握蜡笔涂画',
    adaptive: '能盖瓶盖',
    language: '叫爸妈，指物称呼，向其要东西知道给',
    social: '穿衣能配合',
  },
]
</script>

<template>
  <div class="mb-widget">
    <div class="mb-toolbar mb-no-print">
      <span class="mb-toolbar-desc">涵盖大动作、精细动作、适应能力、语言与社交行为五大维度，可按月龄阶段筛选</span>
      <div class="filter-bar" role="group" aria-label="月龄筛选">
        <button
          v-for="opt in FILTER_OPTIONS"
          :key="opt.key"
          type="button"
          class="pill-btn"
          :class="{ active: activeGroup === opt.key }"
          @click="activeGroup = opt.key"
        >
          {{ opt.label }}
        </button>
      </div>
    </div>

    <div class="table-wrap">
      <table class="intel-table">
        <thead>
          <tr>
            <th>月龄</th>
            <th>大动作</th>
            <th>精细动作</th>
            <th>适应能力</th>
            <th>语言</th>
            <th>社交行为</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="row in MILESTONES"
            :key="row.month"
            class="mb-print-show-row"
            :class="{ 'is-hidden': activeGroup !== 'all' && row.group !== activeGroup }"
          >
            <td class="col-month">{{ row.month }}</td>
            <td>{{ row.gross }}</td>
            <td>{{ row.fine }}</td>
            <td>{{ row.adaptive }}</td>
            <td>{{ row.language }}</td>
            <td>{{ row.social }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.mb-toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 10px 14px;
  margin-bottom: 14px;
}

.mb-toolbar-desc {
  font-size: 13px;
  color: var(--vp-c-text-2);
}

.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}

.pill-btn {
  background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2);
  padding: 5px 12px;
  border-radius: 999px;
  font-size: 12.5px;
  cursor: pointer;
  transition: all 0.16s ease;
}

.pill-btn:hover {
  border-color: var(--mb-primary);
  color: var(--mb-primary);
}

.pill-btn.active {
  background: var(--mb-primary);
  border-color: var(--mb-primary);
  color: #ffffff;
  font-weight: 600;
}

.table-wrap {
  overflow-x: auto;
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
}

.intel-table {
  font-size: 13.8px;
  min-width: 640px;
}

.intel-table th,
.intel-table td {
  padding: 10px 12px;
  border-bottom: 1px solid var(--vp-c-divider);
  text-align: left;
  vertical-align: top;
  line-height: 1.55;
}

.intel-table tbody tr:last-child td {
  border-bottom: none;
}

.intel-table thead th {
  background: var(--mb-note-bg);
  color: var(--vp-c-text-1);
  font-weight: 600;
  white-space: nowrap;
  border-bottom: 2px solid var(--vp-c-divider);
}

.intel-table tbody tr:nth-child(even) {
  background: var(--mb-card-bg);
}

.intel-table tbody tr:hover {
  background: var(--mb-primary-soft);
}

.col-month {
  font-weight: 700;
  color: var(--mb-primary);
  white-space: nowrap;
  width: 78px;
}

.is-hidden {
  display: none;
}
</style>
