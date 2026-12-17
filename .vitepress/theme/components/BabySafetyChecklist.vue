<script setup>
import { computed, onMounted, ref } from 'vue'

const STORAGE_KEY = 'baby_growth_safety_checklist'
const LEGACY_KEYS = ['baby_safety_checklist_v2', 'baby_safety_checklist_v1']

const SAFETY_ZONES = [
  {
    key: 'med',
    title: '药物与细小异物',
    color: '#4E89AE',
    items: [
      { id: 'safe_med_1', text: '家里的药品应放在孩子打不开的高处柜子里，最好加锁存放。' },
      { id: 'safe_med_2', text: '保护好药品和化学品容器上原有的标签，切勿将有毒物质装在果汁瓶等食品饮料瓶中。' },
      { id: 'safe_med_3', text: '不要随处乱放别针、纽扣、硬币及纽扣电池等细小物品，防止孩子误吞造成窒息或消化道灼伤。' },
    ],
  },
  {
    key: 'fire',
    title: '火与电源',
    color: '#C96A7B',
    items: [
      { id: 'safe_fire_4', text: '在有明火或高温热源的地方一定要安装安全防护栏。' },
      { id: 'safe_fire_5', text: '定期检查电线完好性，不要扭结或重压电线，防止外皮破损引发漏电。' },
      { id: 'safe_fire_6', text: '所有的电源插座都要安装安全保护盖，或更换为自带安全保护门的插座。' },
    ],
  },
  {
    key: 'bath',
    title: '卫生间',
    color: '#5E9270',
    items: [
      { id: 'safe_bath_7', text: '把药物、剪刀、剃须刀片等锐利或危险物品放在孩子够不到的高处。' },
      { id: 'safe_bath_8', text: '不要随处乱放香水、精油和化妆品。' },
      { id: 'safe_bath_9', text: '随时盖好马桶盖，必要时加装马桶安全锁。' },
      { id: 'safe_bath_10', text: '卫生间及家中所有窗户都要安装防护栏杆或安全限位锁。' },
      { id: 'safe_bath_11', text: '严禁让孩子独自待在浴盆或盛水容器中，哪怕只有几秒钟。' },
      { id: 'safe_bath_12', text: '电加热器或暖风机应安装在孩子够不到且远离水源的墙面上。' },
      { id: 'safe_bath_13', text: '把洁厕剂、漂白粉、洗衣凝珠和消毒剂全部锁在柜子里。' },
    ],
  },
  {
    key: 'kitchen',
    title: '厨房',
    color: '#D48155',
    items: [
      { id: 'safe_kitchen_14', text: '厨房地板必须防滑，并及时擦干地面水渍和油渍。' },
      { id: 'safe_kitchen_15', text: '餐柜、置物架等家具一定要结实并做防倾倒墙面固定，防止孩子攀爬弄翻。' },
      { id: 'safe_kitchen_16', text: '关好所有抽屉和低柜，并加装儿童安全锁。' },
      { id: 'safe_kitchen_17', text: '保持桌面及操作台面清洁，及时清理碎屑及小物件。' },
      { id: 'safe_kitchen_18', text: '烹饪时锅柄一律朝向灶台内侧，防止孩子伸手抓拉烫伤。' },
      { id: 'safe_kitchen_19', text: '不要使用垂坠式台布，会爬或学步的孩子容易拉扯台布将滚烫餐具拉下。' },
      { id: 'safe_kitchen_20', text: '做饭时不要让孩子在灶台边玩耍，可让其待在视线可及且安全距离外的地方。' },
      { id: 'safe_kitchen_21', text: '孩子手指极易被门缝夹伤，应及时修好松动的门并加装防夹手门挡。' },
      { id: 'safe_kitchen_22', text: '将塑料袋、保鲜膜收在孩子拿不到的地方，严防套头窒息。' },
    ],
  },
  {
    key: 'living',
    title: '起居室',
    color: '#6D9B6E',
    items: [
      { id: 'safe_living_23', text: '沿墙角整齐固定电线并加装理线槽，避免孩子绊倒或拉扯。' },
      { id: 'safe_living_24', text: '拔掉不用的小电器电源插头。' },
      { id: 'safe_living_25', text: '不要在茶几或桌子边缘放置危险品、热饮或重物。' },
      { id: 'safe_living_26', text: '墙上搁板与壁挂架必须牢固固定，且高度确保孩子碰不到。' },
      { id: 'safe_living_27', text: '把玻璃杯、花瓶等易碎物品移至高处，避免孩子接触。' },
      { id: 'safe_living_28', text: '玻璃门窗应采用钢化/安全玻璃或加贴防爆膜，防止孩子撞击时玻璃碎裂伤人。' },
      { id: 'safe_living_29', text: '不要把热水壶、滚烫茶水或含酒精饮料放在孩子能够到的地方。' },
      { id: 'safe_living_30', text: '打火机、火柴等引火物必须妥善收好，切勿随意放置。' },
    ],
  },
  {
    key: 'bedroom',
    title: '卧室',
    color: '#B59A4B',
    items: [
      { id: 'safe_bedroom_31', text: '所有抽屉与柜门安装儿童安全锁；窗前切勿摆放床、沙发或矮柜，防止孩子踩踏翻窗。' },
      { id: 'safe_bedroom_32', text: '家具边角优先选圆角，直角家具应加装软质防撞护角。' },
      { id: 'safe_bedroom_33', text: '把孩子的常用玩具放在低矮收纳架上，方便自主拿取，减少攀爬登高的冲动。' },
      { id: 'safe_bedroom_34', text: '切勿在孩子床边使用电热器或小太阳，防止衣物、被褥搭落引发火灾或烫伤。' },
      { id: 'safe_bedroom_35', text: '复式或楼上卧室的楼梯上下口均应安装儿童安全护栏门。' },
      { id: 'safe_bedroom_36', text: '优先使用壁灯或吸顶灯，减少落地灯、拖线板及明线的使用。' },
    ],
  },
  {
    key: 'yard',
    title: '院子',
    color: '#5D8FA8',
    items: [
      { id: 'safe_yard_37', text: '水桶、水盆等盛水容器务必倒空或加盖，婴幼儿在仅5厘米深的水中就有溺亡风险。' },
      { id: 'safe_yard_38', text: '及时清理宠物及动物粪便，防止孩子捡拾引起寄生虫或细菌感染。' },
      { id: 'safe_yard_39', text: '晾衣绳高度应远高于孩子身高，且避免松弛下垂造成缠绕勒颈风险。' },
      { id: 'safe_yard_40', text: '妥善收纳垃圾袋，防止孩子钻入或套头引起窒息。' },
      { id: 'safe_yard_41', text: '定期检查院内秋千、滑梯、爬架的螺丝紧固度与结构安全性。' },
    ],
  },
]

