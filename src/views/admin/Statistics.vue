<template>
  <div class="statistics">
    <div class="glass-card" :class="{ 'hover': isHovered }" @mouseenter="isHovered = true" @mouseleave="isHovered = false">
      <div class="card-header">
        <h3 class="section-title">数据统计</h3>
        <el-date-picker
          v-model="dateRange"
          type="daterange"
          range-separator="至"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          @change="handleDateChange"
          class="input-element"
        />
      </div>
      <div class="chart-container">
        <div class="chart-card" :class="{ 'hover': isHovered1 }" @mouseenter="isHovered1 = true" @mouseleave="isHovered1 = false">
          <div class="chart-header">
            <h4 class="chart-title">打卡状态分布</h4>
          </div>
          <div ref="statusChartRef" class="chart"></div>
        </div>
        <div class="chart-card" :class="{ 'hover': isHovered2 }" @mouseenter="isHovered2 = true" @mouseleave="isHovered2 = false">
          <div class="chart-header">
            <h4 class="chart-title">组别打卡率</h4>
          </div>
          <div ref="groupChartRef" class="chart"></div>
        </div>
        <div class="chart-card full-width" :class="{ 'hover': isHovered3 }" @mouseenter="isHovered3 = true" @mouseleave="isHovered3 = false">
          <div class="chart-header">
            <h4 class="chart-title">每日打卡趋势</h4>
          </div>
          <div ref="trendChartRef" class="chart"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import * as echarts from 'echarts'

const dateRange = ref([])
const statusChartRef = ref(null)
const groupChartRef = ref(null)
const trendChartRef = ref(null)
const isHovered = ref(false)
const isHovered1 = ref(false)
const isHovered2 = ref(false)
const isHovered3 = ref(false)
let statusChart = null
let groupChart = null
let trendChart = null

const initCharts = () => {
  // 图表基础配置
  const baseOption = {
    backgroundColor: 'transparent',
    textStyle: {
      color: '#ffffff'
    },
    tooltip: {
      backgroundColor: 'rgba(0, 0, 0, 0.8)',
      borderColor: 'rgba(0, 255, 255, 0.5)',
      borderWidth: 1,
      textStyle: {
        color: '#ffffff'
      }
    },
    legend: {
      textStyle: {
        color: '#ffffff'
      }
    },
    grid: {
      left: '3%',
      right: '4%',
      bottom: '3%',
      containLabel: true
    },
    xAxis: {
      axisLine: {
        lineStyle: {
          color: 'rgba(255, 255, 255, 0.2)'
        }
      },
      axisLabel: {
        color: 'rgba(255, 255, 255, 0.7)'
      },
      splitLine: {
        lineStyle: {
          color: 'rgba(255, 255, 255, 0.1)'
        }
      }
    },
    yAxis: {
      axisLine: {
        lineStyle: {
          color: 'rgba(255, 255, 255, 0.2)'
        }
      },
      axisLabel: {
        color: 'rgba(255, 255, 255, 0.7)'
      },
      splitLine: {
        lineStyle: {
          color: 'rgba(255, 255, 255, 0.1)'
        }
      }
    }
  }

  // 打卡状态分布图表
  statusChart = echarts.init(statusChartRef.value)
  statusChart.setOption({
    ...baseOption,
    tooltip: {
      trigger: 'item',
      backgroundColor: 'rgba(0, 0, 0, 0.8)',
      borderColor: 'rgba(0, 255, 255, 0.5)',
      borderWidth: 1,
      textStyle: {
        color: '#ffffff'
      }
    },
    legend: {
      orient: 'vertical',
      left: 'left',
      textStyle: {
        color: '#ffffff'
      }
    },
    series: [
      {
        name: '打卡状态',
        type: 'pie',
        radius: '60%',
        data: [
          { value: 120, name: '正常', itemStyle: { color: '#00ff80' } },
          { value: 30, name: '迟到', itemStyle: { color: '#ffcc00' } },
          { value: 15, name: '缺勤', itemStyle: { color: '#ff4500' } }
        ],
        emphasis: {
          itemStyle: {
            shadowBlur: 20,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 255, 255, 0.5)'
          }
        },
        label: {
          color: '#ffffff'
        },
        labelLine: {
          lineStyle: {
            color: 'rgba(255, 255, 255, 0.5)'
          }
        }
      }
    ]
  })

  // 组别打卡率图表
  groupChart = echarts.init(groupChartRef.value)
  groupChart.setOption({
    ...baseOption,
    tooltip: {
      trigger: 'axis',
      axisPointer: {
        type: 'shadow',
        shadowStyle: {
          color: 'rgba(0, 255, 255, 0.2)'
        }
      }
    },
    xAxis: {
      ...baseOption.xAxis,
      type: 'category',
      data: ['建模组', '游戏组', '动画组', '前后端组']
    },
    yAxis: {
      ...baseOption.yAxis,
      type: 'value',
      max: 100,
      axisLabel: {
        color: 'rgba(255, 255, 255, 0.7)',
        formatter: '{value}%'
      }
    },
    series: [
      {
        name: '打卡率',
        type: 'bar',
        data: [90, 85, 88, 92],
        itemStyle: {
          color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
            { offset: 0, color: '#00ffff' },
            { offset: 1, color: '#0080ff' }
          ]),
          borderRadius: [4, 4, 0, 0]
        },
        emphasis: {
          itemStyle: {
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: '#00ffff' },
              { offset: 1, color: '#00bfff' }
            ]),
            boxShadow: '0 0 10px rgba(0, 255, 255, 0.5)'
          }
        }
      }
    ]
  })

  // 每日打卡趋势图表
  trendChart = echarts.init(trendChartRef.value)
  trendChart.setOption({
    ...baseOption,
    tooltip: {
      trigger: 'axis'
    },
    xAxis: {
      ...baseOption.xAxis,
      type: 'category',
      boundaryGap: false,
      data: ['3月24日', '3月25日', '3月26日', '3月27日', '3月28日', '3月29日', '3月30日']
    },
    yAxis: {
      ...baseOption.yAxis,
      type: 'value'
    },
    series: [
      {
        name: '打卡人数',
        type: 'line',
        data: [85, 88, 90, 87, 92, 89, 95],
        smooth: true,
        itemStyle: {
          color: '#00ffff'
        },
        lineStyle: {
          width: 3,
          color: new echarts.graphic.LinearGradient(0, 0, 1, 0, [
            { offset: 0, color: '#00ffff' },
            { offset: 1, color: '#0080ff' }
          ])
        },
        areaStyle: {
          color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
            { offset: 0, color: 'rgba(0, 255, 255, 0.3)' },
            { offset: 1, color: 'rgba(0, 255, 255, 0.1)' }
          ])
        },
        emphasis: {
          itemStyle: {
            color: '#00ffff',
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 255, 255, 0.8)'
          }
        }
      }
    ]
  })
}

