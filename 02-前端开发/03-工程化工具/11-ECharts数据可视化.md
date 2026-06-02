# ECharts数据可视化

> **ECharts数据可视化**：Apache 基金会最流行的前端数据可视化库，百度开源，SVG/Canvas 双渲染

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Apache ECharts](https://echarts.apache.org/)

---

## 一、ECharts是什么

### 1.1 定义
Apache ECharts 是由百度开源、现由 Apache 基金会维护的前端数据可视化库，是业界最流行的图表库之一。ECharts 5.6+ 支持 SVG/Canvas 双渲染引擎，提供 30+ 图表类型、丰富的交互能力和高性能的大数据渲染，广泛应用于数据分析、商业智能和监控大屏等场景。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 丰富图表 | 30+ 图表类型：折线、柱状、饼图、散点、地图、3D 等 |
| 双渲染引擎 | SVG（矢量清晰）和 Canvas（大数据高性能）可切换 |
| 交互丰富 | 内置缩放、拖拽、联动、数据区域选择等交互 |
| 大数据渲染 | Canvas 模式支持百万级数据点流畅渲染 |
| 主题系统 | 内置主题 + 自定义主题，一键切换视觉风格 |
| 数据集 | dataset 统一管理数据，图表与数据解耦 |
| 动画 | 丰富的过渡动画和特效动画 |
| 无障碍 | 支持 ARIA 无障碍描述 |
| 服务端渲染 | 支持在 Node.js 中生成图表图片 |
| 国际化 | 内置多语言支持 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 数据大屏 | 监控中心、指挥大屏、实时数据展示 |
| 管理后台 | 数据报表、趋势分析、KPI 仪表盘 |
| 商业智能 | 销售分析、用户画像、运营数据 |
| 科学可视化 | 统计图表、热力图、关系图 |
| 地理信息 | 地图可视化、区域数据、轨迹展示 |
| 金融图表 | K 线图、分时图、技术指标 |

---

## 二、核心概念

### 2.1 图表类型
ECharts 提供丰富的图表类型：

| 分类 | 图表 | 说明 |
|------|------|------|
| 基础图表 | line、bar、pie、scatter | 折线、柱状、饼图、散点 |
| 关系图表 | graph、sankey、treemap | 关系图、桑基图、矩形树图 |
| 统计图表 | boxplot、heatmap、parallel | 箱线图、热力图、平行坐标 |
| 地理图表 | map、geo、lines | 地图、地理坐标、航线图 |
| 3D 图表 | bar3D、line3D、scatter3D | 三维柱状、折线、散点（需 echarts-gl） |
| 组合图表 | 多系列混合 | 折线+柱状、饼图+地图等 |

### 2.2 配置项
ECharts 通过 option 配置对象描述图表，核心配置结构：

```typescript
interface EChartsOption {
  title?: TitleOption;
  tooltip?: TooltipOption;
  legend?: LegendOption;
  grid?: GridOption;
  xAxis?: XAxisOption;
  yAxis?: YAxisOption;
  series?: SeriesOption[];
  dataset?: DatasetOption;
  visualMap?: VisualMapOption;
  dataZoom?: DataZoomOption;
}
```

基础折线图配置：
```typescript
const option = {
  title: {
    text: '月度销售趋势',
    left: 'center',
  },
  tooltip: {
    trigger: 'axis',
  },
  legend: {
    data: ['线上销售', '线下销售'],
    bottom: 0,
  },
  xAxis: {
    type: 'category',
    data: ['1月', '2月', '3月', '4月', '5月', '6月'],
  },
  yAxis: {
    type: 'value',
    name: '销售额（万元）',
  },
  series: [
    {
      name: '线上销售',
      type: 'line',
      smooth: true,
      data: [120, 132, 101, 134, 190, 230],
    },
    {
      name: '线下销售',
      type: 'line',
      smooth: true,
      data: [80, 92, 71, 94, 120, 150],
    },
  ],
};
```

### 2.3 数据集（Dataset）
数据集将数据与图表解耦，同一数据集可驱动多个图表：

```typescript
const option = {
  dataset: {
    source: [
      ['月份', '线上销售', '线下销售'],
      ['1月', 120, 80],
      ['2月', 132, 92],
      ['3月', 101, 71],
      ['4月', 134, 94],
      ['5月', 190, 120],
      ['6月', 230, 150],
    ],
  },
  xAxis: { type: 'category' },
  yAxis: {},
  series: [
    { type: 'bar' },
    { type: 'line', smooth: true },
  ],
};
```

对象数组格式：
```typescript
const option = {
  dataset: {
    dimensions: ['product', 'sales', 'profit'],
    source: [
      { product: '手机', sales: 1200, profit: 300 },
      { product: '电脑', sales: 800, profit: 200 },
      { product: '平板', sales: 600, profit: 150 },
      { product: '耳机', sales: 1500, profit: 400 },
    ],
  },
  xAxis: { type: 'category' },
  yAxis: {},
  series: [
    { type: 'bar', name: '销量' },
    { type: 'bar', name: '利润' },
  ],
};
```

### 2.4 主题
ECharts 支持内置主题和自定义主题：

**内置主题：**
```typescript
import * as echarts from 'echarts';

const chart = echarts.init(dom, 'dark');
```

**自定义主题：**
```typescript
const customTheme = {
  color: ['#722ed1', '#13c2c2', '#fa8c16', '#eb2f96'],
  backgroundColor: '#f5f5f5',
  textStyle: {
    color: '#333',
  },
  title: {
    textStyle: {
      color: '#333',
    },
  },
  categoryAxis: {
    axisLine: { lineStyle: { color: '#999' } },
    axisLabel: { color: '#666' },
  },
  valueAxis: {
    axisLine: { lineStyle: { color: '#999' } },
    axisLabel: { color: '#666' },
    splitLine: { lineStyle: { color: '#e8e8e8' } },
  },
};

echarts.registerTheme('custom', customTheme);
const chart = echarts.init(dom, 'custom');
```

---

## 三、安装与使用

### 3.1 安装
```bash
npm install echarts
```

按需引入（减小包体积）：
```typescript
import * as echarts from 'echarts/core';
import { BarChart, LineChart, PieChart } from 'echarts/charts';
import {
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DatasetComponent,
} from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers';

echarts.use([
  BarChart,
  LineChart,
  PieChart,
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DatasetComponent,
  CanvasRenderer,
]);
```

### 3.2 基础使用
```typescript
import * as echarts from 'echarts';

const chartDom = document.getElementById('chart')!;
const chart = echarts.init(chartDom);

const option = {
  title: { text: '销售数据' },
  tooltip: { trigger: 'axis' },
  xAxis: {
    type: 'category',
    data: ['Q1', 'Q2', 'Q3', 'Q4'],
  },
  yAxis: { type: 'value' },
  series: [
    {
      name: '销售额',
      type: 'bar',
      data: [1200, 2000, 1500, 2800],
      itemStyle: {
        borderRadius: [4, 4, 0, 0],
      },
    },
  ],
};

chart.setOption(option);

window.addEventListener('resize', () => {
  chart.resize();
});
```

### 3.3 Vue 3 集成
```bash
npm install echarts vue-echarts
```

```vue
<template>
  <v-chart :option="chartOption" autoresize style="height: 400px" />
</template>

<script setup lang="ts">
import { computed } from 'vue';
import VChart from 'vue-echarts';
import { use } from 'echarts/core';
import { CanvasRenderer } from 'echarts/renderers';
import { BarChart } from 'echarts/charts';
import { TitleComponent, TooltipComponent, GridComponent } from 'echarts/components';

use([CanvasRenderer, BarChart, TitleComponent, TooltipComponent, GridComponent]);

const chartOption = computed(() => ({
  title: { text: '季度销售' },
  tooltip: { trigger: 'axis' },
  xAxis: {
    type: 'category',
    data: ['Q1', 'Q2', 'Q3', 'Q4'],
  },
  yAxis: { type: 'value' },
  series: [{
    type: 'bar',
    data: [1200, 2000, 1500, 2800],
  }],
}));
</script>
```

### 3.4 React 集成
```bash
npm install echarts echarts-for-react
```

```tsx
import ReactECharts from 'echarts-for-react';

function SalesChart() {
  const option = {
    title: { text: '季度销售' },
    tooltip: { trigger: 'axis' },
    xAxis: {
      type: 'category',
      data: ['Q1', 'Q2', 'Q3', 'Q4'],
    },
    yAxis: { type: 'value' },
    series: [{
      type: 'bar',
      data: [1200, 2000, 1500, 2800],
    }],
  };

  return <ReactECharts option={option} style={{ height: 400 }} />;
}
```

---

## 四、与D3.js对比

| 特性 | ECharts | D3.js |
|------|---------|-------|
| 定位 | 图表库（配置驱动） | 数据可视化底层库（编程驱动） |
| 使用方式 | option 配置 | 命令式编程 |
| 图表类型 | 30+ 内置 | 无内置，需自行实现 |
| 学习曲线 | 低 | 高 |
| 定制能力 | 配置项定制 | 完全自由 |
| 大数据 | Canvas 百万级数据点 | 需手动优化 |
| 交互 | 内置丰富交互 | 需自行实现 |
| 动画 | 内置过渡动画 | 需自行实现 |
| SVG/Canvas | 双引擎切换 | SVG 为主 |
| 主题 | 内置主题系统 | 无 |
| 包体积 | 较大（按需引入） | 较小（模块化） |
| 适用场景 | 标准图表、快速开发 | 高度定制可视化 |
| 文档 | 中文友好 | 英文为主 |
| 生态 | 国内最流行 | 国际最流行 |

---

## 五、适用场景

### 5.1 组合图表
ECharts 支持多系列组合，实现复杂的数据展示：

```typescript
const option = {
  tooltip: { trigger: 'axis', axisPointer: { type: 'cross' } },
  legend: { data: ['销售额', '增长率'] },
  xAxis: {
    type: 'category',
    data: ['1月', '2月', '3月', '4月', '5月', '6月'],
  },
  yAxis: [
    { type: 'value', name: '销售额（万元）' },
    { type: 'value', name: '增长率（%）', axisLabel: { formatter: '{value}%' } },
  ],
  series: [
    {
      name: '销售额',
      type: 'bar',
      data: [120, 132, 101, 134, 190, 230],
      itemStyle: { borderRadius: [4, 4, 0, 0] },
    },
    {
      name: '增长率',
      type: 'line',
      yAxisIndex: 1,
      smooth: true,
      data: [10, 15, -5, 20, 30, 25],
    },
  ],
};
```

### 5.2 数据大屏
```typescript
const option = {
  backgroundColor: '#0a1a2e',
  title: {
    text: '实时监控大屏',
    textStyle: { color: '#fff', fontSize: 24 },
  },
  series: [
    {
      type: 'gauge',
      center: ['25%', '55%'],
      detail: { formatter: '{value}%', color: '#fff' },
      data: [{ value: 72, name: 'CPU 使用率' }],
      axisLine: {
        lineStyle: {
          color: [[0.3, '#67e0e3'], [0.7, '#37a2da'], [1, '#fd666d']],
        },
      },
    },
    {
      type: 'gauge',
      center: ['75%', '55%'],
      detail: { formatter: '{value}%', color: '#fff' },
      data: [{ value: 58, name: '内存使用率' }],
      axisLine: {
        lineStyle: {
          color: [[0.3, '#67e0e3'], [0.7, '#37a2da'], [1, '#fd666d']],
        },
      },
    },
  ],
};
```

### 5.3 不适合场景
- 简单静态图表（推荐轻量库如 Chart.js）
- 高度定制化可视化（推荐 D3.js）
- 3D 游戏级可视化（推荐 Three.js）

---

## 六、学习资源

- [ECharts 官方文档](https://echarts.apache.org/zh/index.html)
- [ECharts 配置项手册](https://echarts.apache.org/zh/option.html)
- [ECharts 示例库](https://echarts.apache.org/examples/zh/index.html)
- [ECharts GitHub](https://github.com/apache/echarts)
- [ECharts 主题编辑器](https://echarts.apache.org/zh/theme-builder.html)
- [Make A Pie（社区图表）](https://www.makeapie.cn/)

---

[← 上一篇](10-Element Plus组件库.md) | [返回目录](../README.md)
