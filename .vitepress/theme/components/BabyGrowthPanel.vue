<script setup>
import { computed, ref } from 'vue'

const gender = ref('all')

const GENDER_OPTIONS = [
  { key: 'all', label: '全部显示' },
  { key: 'boy', label: '仅看男宝' },
  { key: 'girl', label: '仅看女宝' },
]

const GROWTH_DATA = [
  { label: '初出生', boyW: [2.5, 4.4], girlW: [2.4, 4.2], boyH: [46.1, 53.7], girlH: [45.4, 52.9] },
  { label: '1个月', boyW: [3.4, 5.8], girlW: [3.2, 5.5], boyH: [50.8, 58.6], girlH: [49.8, 57.6] },
  { label: '2个月', boyW: [4.3, 7.1], girlW: [3.9, 6.6], boyH: [54.4, 62.4], girlH: [53.0, 61.1] },
  { label: '3个月', boyW: [5.0, 8.0], girlW: [4.5, 7.5], boyH: [57.3, 65.5], girlH: [55.6, 64.0] },
  { label: '4个月', boyW: [5.6, 8.7], girlW: [5.0, 8.2], boyH: [59.7, 68.0], girlH: [57.8, 66.4] },
  { label: '5个月', boyW: [6.0, 9.3], girlW: [5.4, 8.8], boyH: [61.7, 70.1], girlH: [59.6, 68.5] },
  { label: '6个月', boyW: [6.4, 9.8], girlW: [5.7, 9.3], boyH: [63.3, 71.9], girlH: [61.2, 70.3] },
  { label: '7个月', boyW: [6.7, 10.3], girlW: [6.0, 9.8], boyH: [64.8, 73.5], girlH: [62.7, 71.9] },
  { label: '8个月', boyW: [6.9, 10.7], girlW: [6.3, 10.2], boyH: [66.2, 75.0], girlH: [64.0, 73.5] },
  { label: '9个月', boyW: [7.1, 11.0], girlW: [6.5, 10.5], boyH: [67.5, 76.5], girlH: [65.3, 75.0] },
  { label: '10个月', boyW: [7.4, 11.4], girlW: [6.7, 10.9], boyH: [68.7, 77.9], girlH: [66.5, 76.4] },
  { label: '11个月', boyW: [7.6, 11.7], girlW: [6.9, 11.2], boyH: [69.9, 79.2], girlH: [67.7, 77.8] },
  { label: '12个月', boyW: [7.7, 12.0], girlW: [7.0, 11.5], boyH: [71.0, 80.5], girlH: [68.9, 79.2] },
]

const X_TICKS = [
  { index: 0, label: '出生' },
  { index: 2, label: '2月' },
  { index: 4, label: '4月' },
  { index: 6, label: '6月' },
  { index: 8, label: '8月' },
  { index: 10, label: '10月' },
  { index: 12, label: '12月' },
]

const xPos = (index) => (42 + (index / 12) * 460).toFixed(1)

const formatRange = ([min, max]) => `${min.toFixed(1)}-${max.toFixed(1)}`

const buildSeries = (key, unit, yFn) => {
  const upper = GROWTH_DATA.map((d, i) => `${xPos(i)},${yFn(d[key][1]).toFixed(1)}`)
  const lower = [...GROWTH_DATA]
    .reverse()
    .map((d, revIdx) => {
      const i = GROWTH_DATA.length - 1 - revIdx
      return `${xPos(i)},${yFn(d[key][0]).toFixed(1)}`
    })

  const points = GROWTH_DATA.map((d, i) => {
    const [min, max] = d[key]
    const mid = (min + max) / 2
    return {
      cx: xPos(i),
      cy: yFn(mid).toFixed(1),
      label: d.label,
      rangeText: `${formatRange(d[key])} ${unit}`,
      midText: `${mid.toFixed(1)} ${unit}`,
    }
  })

  return {
    polygon: [...upper, ...lower].join(' '),
    polyline: points.map((p) => `${p.cx},${p.cy}`).join(' '),
    points,
  }
}

