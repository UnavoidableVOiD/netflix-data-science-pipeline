<script setup>
import { ref, computed } from 'vue'

// Data definition
const dataPoints = [
  // Historical data (2000-2021)
  { year: 2000, count: 37, type: 'actual' },
  { year: 2001, count: 45, type: 'actual' },
  { year: 2002, count: 51, type: 'actual' },
  { year: 2003, count: 59, type: 'actual' },
  { year: 2004, count: 64, type: 'actual' },
  { year: 2005, count: 80, type: 'actual' },
  { year: 2006, count: 96, type: 'actual' },
  { year: 2007, count: 88, type: 'actual' },
  { year: 2008, count: 135, type: 'actual' },
  { year: 2009, count: 152, type: 'actual' },
  { year: 2010, count: 192, type: 'actual' },
  { year: 2011, count: 185, type: 'actual' },
  { year: 2012, count: 236, type: 'actual' },
  { year: 2013, count: 286, type: 'actual' },
  { year: 2014, count: 352, type: 'actual' },
  { year: 2015, count: 555, type: 'actual' },
  { year: 2016, count: 901, type: 'actual' },
  { year: 2017, count: 1030, type: 'actual' },
  { year: 2018, count: 1146, type: 'actual' },
  { year: 2019, count: 1030, type: 'actual' },
  { year: 2020, count: 953, type: 'actual' },
  { year: 2021, count: 592, type: 'actual' },
  // Forecast data (2022-2026)
  { year: 2022, count: 1192, type: 'forecast' },
  { year: 2023, count: 1303, type: 'forecast' },
  { year: 2024, count: 1419, type: 'forecast' },
  { year: 2025, count: 1540, type: 'forecast' },
  { year: 2026, count: 1666, type: 'forecast' }
]

// Toggle states
const showHistorical = ref(true)
const showForecast = ref(true)

// SVG size parameters
const svgWidth = 800
const svgHeight = 400
const padding = 50

const maxVal = 1800 // slightly above max count (1666) to leave headroom
const minVal = 0

// Coordinate conversions
const getX = (year) => {
  const minYear = 2000
  const maxYear = 2026
  const range = maxYear - minYear
  const pxRange = svgWidth - padding * 2
  return padding + ((year - minYear) / range) * pxRange
}

const getY = (count) => {
  const pxRange = svgHeight - padding * 2
  return svgHeight - padding - (count / maxVal) * pxRange
}

// Active paths
const historicalPoints = computed(() => {
  return dataPoints.filter(p => p.type === 'actual')
})

const forecastPoints = computed(() => {
  // Start from the last historical point (2021) to connect the lines smoothly
  const lastActual = dataPoints.find(p => p.year === 2021)
  return [lastActual, ...dataPoints.filter(p => p.type === 'forecast')]
})

// Build SVG Path strings
const historicalPath = computed(() => {
  if (historicalPoints.value.length === 0) return ''
  return historicalPoints.value.reduce((path, p, index) => {
    const x = getX(p.year)
    const y = getY(p.count)
    return index === 0 ? `M ${x} ${y}` : `${path} L ${x} ${y}`
  }, '')
})

const forecastPath = computed(() => {
  if (forecastPoints.value.length === 0) return ''
  return forecastPoints.value.reduce((path, p, index) => {
    const x = getX(p.year)
    const y = getY(p.count)
    return index === 0 ? `M ${x} ${y}` : `${path} L ${x} ${y}`
  }, '')
})

// Hover interaction
const hoveredNode = ref(null)
</script>

