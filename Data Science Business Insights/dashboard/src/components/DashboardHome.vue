<script setup>
import { ref, computed } from 'vue'
import netflixData from '../assets/netflix_data.json'

// Total Counts
const totalTitles = computed(() => netflixData.length)
const movieCount = computed(() => netflixData.filter(t => t.type === 'Movie').length)
const tvShowCount = computed(() => netflixData.filter(t => t.type === 'TV Show').length)

// Percentages
const moviePct = computed(() => ((movieCount.value / totalTitles.value) * 100).toFixed(1))
const tvShowPct = computed(() => ((tvShowCount.value / totalTitles.value) * 100).toFixed(1))

// Top Countries calculation
const topCountries = computed(() => {
  const counts = {}
  netflixData.forEach(t => {
    if (t.country) {
      const list = t.country.split(',').map(c => c.trim())
      list.forEach(c => {
        if (c) counts[c] = (counts[c] || 0) + 1
      })
    }
  })
  return Object.entries(counts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 5)
})

// Top Genres calculation
const topGenres = computed(() => {
  const counts = {}
  netflixData.forEach(t => {
    if (t.primary_genre) {
      counts[t.primary_genre] = (counts[t.primary_genre] || 0) + 1
    }
  })
  return Object.entries(counts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 10)
    .map(([genre, count]) => ({ genre, count }))
})

// Active hover stats
const activeGenre = ref(null)
const donutHovered = ref(null) // 'Movie' or 'TV Show' or null
</script>