const CHART_CONFIGS = [
  {
    id: 'weight',
    title: '0~12个月体重发育参考区间（kg）',
    ariaLabel: '0~12个月体重发育参考区间折线图',
    unit: 'kg',
    yTicks: [2, 4, 6, 8, 10, 12],
    yFn: (v) => 185 - (v - 2) * 15.36,
    boyKey: 'boyW',
    girlKey: 'girlW',
  },
  {
    id: 'height',
    title: '0~12个月身长发育参考区间（cm）',
    ariaLabel: '0~12个月身长发育参考区间折线图',
    unit: 'cm',
    yTicks: [45, 55, 65, 75, 80],
    yFn: (v) => 180.8 - (v - 45) * 4.2257,
    boyKey: 'boyH',
    girlKey: 'girlH',
  },
]

const charts = computed(() =>
  CHART_CONFIGS.map((cfg) => ({
    ...cfg,
    yLines: cfg.yTicks.map((val) => {
      const y = cfg.yFn(val)
      return { val, y: y.toFixed(1), textY: (y + 3.5).toFixed(1) }
    }),
    boy: buildSeries(cfg.boyKey, cfg.unit, cfg.yFn),
    girl: buildSeries(cfg.girlKey, cfg.unit, cfg.yFn),
  })),
)

const groupColSpan = computed(() => (gender.value === 'all' ? 2 : 1))
</script>

<template>
  <div
    class="mb-widget growth-scope"
    :class="{ 'only-boy': gender === 'boy', 'only-girl': gender === 'girl' }"
  >
    <div class="mb-toolbar mb-no-print">
      <span class="mb-toolbar-desc">体重（kg）与身长（cm，2岁以下为卧位测量）月龄参考区间，支持按性别联动筛选</span>
      <div class="filter-bar" role="group" aria-label="性别筛选">
        <button
          v-for="opt in GENDER_OPTIONS"
          :key="opt.key"
          type="button"
          class="pill-btn"
          :class="{ active: gender === opt.key }"
          @click="gender = opt.key"
        >
          {{ opt.label }}
        </button>
      </div>
    </div>

    <div class="charts-grid">
      <div v-for="chart in charts" :key="chart.id" class="chart-box mb-print-avoid">
        <div class="chart-header">
          <span class="chart-title">{{ chart.title }}</span>
          <div class="chart-legend">
            <span class="legend-boy mb-print-show-svg">
              <i class="swatch-line swatch-boy" />男宝区间/中位
            </span>
            <span class="legend-girl mb-print-show-svg">
              <i class="swatch-line swatch-girl" />女宝区间/中位
            </span>
          </div>
        </div>

        <svg viewBox="0 0 520 215" class="growth-svg" role="img" :aria-label="chart.ariaLabel">
          <template v-for="line in chart.yLines" :key="line.val">
            <line
              x1="42"
              :y1="line.y"
              x2="502"
              :y2="line.y"
              stroke="var(--mb-grid)"
              stroke-dasharray="3,3"
              stroke-width="1"
            />
            <text
              x="34"
              :y="line.textY"
              text-anchor="end"
              font-size="10.5"
              fill="var(--vp-c-text-2)"
            >
              {{ line.val }}
            </text>
          </template>

          <g class="series-boy mb-print-show-svg">
            <polygon :points="chart.boy.polygon" fill="var(--mb-boy-line)" fill-opacity="0.17" />
            <polyline
              :points="chart.boy.polyline"
              fill="none"
              stroke="var(--mb-boy-line)"
              stroke-width="2.3"
              stroke-linecap="round"
            />
            <circle
              v-for="pt in chart.boy.points"
              :key="`b-${pt.label}`"
              :cx="pt.cx"
              :cy="pt.cy"
              r="2.7"
              fill="var(--mb-boy-line)"
            >
              <title>{{ `男宝 ${pt.label}：区间 ${pt.rangeText}（中位约 ${pt.midText}）` }}</title>
            </circle>
          </g>

          <g class="series-girl mb-print-show-svg">
            <polygon :points="chart.girl.polygon" fill="var(--mb-girl-line)" fill-opacity="0.17" />
            <polyline
              :points="chart.girl.polyline"
              fill="none"
              stroke="var(--mb-girl-line)"
              stroke-width="2.3"
              stroke-linecap="round"
              stroke-dasharray="5,3"
            />
            <circle
              v-for="pt in chart.girl.points"
              :key="`g-${pt.label}`"
              :cx="pt.cx"
              :cy="pt.cy"
              r="2.7"
              fill="var(--mb-girl-line)"
            >
              <title>{{ `女宝 ${pt.label}：区间 ${pt.rangeText}（中位约 ${pt.midText}）` }}</title>
            </circle>
          </g>

          <text
            v-for="tick in X_TICKS"
            :key="tick.label"
            :x="xPos(tick.index)"
            y="205"
            text-anchor="middle"
            font-size="10.5"
            fill="var(--vp-c-text-2)"
          >
            {{ tick.label }}
          </text>
        </svg>
      </div>
    </div>

    <div class="table-wrap">
      <table class="growth-table">
        <thead>
          <tr>
            <th rowspan="2">宝宝月龄</th>
            <th :colspan="groupColSpan" class="th-weight">体重（千克）</th>
            <th :colspan="groupColSpan" class="th-height">身长（厘米）</th>
          </tr>
          <tr>
            <th class="th-boy th-weight mb-print-show-cell">男宝</th>
            <th class="th-girl th-weight mb-print-show-cell">女宝</th>
            <th class="th-boy th-height mb-print-show-cell">男宝</th>
            <th class="th-girl th-height mb-print-show-cell">女宝</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in GROWTH_DATA" :key="row.label">
            <td class="col-month">{{ row.label }}</td>
            <td class="col-boy mb-print-show-cell">{{ formatRange(row.boyW) }}</td>
            <td class="col-girl mb-print-show-cell">{{ formatRange(row.girlW) }}</td>
            <td class="col-boy mb-print-show-cell">{{ formatRange(row.boyH) }}</td>
            <td class="col-girl mb-print-show-cell">{{ formatRange(row.girlH) }}</td>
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