const checkedMap = ref({})

const allItemIds = SAFETY_ZONES.flatMap((zone) => zone.items.map((item) => item.id))
const totalCount = allItemIds.length

const doneCount = computed(() =>
  allItemIds.reduce((sum, id) => sum + (checkedMap.value[id] ? 1 : 0), 0),
)

const progressPct = computed(() =>
  totalCount ? Math.round((doneCount.value / totalCount) * 100) : 0,
)

const getZoneDoneCount = (zone) =>
  zone.items.reduce((sum, item) => sum + (checkedMap.value[item.id] ? 1 : 0), 0)

const persistChecks = (nextMap) => {
  try {
    const payload = {}
    for (const id of allItemIds) {
      if (nextMap[id]) payload[id] = true
    }
    window.localStorage.setItem(STORAGE_KEY, JSON.stringify(payload))
  } catch {
    // Ignore storage quota / privacy mode errors
  }
}

const toggleItem = (id, checked) => {
  const nextMap = { ...checkedMap.value }
  if (checked) {
    nextMap[id] = true
  } else {
    delete nextMap[id]
  }
  checkedMap.value = nextMap
  persistChecks(nextMap)
}

const resetAll = () => {
  checkedMap.value = {}
  persistChecks({})
}

onMounted(() => {
  try {
    let raw = window.localStorage.getItem(STORAGE_KEY)
    if (!raw) {
      for (const legacyKey of LEGACY_KEYS) {
        raw = window.localStorage.getItem(legacyKey)
        if (raw) break
      }
    }
    if (!raw) return
    const parsed = JSON.parse(raw)
    if (!parsed || typeof parsed !== 'object') return
    const hydrated = {}
    for (const id of allItemIds) {
      if (parsed[id]) hydrated[id] = true
    }
    checkedMap.value = hydrated
  } catch {
    // Ignore malformed localStorage entries
  }
})
</script>