<template>
  <div class="dashboard-home fade-in">
    <!-- Header Section -->
    <div class="welcome-header">
      <div>
        <h1>Dashboard Overview</h1>
        <p class="subtitle">Real-time catalog analysis and catalog distributions</p>
      </div>
      <div class="timestamp-badge">
        <span class="dot"></span> Database Online
      </div>
    </div>

    <!-- KPI Grid -->
    <div class="kpi-grid">
      <div class="glass-panel kpi-card">
        <div class="kpi-icon total">📊</div>
        <div class="kpi-content">
          <span class="kpi-label">Total Catalog Size</span>
          <span class="kpi-value">{{ totalTitles.toLocaleString() }}</span>
          <span class="kpi-change">Active Library Assets</span>
        </div>
      </div>

      <div class="glass-panel kpi-card">
        <div class="kpi-icon movies">🎬</div>
        <div class="kpi-content">
          <span class="kpi-label">Movies</span>
          <span class="kpi-value">{{ movieCount.toLocaleString() }}</span>
          <span class="kpi-change highlight-red">{{ moviePct }}% of total</span>
        </div>
      </div>

      <div class="glass-panel kpi-card">
        <div class="kpi-icon tvshows">📺</div>
        <div class="kpi-content">
          <span class="kpi-label">TV Shows</span>
          <span class="kpi-value">{{ tvShowCount.toLocaleString() }}</span>
          <span class="kpi-change highlight-gray">{{ tvShowPct }}% of total</span>
        </div>
      </div>

      <div class="glass-panel kpi-card">
        <div class="kpi-icon country">🌍</div>
        <div class="kpi-content">
          <span class="kpi-label">Top Content Origin</span>
          <span class="kpi-value">{{ topCountries[0] ? topCountries[0][0] : 'N/A' }}</span>
          <span class="kpi-change">{{ topCountries[0] ? topCountries[0][1].toLocaleString() : 0 }} titles produced</span>
        </div>
      </div>
    </div>

    <!-- Main Visualizations Grid -->
    <div class="visuals-grid">
      <!-- Donut Chart: Movies vs TV Shows -->
      <div class="glass-panel chart-card donut-section">
        <h2>Content Distribution</h2>
        <p class="chart-desc">Breakdown of Movies vs TV Shows</p>
        
        <div class="donut-chart-container">
          <svg viewBox="0 0 200 200" width="100%" height="100%" class="donut-svg">
            <!-- Background circle -->
            <circle cx="100" cy="100" r="70" fill="transparent" stroke="#1c1c24" stroke-width="20" />
            
            <!-- Movie Segment: Pct is moviePct -->
            <!-- circumference = 2 * pi * r = 2 * 3.14159 * 70 = 439.8 -->
            <!-- Movie stroke-dasharray = (moviePct / 100) * 439.8, stroke-dashoffset = 0 -->
            <circle 
              cx="100" cy="100" r="70" 
              fill="transparent" 
              stroke="#e50914" 
              stroke-width="22" 
              :stroke-dasharray="`${(moviePct / 100) * 439.8} 439.8`" 
              stroke-dashoffset="0"
              transform="rotate(-90 100 100)"
              class="donut-segment movie-segment"
              :class="{ active: donutHovered === 'Movie' }"
              @mouseenter="donutHovered = 'Movie'"
              @mouseleave="donutHovered = null"
            />
            
            <!-- TV Show Segment -->
            <!-- stroke-dasharray = (tvShowPct / 100) * 439.8 -->
            <!-- stroke-dashoffset = - (moviePct / 100) * 439.8 -->
            <circle 
              cx="100" cy="100" r="70" 
              fill="transparent" 
              stroke="#2c2c35" 
              stroke-width="20" 
              :stroke-dasharray="`${(tvShowPct / 100) * 439.8} 439.8`" 
              :stroke-dashoffset="-((moviePct / 100) * 439.8)"
              transform="rotate(-90 100 100)"
              class="donut-segment tvshow-segment"
              :class="{ active: donutHovered === 'TV Show' }"
              @mouseenter="donutHovered = 'TV Show'"
              @mouseleave="donutHovered = null"
            />

            <!-- Center text -->
            <text x="100" y="95" text-anchor="middle" class="donut-center-title">
              {{ donutHovered ? donutHovered : 'Netflix' }}
            </text>
            <text x="100" y="118" text-anchor="middle" class="donut-center-value">
              {{ donutHovered === 'Movie' ? moviePct + '%' : donutHovered === 'TV Show' ? tvShowPct + '%' : 'Library' }}
            </text>
          </svg>
        </div>

        <div class="chart-legend">
          <div class="legend-item" @mouseenter="donutHovered = 'Movie'" @mouseleave="donutHovered = null">
            <span class="legend-color movie-color"></span>
            <span class="legend-name">Movies ({{ movieCount.toLocaleString() }})</span>
            <span class="legend-value">{{ moviePct }}%</span>
          </div>
          <div class="legend-item" @mouseenter="donutHovered = 'TV Show'" @mouseleave="donutHovered = null">
            <span class="legend-color tvshow-color"></span>
            <span class="legend-name">TV Shows ({{ tvShowCount.toLocaleString() }})</span>
            <span class="legend-value">{{ tvShowPct }}%</span>
          </div>
        </div>
      </div>

      <!-- Horizontal Bar Chart: Top 10 Genres -->
      <div class="glass-panel chart-card genre-section">
        <h2>Top 10 Genres</h2>
        <p class="chart-desc">Dominant categories by title volume</p>

        <div class="genres-bar-list">
          <div 
            v-for="(item, index) in topGenres" 
            :key="item.genre"
            class="genre-bar-row"
            @mouseenter="activeGenre = item.genre"
            @mouseleave="activeGenre = null"
            :class="{ active: activeGenre === item.genre }"
          >
            <div class="genre-bar-info">
              <span class="genre-name">{{ index + 1 }}. {{ item.genre }}</span>
              <span class="genre-count">{{ item.count.toLocaleString() }} titles</span>
            </div>
            <div class="genre-bar-track">
              <!-- Calculate width relative to index 0 max count (which is Dramas: ~1599) -->
              <div 
                class="genre-bar-fill" 
                :style="{ width: `${(item.count / topGenres[0].count) * 100}%` }"
              ></div>
            </div>
          </div>
        </div>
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

.timestamp-badge {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-glass);
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
}

