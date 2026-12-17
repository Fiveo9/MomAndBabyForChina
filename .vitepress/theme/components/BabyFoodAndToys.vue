<script setup>
const FEEDING_STAGES = [
  {
    badge: '阶段 1',
    age: '满6个月',
    sub: '初期 · 富铁泥糊（首添辅食）',
    foods: ['强化铁婴儿米粉', '红肉泥', '肝泥', '菜泥', '果泥', '蛋黄泥'],
    note: '喂养要点：满6月龄起优先引入富铁泥糊食物；1岁内不建议喝果汁或青菜水，直接吃泥糊营养密度更高。',
  },
  {
    badge: '阶段 2',
    age: '7~9个月',
    sub: '中期 · 末状半固体（练习咀嚼）',
    foods: ['稠粥', '烂面条', '碎菜', '肉末', '去刺鱼泥/鱼肉末', '豆腐', '全蛋', '软蒸手指条'],
    note: '喂养要点：鱼类务必彻底去刺；每次仅引入一种新食材，连续观察2~3天排查过敏反应。',
  },
  {
    badge: '阶段 3',
    age: '10~12个月',
    sub: '后期 · 碎块软食（过渡家庭饮食）',
    foods: ['软饭', '小馄饨/面条', '低钠馒头片/软面包', '碎菜块', '碎肉丁', '豆制品', '水果小块'],
    note: '安全底线：1岁以内全部辅食不加盐、不加糖、不喂蜂蜜（防肉毒杆菌中毒）；选购面食注意查看配料表钠含量。',
  },
]

const TOY_STAGES = [
  {
    age: '5个月起（通用安全）',
    sub: '口欲探索 · 安全第一',
    desc: '宝宝会抓起东西放进嘴里去感受材质与形状，因此玩具必须安全无毒、无小零件脱落风险、边缘圆滑，并让孩子远离所有潜在危险物品。',
  },
  {
    age: '5~6个月',
    sub: '抓握感知 · 轻巧可咬',
    desc: '选择适合抓握和啃咬的玩具，如硅胶牙胶、摇铃、曼哈顿球等，要求有丰富质感、材质柔软安全、重量轻巧，方便单手抓取。',
  },
  {
    age: '7~8个月',
    sub: '动作因果 · 敲摇拉摸',
    desc: '宝宝开始理解动作与声音、结果之间的因果关系，喜欢可以敲击发声、摇晃作响、可抽拉的玩具，也喜欢触摸不同纹理的布书和触觉球。',
  },
  {
    age: '9~12个月',
    sub: '精细操作 · 按钮归类',
    desc: '喜欢带按钮可按动的声光玩具、形状归类配对盒、叠叠乐和仿真玩具电话等，能充分锻炼拇食指对捏与手眼协调能力。',
  },
]
</script>

<template>
  <div class="mb-widget">
    <div class="dual-grid">
      <div>
        <h3 class="sub-heading">婴儿辅食添加程序表</h3>
        <div class="timeline-list">
          <div v-for="stage in FEEDING_STAGES" :key="stage.badge" class="timeline-card mb-print-avoid">
            <div class="timeline-head">
              <span class="stage-badge">{{ stage.badge }}</span>
              <strong class="stage-age">{{ stage.age }}</strong>
              <span class="stage-sub">{{ stage.sub }}</span>
            </div>
            <div class="food-chips">
              <span v-for="food in stage.foods" :key="food" class="food-chip">{{ food }}</span>
            </div>
            <div class="card-note">{{ stage.note }}</div>
          </div>
        </div>
      </div>

      <div>
        <h3 class="sub-heading">有助于拓展能力的玩具</h3>
        <div class="toy-list">
          <div v-for="toy in TOY_STAGES" :key="toy.age" class="toy-card mb-print-avoid">
            <div class="toy-head">
              <span class="toy-age">{{ toy.age }}</span>
              <span class="toy-sub">{{ toy.sub }}</span>
            </div>
            <p class="toy-desc">{{ toy.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dual-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 22px;
}

.sub-heading {
  margin: 0 0 12px !important;
  font-size: 16px;
  font-weight: 600;
  color: var(--mb-primary);
  display: flex;
  align-items: center;
  gap: 8px;
}

.timeline-list,
.toy-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.timeline-card {
  background: var(--mb-card-bg);
  border: 1px solid var(--vp-c-divider);
  border-left: 4px solid var(--mb-primary);
  border-radius: 10px;
  padding: 13px 15px;
}

.timeline-head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 9px;
  flex-wrap: wrap;
}

.stage-badge {
  background: var(--mb-primary);
  color: #ffffff;
  font-size: 11.5px;
  padding: 2px 8px;
  border-radius: 999px;
  font-weight: 600;
}

.stage-age {
  font-size: 15px;
  color: var(--vp-c-text-1);
}

.stage-sub {
  font-size: 12.5px;
  color: var(--vp-c-text-2);
}

.food-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-bottom: 9px;
}

.food-chip {
  background: var(--mb-chip-bg);
  border: 1px solid var(--vp-c-divider);
  padding: 3px 10px;
  border-radius: 6px;
  font-size: 13.2px;
  color: var(--vp-c-text-1);
}

.card-note {
  font-size: 12.5px;
  color: var(--vp-c-text-2);
  background: var(--mb-note-bg);
  padding: 7px 10px;
  border-radius: 6px;
  line-height: 1.55;
}

.toy-card {
  background: var(--mb-card-bg);
  border: 1px solid var(--vp-c-divider);
  border-left: 4px solid var(--mb-amber);
  border-radius: 10px;
  padding: 13px 15px;
}

.toy-head {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 6px;
  flex-wrap: wrap;
}

.toy-age {
  background: var(--mb-amber-bg);
  color: var(--mb-amber-text);
  font-weight: 700;
  font-size: 13px;
  padding: 2px 10px;
  border-radius: 6px;
}

.toy-sub {
  font-size: 12.5px;
  color: var(--vp-c-text-2);
  font-weight: 500;
}

.toy-desc {
  font-size: 13.8px;
  color: var(--vp-c-text-1);
  line-height: 1.6;
}
</style>
