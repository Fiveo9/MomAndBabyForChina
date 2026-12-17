<script setup>
const TEETH_SLOTS = [
  { id: 'u-m2-l', stage: 5, jaw: 'upper', x: 22.8, y: 40.6, w: 10, h: 9, rx: 3.5, tf: 'rotate(-75.0 27.8 45.1)' },
  { id: 'l-m2-l', stage: 5, jaw: 'lower', x: 22.8, y: 84.4, w: 10, h: 9, rx: 3.5, tf: 'rotate(75.0 27.8 88.9)' },
  { id: 'u-m1-l', stage: 3, jaw: 'upper', x: 29.0, y: 29.5, w: 10, h: 9, rx: 3.5, tf: 'rotate(-58.3 34.0 34.0)' },
  { id: 'l-m1-l', stage: 3, jaw: 'lower', x: 29.0, y: 95.5, w: 10, h: 9, rx: 3.5, tf: 'rotate(58.3 34.0 100.0)' },
  { id: 'u-c-l', stage: 4, jaw: 'upper', x: 39.9, y: 20.1, w: 8.5, h: 9, rx: 4, tf: 'rotate(-41.7 44.1 24.6)' },
  { id: 'l-c-l', stage: 4, jaw: 'lower', x: 39.9, y: 104.9, w: 8.5, h: 9, rx: 4, tf: 'rotate(41.7 44.1 109.4)' },
  { id: 'u-i2-l', stage: 1, jaw: 'upper', x: 52.4, y: 13.2, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(-25.0 57.2 17.9)' },
  { id: 'l-i2-l', stage: 2, jaw: 'lower', x: 52.4, y: 111.3, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(25.0 57.2 116.1)' },
  { id: 'u-i1-l', stage: 1, jaw: 'upper', x: 67.4, y: 9.7, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(-8.3 72.2 14.4)' },
  { id: 'l-i1-l', stage: 0, jaw: 'lower', x: 67.4, y: 114.8, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(8.3 72.2 119.6)' },
  { id: 'u-i1-r', stage: 1, jaw: 'upper', x: 83.1, y: 9.7, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(8.3 87.8 14.4)' },
  { id: 'l-i1-r', stage: 0, jaw: 'lower', x: 83.1, y: 114.8, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(-8.3 87.8 119.6)' },
  { id: 'u-i2-r', stage: 1, jaw: 'upper', x: 98.1, y: 13.2, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(25.0 102.8 17.9)' },
  { id: 'l-i2-r', stage: 2, jaw: 'lower', x: 98.1, y: 111.3, w: 9.5, h: 9.5, rx: 2.8, tf: 'rotate(-25.0 102.8 116.1)' },
  { id: 'u-c-r', stage: 4, jaw: 'upper', x: 111.6, y: 20.1, w: 8.5, h: 9, rx: 4, tf: 'rotate(41.7 115.9 24.6)' },
  { id: 'l-c-r', stage: 4, jaw: 'lower', x: 111.6, y: 104.9, w: 8.5, h: 9, rx: 4, tf: 'rotate(-41.7 115.9 109.4)' },
  { id: 'u-m1-r', stage: 3, jaw: 'upper', x: 121.0, y: 29.5, w: 10, h: 9, rx: 3.5, tf: 'rotate(58.3 126.0 34.0)' },
  { id: 'l-m1-r', stage: 3, jaw: 'lower', x: 121.0, y: 95.5, w: 10, h: 9, rx: 3.5, tf: 'rotate(-58.3 126.0 100.0)' },
  { id: 'u-m2-r', stage: 5, jaw: 'upper', x: 127.2, y: 40.6, w: 10, h: 9, rx: 3.5, tf: 'rotate(75.0 132.2 45.1)' },
  { id: 'l-m2-r', stage: 5, jaw: 'lower', x: 127.2, y: 84.4, w: 10, h: 9, rx: 3.5, tf: 'rotate(-75.0 132.2 88.9)' },
]

const TEETHING_STAGES = [
  { index: 0, label: '6个月', desc: '下中切牙 2颗', total: '累计约 2 颗' },
  { index: 1, label: '9个月', desc: '上中切牙 + 上侧切牙 4颗', total: '累计约 6 颗' },
  { index: 2, label: '12个月', desc: '下侧切牙 2颗', total: '累计约 8 颗' },
  { index: 3, label: '18个月', desc: '上下第一乳磨牙 4颗', total: '累计约 12 颗' },
  { index: 4, label: '2岁', desc: '上下乳尖牙 4颗', total: '累计约 16 颗' },
  { index: 5, label: '2岁半', desc: '上下第二乳磨牙 4颗', total: '20 颗乳牙出齐' },
]

const SYMPTOMS = [
  {
    title: '1. 体温轻度波动',
    color: '#D67A9A',
    bgVar: 'var(--mb-sym-pink-bg)',
    desc: '部分宝宝出牙期可能有轻微体温升高，但通常低于38℃。出牙本身不会引起高烧，若体温≥38℃（尤其≥38.5℃）或伴随腹泻、精神萎靡，需及时排查感染并就医。',
  },
  {
    title: '2. 流涎',
    color: '#4E89AE',
    bgVar: 'var(--mb-sym-blue-bg)',
    desc: '牙齿刚萌出时会刺激牙龈神经，使唾液分泌增多，而宝宝尚不善于及时吞咽过多唾液，从而不自主流口水。注意及时用柔软棉巾蘸干并涂抹保湿霜，预防口水疹。',
  },
  {
    title: '3. 牙龈发痒',
    color: '#D4755B',
    bgVar: 'var(--mb-sym-coral-bg)',
    desc: '由于牙齿萌出时会顶向牙龈，宝宝常感到牙龈胀痒不适，因而喜欢啃咬手、玩具或硬物。可提供冷藏（非冷冻）的干净硅胶牙胶缓解不适。',
  },
  {
    title: '4. 哭闹',
    color: '#4A8B71',
    bgVar: 'var(--mb-sym-green-bg)',
    desc: '牙齿不仅白天长，夜间也会持续萌出；由于牙龈胀痒不适，宝宝晚上常烦躁哭闹、难以安睡，这些现象通常在牙齿破龈而出后逐渐缓解。',
  },
]

const getVisibleTeeth = (stageIndex) =>
  TEETH_SLOTS.filter((slot) => slot.stage <= stageIndex).map((slot) => {
    const isNew = slot.stage === stageIndex
    if (!isNew) {
      return {
        ...slot,
        fill: 'var(--mb-tooth-old-fill)',
        stroke: 'var(--mb-tooth-old-stroke)',
        strokeWidth: 1.1,
      }
    }
    return {
      ...slot,
      fill: slot.jaw === 'upper' ? 'var(--mb-tooth-upper-fill)' : 'var(--mb-tooth-lower-fill)',
      stroke: slot.jaw === 'upper' ? 'var(--mb-tooth-upper-stroke)' : 'var(--mb-tooth-lower-stroke)',
      strokeWidth: 1.2,
    }
  })
</script>

<template>
  <div class="mb-widget">
    <div class="teeth-legend">
      <span class="legend-item">
        <span class="legend-swatch swatch-upper" />本阶段新萌出（上颌）
      </span>
      <span class="legend-item">
        <span class="legend-swatch swatch-lower" />本阶段新萌出（下颌）
      </span>
      <span class="legend-item">
        <span class="legend-swatch swatch-old" />前期已萌出乳牙
      </span>
    </div>

    <div class="teeth-grid">
      <div v-for="stage in TEETHING_STAGES" :key="stage.label" class="teeth-card mb-print-avoid">
        <svg
          viewBox="0 0 160 134"
          class="teeth-svg"
          role="img"
          :aria-label="`${stage.label}出牙示意图`"
        >
          <path
            d="M 24 54 A 56 44 0 0 1 136 54"
            fill="none"
            stroke="var(--mb-gum)"
            stroke-width="2"
            stroke-linecap="round"
          />
          <path
            d="M 24 80 A 56 44 0 0 0 136 80"
            fill="none"
            stroke="var(--mb-gum)"
            stroke-width="2"
            stroke-linecap="round"
          />
          <rect
            v-for="tooth in getVisibleTeeth(stage.index)"
            :key="tooth.id"
            :x="tooth.x"
            :y="tooth.y"
            :width="tooth.w"
            :height="tooth.h"
            :rx="tooth.rx"
            :transform="tooth.tf"
            :fill="tooth.fill"
            :stroke="tooth.stroke"
            :stroke-width="tooth.strokeWidth"
          />
          <text
            x="80"
            y="71"
            text-anchor="middle"
            font-size="13"
            font-weight="700"
            fill="var(--vp-c-text-1)"
          >
            {{ stage.label }}
          </text>
        </svg>
        <div class="teeth-desc">{{ stage.desc }}</div>
        <div class="teeth-total">{{ stage.total }}</div>
      </div>
    </div>

    <div class="info-callout">
      <strong>儿保小贴士：</strong>宝宝第一颗乳牙在 <strong>4~10个月</strong> 间萌出均属正常，存在明显个体差异；若满 13 个月仍未萌出第一颗牙，建议带宝宝到儿保科或儿童口腔科评估。长出第一颗牙后即应开始早晚刷牙（使用米粒大小含氟牙膏）。
    </div>

    <h3 class="sub-heading">宝宝萌芽期常见的4种表现与护理</h3>
    <div class="symptoms-grid">
      <div
        v-for="item in SYMPTOMS"
        :key="item.title"
        class="symptom-card mb-print-avoid"
        :style="{ background: item.bgVar, borderLeft: `4px solid ${item.color}` }"
      >
        <h4 :style="{ color: item.color }">{{ item.title }}</h4>
        <p class="symptom-desc">{{ item.desc }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.teeth-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  font-size: 12.8px;
  color: var(--vp-c-text-2);
  margin-bottom: 14px;
  align-items: center;
}

.legend-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.legend-swatch {
  width: 13px;
  height: 13px;
  border-radius: 3px;
  display: inline-block;
}

.swatch-upper {
  background: var(--mb-tooth-upper-fill);
  border: 1px solid var(--mb-tooth-upper-stroke);
}

.swatch-lower {
  background: var(--mb-tooth-lower-fill);
  border: 1px solid var(--mb-tooth-lower-stroke);
}

.swatch-old {
  background: var(--mb-tooth-old-fill);
  border: 1px solid var(--mb-tooth-old-stroke);
}

.teeth-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 14px;
  margin-bottom: 16px;
}

.teeth-card {
  background: var(--mb-card-bg);
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  padding: 10px 10px 12px;
  text-align: center;
}

.teeth-svg {
  width: 100%;
  max-width: 150px;
  height: auto;
  margin: 0 auto 4px;
  display: block;
}

.teeth-desc {
  font-size: 12.8px;
  font-weight: 600;
  color: var(--vp-c-text-1);
  margin-bottom: 2px;
}

.teeth-total {
  font-size: 12px;
  color: var(--mb-primary);
  font-weight: 500;
}

.info-callout {
  background: var(--mb-primary-soft);
  border: 1px solid var(--vp-c-divider);
  border-left: 4px solid var(--mb-primary);
  border-radius: 9px;
  padding: 10px 14px;
  font-size: 13.2px;
  line-height: 1.6;
  color: var(--vp-c-text-1);
  margin-bottom: 20px;
}

.sub-heading {
  margin: 0 0 12px !important;
  font-size: 16px;
  font-weight: 600;
  color: var(--mb-primary);
}

.symptoms-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 14px;
}

.symptom-card {
  border-radius: 10px;
  padding: 14px 16px;
}

.symptom-card h4 {
  margin: 0 0 6px !important;
  font-size: 15px;
  font-weight: 600;
}

.symptom-desc {
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--vp-c-text-1);
}
</style>