.timestamp-badge .dot {
  width: 8px;
  height: 8px;
  background-color: #00ca72;
  border-radius: 50%;
  box-shadow: 0 0 8px #00ca72;
}

/* KPI Cards */
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-bottom: 32px;
}

.kpi-card {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px;
}

.kpi-icon {
  font-size: 2rem;
  width: 54px;
  height: 54px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-glass);
}

.kpi-icon.total { background: rgba(0, 113, 235, 0.1); border-color: rgba(0, 113, 235, 0.2); }
.kpi-icon.movies { background: rgba(229, 9, 20, 0.1); border-color: rgba(229, 9, 20, 0.2); }
.kpi-icon.tvshows { background: rgba(98, 101, 117, 0.15); border-color: rgba(98, 101, 117, 0.25); }
.kpi-icon.country { background: rgba(255, 161, 90, 0.1); border-color: rgba(255, 161, 90, 0.2); }

.kpi-content {
  display: flex;
  flex-direction: column;
}

.kpi-label {
  font-size: 0.85rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.kpi-value {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 4px 0;
}

.kpi-change {
  font-size: 0.8rem;
  color: var(--text-muted);
}

.highlight-red {
  color: var(--accent-color);
  font-weight: 500;
}

.highlight-gray {
  color: #fff;
  font-weight: 500;
}

/* Visuals Grid */
.visuals-grid {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 24px;
}

@media (max-width: 900px) {
  .visuals-grid {
    grid-template-columns: 1fr;
  }
}

.chart-card h2 {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-primary);
}

.chart-desc {
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-bottom: 24px;
}

/* Donut Chart */
.donut-section {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.donut-chart-container {
  width: 220px;
  height: 220px;
  margin: 0 auto 24px auto;
  position: relative;
}

.donut-svg {
  filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.4));
}

.donut-segment {
  cursor: pointer;
  transition: stroke-width var(--transition-fast), filter var(--transition-fast);
}

.donut-segment.movie-segment:hover,
.donut-segment.movie-segment.active {
  stroke-width: 24px;
  filter: drop-shadow(0 0 8px rgba(229, 9, 20, 0.5));
}

.donut-segment.tvshow-segment:hover,
.donut-segment.tvshow-segment.active {
  stroke-width: 22px;
  stroke: #424252;
}

.donut-center-title {
  fill: var(--text-secondary);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.5px;
  text-transform: uppercase;
}

.donut-center-value {
  fill: var(--text-primary);
  font-size: 24px;
  font-weight: 700;
}

.chart-legend {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: auto;
}

.legend-item {
  display: flex;
  align-items: center;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-glass);
  border-radius: 8px;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.legend-item:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
}

.legend-color {
  width: 12px;
  height: 12px;
  border-radius: 3px;
  margin-right: 12px;
}

.movie-color { background-color: var(--accent-color); }
.tvshow-color { background-color: #2c2c35; }

.legend-name {
  color: var(--text-secondary);
  font-size: 0.9rem;
  flex-grow: 1;
}

.legend-value {
  font-weight: 600;
  font-size: 0.95rem;
}

/* Genres Bar Chart */
.genres-bar-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
  width: 100%;
}

.genre-bar-row {
  display: flex;
  flex-direction: column;
  gap: 6px;
  cursor: pointer;
}

.genre-bar-info {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
}

.genre-name {
  font-weight: 500;
  color: var(--text-secondary);
  transition: color var(--transition-fast);
}

.genre-bar-row.active .genre-name {
  color: var(--text-primary);
}

.genre-count {
  color: var(--text-muted);
}

.genre-bar-track {
  width: 100%;
  height: 8px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 4px;
  overflow: hidden;
}

.genre-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #9b0c13 0%, var(--accent-color) 100%);
  border-radius: 4px;
  transition: width 1s cubic-bezier(0.1, 0.7, 0.1, 1), filter var(--transition-fast);
}

.genre-bar-row.active .genre-bar-fill {
  filter: brightness(1.2) drop-shadow(0 0 4px var(--accent-glow));
}
</style>