<template>
  <div class="mb-widget">
    <div class="safety-toolbar mb-no-print">
      <div class="progress-wrap">
        <div class="progress-label">
          <span>居家安全排查进度</span>
          <span>{{ doneCount }} / {{ totalCount }}（{{ progressPct }}%）</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" :style="{ width: `${progressPct}%` }" />
        </div>
      </div>
      <button class="btn-subtle" type="button" @click="resetAll">重置全部勾选</button>
    </div>

    <div class="safety-grid">
      <div v-for="zone in SAFETY_ZONES" :key="zone.key" class="safety-zone mb-print-avoid">
        <div class="zone-header" :style="{ borderTop: `4px solid ${zone.color}` }">
          <div class="zone-title">
            <span class="zone-dot" :style="{ background: zone.color }" />
            <h3>{{ zone.title }}</h3>
          </div>
          <span class="zone-count">{{ getZoneDoneCount(zone) }} / {{ zone.items.length }}</span>
        </div>
        <ul class="check-list">
          <li v-for="item in zone.items" :key="item.id" class="check-item">
            <label :for="item.id">
              <input
                :id="item.id"
                type="checkbox"
                class="safety-cb"
                :checked="Boolean(checkedMap[item.id])"
                @change="toggleItem(item.id, $event.target.checked)"
              >
              <span class="check-text">{{ item.text }}</span>
            </label>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.safety-toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  padding: 12px 16px;
  margin-bottom: 16px;
}

.progress-wrap {
  flex: 1;
  min-width: 220px;
}

.progress-label {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  font-weight: 600;
  color: var(--vp-c-text-1);
  margin-bottom: 6px;
}

.progress-track {
  height: 8px;
  background: var(--vp-c-divider);
  border-radius: 999px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--mb-primary), #6fa393);
  border-radius: 999px;
  transition: width 0.25s ease;
}

.btn-subtle {
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2);
  padding: 6px 12px;
  border-radius: 8px;
  font-size: 12.5px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-subtle:hover {
  border-color: var(--mb-accent);
  color: var(--mb-accent);
}

.safety-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 16px;
}

.safety-zone {
  background: var(--mb-card-bg);
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.zone-header {
  background: var(--vp-c-bg);
  padding: 12px 16px;
  border-bottom: 1px solid var(--vp-c-divider);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.zone-title {
  display: flex;
  align-items: center;
  gap: 8px;
}

.zone-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.zone-header h3 {
  font-size: 15.5px;
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.zone-count {
  font-size: 12px;
  font-weight: 600;
  color: var(--vp-c-text-2);
  background: var(--vp-c-bg-soft);
  padding: 2px 8px;
  border-radius: 999px;
  font-variant-numeric: tabular-nums;
}

.check-list {
  padding: 10px 14px 14px !important;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.check-item label {
  display: flex;
  align-items: flex-start;
  gap: 9px;
  cursor: pointer;
  font-size: 13.6px;
  line-height: 1.55;
  padding: 3px 4px;
  border-radius: 6px;
  color: var(--vp-c-text-1);
  transition: background-color 0.15s ease;
}

.check-item label:hover {
  background: var(--mb-primary-soft);
}

.safety-cb {
  margin-top: 4px;
  accent-color: var(--mb-primary);
  width: 15px;
  height: 15px;
  flex-shrink: 0;
  cursor: pointer;
}

.safety-cb:checked + .check-text {
  text-decoration: line-through;
  color: var(--vp-c-text-3);
}
</style>