<template>
  <div class="trends-forecast fade-in">
    <div class="welcome-header">
      <div>
        <h1>Growth Trends & Forecasts</h1>
        <p class="subtitle">Predictive polynomial modeling of catalog expansions</p>
      </div>
      <!-- Toggle buttons -->
      <div class="toggle-group">
        <button 
          class="toggle-btn" 
          :class="{ active: showHistorical }" 
          @click="showHistorical = !showHistorical"
        >
          <span class="legend-dot actual"></span> Historical (2000-2021)
        </button>
        <button 
          class="toggle-btn" 
          :class="{ active: showForecast }" 
          @click="showForecast = !showForecast"
        >
          <span class="legend-dot forecast"></span> ML Forecast (2022-2026)
        </button>
      </div>
    </div>

    <!-- Chart Panel -->
    <div class="glass-panel chart-container-large">
      <div class="chart-header-info">
        <h3>Content Release Volumes (Annual)</h3>
        <span v-if="hoveredNode" class="tooltip-display">
          Year: <strong>{{ hoveredNode.year }}</strong> &mdash; 
          Catalog Additions: <strong>{{ hoveredNode.count.toLocaleString() }}</strong> 
          <span class="type-tag" :class="hoveredNode.type">
            {{ hoveredNode.type === 'actual' ? 'Historical' : 'ML Model Forecast' }}
          </span>
        </span>
        <span v-else class="tooltip-display placeholder">Hover over data nodes to inspect details</span>
      </div>

      <div class="svg-wrapper">
        <svg :viewBox="`0 0 ${svgWidth} ${svgHeight}`" width="100%" height="100%" class="line-chart-svg">
          <!-- Grid lines -->
          <line 
            v-for="yVal in [0, 450, 900, 1350, 1800]" 
            :key="yVal"
            :x1="padding" 
            :y1="getY(yVal)" 
            :x2="svgWidth - padding" 
            :y2="getY(yVal)" 
            stroke="rgba(255, 255, 255, 0.05)" 
            stroke-width="1"
          />
          <text 
            v-for="yVal in [0, 450, 900, 1350, 1800]" 
            :key="'lbl-' + yVal"
            :x="padding - 10" 
            :y="getY(yVal) + 4" 
            text-anchor="end" 
            class="axis-label"
          >
            {{ yVal }}
          </text>

          <!-- X axis labels (Every 2 years) -->
          <text 
            v-for="year in [2000, 2002, 2004, 2006, 2008, 2010, 2012, 2014, 2016, 2018, 2020, 2022, 2024, 2026]" 
            :key="'xlbl-' + year"
            :x="getX(year)" 
            :y="svgHeight - padding + 20" 
            text-anchor="middle" 
            class="axis-label"
          >
            {{ year }}
          </text>

          <!-- Historical Line -->
          <path 
            v-if="showHistorical"
            :d="historicalPath" 
            fill="transparent" 
            stroke="#0071eb" 
            stroke-width="4" 
            stroke-linecap="round"
            class="chart-line"
          />

          <!-- Forecast Line -->
          <path 
            v-if="showForecast"
            :d="forecastPath" 
            fill="transparent" 
            stroke="#e50914" 
            stroke-width="4" 
            stroke-dasharray="8 6"
            stroke-linecap="round"
            class="chart-line"
          />

          <!-- Data nodes (Circles) -->
          <g v-for="p in dataPoints" :key="p.year">
            <circle 
              v-if="(p.type === 'actual' && showHistorical) || (p.type === 'forecast' && showForecast)"
              :cx="getX(p.year)" 
              :cy="getY(p.count)" 
              :r="hoveredNode && hoveredNode.year === p.year ? 8 : 4" 
              :fill="p.type === 'actual' ? '#0071eb' : '#e50914'"
              :stroke="hoveredNode && hoveredNode.year === p.year ? '#fff' : 'transparent'"
              stroke-width="2"
              class="chart-node"
              @mouseenter="hoveredNode = p"
              @mouseleave="hoveredNode = null"
            />
          </g>
        </svg>
      </div>
    </div>

    <!-- Analytics Insights Card -->
    <div class="glass-panel stats-card fade-in">
      <h3>Model Selection & Parameters</h3>
      <div class="metrics-row">
        <div class="stat-box">
          <span class="stat-num text-blue">0.740</span>
          <span class="stat-desc">Baseline Linear Fit R²</span>
        </div>
        <div class="stat-box">
          <span class="stat-num text-red">0.797</span>
          <span class="stat-desc">Polynomial Degree-2 R²</span>
        </div>
        <div class="stat-box">
          <span class="stat-num">169.83</span>
          <span class="stat-desc">Forecast Model RMSE</span>
        </div>
      </div>
      <div class="insights-content">
        <p><strong>Predictive Insight:</strong> The baseline linear regression model significantly underfit the catalog trajectory, failing to capture the content expansion inflection point. Transitioning to <strong>Polynomial Regression (Degree 2)</strong> resolved early-year distortions and successfully modeled the rapid growth curve ($R^2$ improved to $0.797$).</p>
        <p>The model predicts catalog additions reaching an upper bound of <strong>1,666 titles</strong> annually by 2026. However, real-world strategic shifts (budget caps and focus on original content consolidation) imply a practical saturation plateau between 1,200 and 1,400 titles.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.welcome-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 32px;
}