.charts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 14px;
  margin-bottom: 16px;
}

.chart-box {
  background: var(--mb-card-bg);
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  padding: 12px 14px 8px;
}

.chart-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
}

.chart-title {
  font-size: 13.5px;
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.chart-legend {
  display: flex;
  gap: 12px;
  font-size: 11.8px;
  color: var(--vp-c-text-2);
}

.chart-legend span {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.swatch-line {
  width: 14px;
  height: 3px;
  border-radius: 2px;
  display: inline-block;
}

.swatch-boy {
  background: var(--mb-boy-line);
}

.swatch-girl {
  background: var(--mb-girl-line);
}

.growth-svg {
  width: 100%;
  height: auto;
  display: block;
}

.table-wrap {
  overflow-x: auto;
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
}

.growth-table {
  font-size: 13.8px;
  min-width: 520px;
}

.growth-table th,
.growth-table td {
  padding: 9px 12px;
  border-bottom: 1px solid var(--vp-c-divider);
  text-align: center;
  vertical-align: middle;
}

.growth-table tbody tr:last-child td {
  border-bottom: none;
}

.growth-table thead th {
  background: var(--mb-note-bg);
  color: var(--vp-c-text-1);
  font-weight: 600;
  white-space: nowrap;
  border-bottom: 1px solid var(--vp-c-divider);
}

.growth-table tbody tr:nth-child(even) {
  background: var(--mb-card-bg);
}

.growth-table tbody tr:hover {
  background: var(--mb-primary-soft);
}

.growth-table .col-month {
  font-weight: 700;
  color: var(--mb-primary);
  white-space: nowrap;
  text-align: left;
  width: 82px;
}

.th-weight {
  background: var(--mb-boy-bg) !important;
  color: var(--mb-boy-head) !important;
}

.th-height {
  background: var(--mb-girl-bg) !important;
  color: var(--mb-girl-head) !important;
}

.col-boy {
  color: var(--mb-boy);
  font-variant-numeric: tabular-nums;
}

.col-girl {
  color: var(--mb-girl);
  font-variant-numeric: tabular-nums;
}

.growth-scope.only-boy .col-girl,
.growth-scope.only-boy .th-girl,
.growth-scope.only-boy .series-girl,
.growth-scope.only-boy .legend-girl {
  display: none;
}

.growth-scope.only-girl .col-boy,
.growth-scope.only-girl .th-boy,
.growth-scope.only-girl .series-boy,
.growth-scope.only-girl .legend-boy {
  display: none;
}
</style>