const handleDateChange = () => {
  // 日期变化时重新加载数据
  initCharts()
}

const handleResize = () => {
  statusChart?.resize()
  groupChart?.resize()
  trendChart?.resize()
}

onMounted(() => {
  initCharts()
  window.addEventListener('resize', handleResize)
})
</script>

<style scoped>
.statistics {
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding: 20px;
  min-height: 100vh;
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
}

.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease-in-out;
  position: relative;
  overflow: hidden;
}

.glass-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.5), transparent);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.glass-card:hover::before {
  transform: scaleX(1);
}

.glass-card.hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 255, 255, 0.2);
  border-color: rgba(0, 255, 255, 0.3);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.section-title {
  font-size: 20px;
  font-weight: 700;
  color: #ffffff;
  margin: 0;
  text-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
  position: relative;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, #00ffff, transparent);
  border-radius: 1px;
}

.input-element {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: #ffffff;
  transition: all 0.3s ease;
}

.input-element:hover,
.input-element:focus {
  border-color: rgba(0, 255, 255, 0.5);
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
}

.chart-container {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  margin-top: 24px;
}

.chart-card {
  flex: 1;
  min-width: 300px;
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 20px;
  transition: all 0.3s ease-in-out;
  position: relative;
  overflow: hidden;
}

.chart-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.3), transparent);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.chart-card:hover::before {
  transform: scaleX(1);
}

.chart-card.hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 24px rgba(0, 255, 255, 0.15);
  border-color: rgba(0, 255, 255, 0.2);
}

.full-width {
  flex: 100%;
  min-width: 100%;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.chart-title {
  font-size: 16px;
  font-weight: 600;
  color: #00ffff;
  margin: 0;
  text-shadow: 0 0 5px rgba(0, 255, 255, 0.3);
}

.chart {
  width: 100%;
  height: 300px;
  margin-top: 16px;
  position: relative;
  overflow: hidden;
}

.chart::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(0, 255, 255, 0.05), rgba(0, 255, 255, 0.01));
  pointer-events: none;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .statistics {
    padding: 16px;
  }
  
  .glass-card {
    padding: 20px;
  }
  
  .card-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  
  .input-element {
    width: 100%;
  }
  
  .chart-container {
    gap: 20px;
    margin-top: 20px;
  }
  
  .chart-card {
    min-width: 100%;
    padding: 16px;
  }
  
  .chart {
    height: 250px;
  }
  
  .chart-header {
    padding-bottom: 10px;
  }
  
  .chart-title {
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .statistics {
    padding: 12px;
  }
  
  .glass-card {
    padding: 16px;
  }
  
  .section-title {
    font-size: 18px;
  }
  
  .chart-card {
    padding: 12px;
  }
  
  .chart {
    height: 200px;
  }
  
  .chart-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}
</style>