.welcome-header h1 {
  font-size: 2.2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #fff 0%, #a5a9b5 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle {
  color: var(--text-secondary);
  font-size: 1rem;
  margin-top: 4px;
}

.toggle-group {
  display: flex;
  gap: 12px;
}

.toggle-btn {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-glass);
  color: var(--text-secondary);
  border-radius: 20px;
  padding: 8px 16px;
  font-family: var(--font-family);
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all var(--transition-fast);
}

.toggle-btn:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.1);
}

.toggle-btn.active {
  color: var(--text-primary);
  border-color: var(--text-secondary);
}

.toggle-btn.active:hover {
  background: rgba(255, 255, 255, 0.08);
}

.legend-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.legend-dot.actual { background-color: #0071eb; }
.legend-dot.forecast { background-color: #e50914; }

/* Chart panel */
.chart-container-large {
  padding: 24px;
  margin-bottom: 24px;
}

.chart-header-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  height: 36px;
}

.chart-header-info h3 {
  font-size: 1.15rem;
  font-weight: 600;
  color: var(--text-primary);
}

.tooltip-display {
  font-size: 0.9rem;
  color: var(--text-secondary);
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-glass);
  padding: 6px 14px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.tooltip-display.placeholder {
  color: var(--text-muted);
  border-style: dashed;
}

.type-tag {
  font-size: 0.75rem;
  padding: 2px 8px;
  border-radius: 4px;
  font-weight: 600;
  text-transform: uppercase;
}

.type-tag.actual {
  background: rgba(0, 113, 235, 0.15);
  color: #0071eb;
}

.type-tag.forecast {
  background: rgba(229, 9, 20, 0.15);
  color: var(--accent-color);
}

.svg-wrapper {
  width: 100%;
  aspect-ratio: 2/1;
}

.line-chart-svg {
  overflow: visible;
}

.axis-label {
  fill: var(--text-muted);
  font-size: 10px;
  font-weight: 500;
}

.chart-line {
  transition: stroke-dashoffset 0.5s ease;
}

.chart-node {
  cursor: pointer;
  transition: r var(--transition-fast), fill var(--transition-fast), stroke var(--transition-fast);
}

.chart-node:hover {
  r: 8px;
}

/* Stats Card */
.stats-card h3 {
  font-size: 1.15rem;
  font-weight: 600;
  margin-bottom: 20px;
}

.metrics-row {
  display: flex;
  gap: 20px;
  margin-bottom: 24px;
}

.stat-box {
  flex: 1;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-glass);
  padding: 16px;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.stat-num {
  font-size: 1.8rem;
  font-weight: 700;
}

.stat-num.text-blue { color: #0071eb; }
.stat-num.text-red { color: var(--accent-color); }

.stat-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  margin-top: 4px;
}

.insights-content {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
</style>
