<script setup>
import { ref } from 'vue'
import DashboardHome from './components/DashboardHome.vue'
import TrendsForecast from './components/TrendsForecast.vue'
import ContentRecommender from './components/ContentRecommender.vue'
import MLClassifier from './components/MLClassifier.vue'
import StrategicReport from './components/StrategicReport.vue'

const activeView = ref('overview')

const navItems = [
  { id: 'overview',    icon: '◈',  label: 'Overview'       },
  { id: 'trends',     icon: '↗',  label: 'Trends & Forecast' },
  { id: 'recommender',icon: '⊡',  label: 'Recommender'    },
  { id: 'classifier', icon: '⚙',  label: 'ML Classifier'  },
  { id: 'report',     icon: '✦',  label: 'Strategic Report' },
]

const componentMap = {
  overview:    DashboardHome,
  trends:      TrendsForecast,
  recommender: ContentRecommender,
  classifier:  MLClassifier,
  report:      StrategicReport,
}
</script>

<template>
  <div class="app-shell">
    <!-- Sidebar -->
    <nav class="sidebar">
      <div class="sidebar-logo">
        <span class="logo-n">N</span>
        <span class="logo-text">etflix Insights</span>
      </div>

      <ul class="nav-list">
        <li
          v-for="item in navItems"
          :key="item.id"
          :class="['nav-item', { active: activeView === item.id }]"
          @click="activeView = item.id"
        >
          <span class="nav-icon">{{ item.icon }}</span>
          <span class="nav-label">{{ item.label }}</span>
          <span v-if="activeView === item.id" class="active-bar"></span>
        </li>
      </ul>

      <div class="sidebar-footer">
        <span class="footer-badge"> Netflix Insights</span>
        <p>Data Science Business<br>Insights Dashboard</p>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="main-content">
      <!-- Top bar -->
      <header class="topbar">
        <div class="topbar-crumb">
          <span class="crumb-root">Dashboard</span>
          <span class="crumb-sep">›</span>
          <span class="crumb-active">{{ navItems.find(n => n.id === activeView).label }}</span>
        </div>
        <div class="topbar-right">
          <div class="data-pill">
            <span class="dp-dot"></span>
            8,790 Titles Loaded
          </div>
        </div>
      </header>

      <!-- Active View -->
      <div class="view-container">
        <Transition name="slide-fade" mode="out-in">
          <component :is="componentMap[activeView]" :key="activeView" />
        </Transition>
      </div>
    </main>
  </div>
</template>

<style>
/* ── Global resets ──────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html, body, #app { height: 100%; }
body { background: var(--bg-primary); font-family: var(--font-family); color: var(--text-primary); }

/* ── App Shell ──────────────────────────────────────── */
.app-shell {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

/* ── Sidebar ────────────────────────────────────────── */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: rgba(10, 10, 12, 0.95);
  border-right: 1px solid rgba(255,255,255,0.04);
  display: flex;
  flex-direction: column;
  padding: 0 0 24px;
  z-index: 50;
}

.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 28px 24px 32px;
  border-bottom: 1px solid rgba(255,255,255,0.04);
}

.logo-n {
  font-size: 1.6rem;
  font-weight: 900;
  color: #e50914;
  line-height: 1;
  text-shadow: 0 0 16px rgba(229,9,20,0.5);
}

.logo-text {
  font-size: 1rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: -0.3px;
}

.nav-list {
  list-style: none;
  padding: 20px 12px;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  border-radius: 10px;
  cursor: pointer;
  color: var(--text-secondary);
  font-weight: 500;
  font-size: 0.9rem;
  transition: background 0.2s, color 0.2s;
  user-select: none;
}

.nav-item:hover {
  background: rgba(255,255,255,0.04);
  color: #fff;
}

.nav-item.active {
  background: rgba(229,9,20,0.1);
  color: #fff;
  border: 1px solid rgba(229,9,20,0.2);
}

.nav-icon {
  font-size: 1rem;
  width: 20px;
  text-align: center;
}

.active-bar {
  position: absolute;
  right: -12px;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 60%;
  background: var(--accent-color);
  border-radius: 3px;
  box-shadow: 0 0 8px rgba(229,9,20,0.6);
}

.sidebar-footer {
  padding: 16px 20px 0;
  border-top: 1px solid rgba(255,255,255,0.04);
  margin: 0 12px;
}

.footer-badge {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--accent-color);
  background: rgba(229,9,20,0.08);
  border: 1px solid rgba(229,9,20,0.15);
  padding: 2px 8px;
  border-radius: 4px;
  display: inline-block;
  margin-bottom: 8px;
}

.sidebar-footer p {
  font-size: 0.75rem;
  color: var(--text-muted);
  line-height: 1.4;
}

/* ── Main Content ───────────────────────────────────── */
.main-content {
  flex: 1;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  background: var(--bg-primary);
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 36px;
  border-bottom: 1px solid rgba(255,255,255,0.04);
  background: rgba(10,10,12,0.7);
  backdrop-filter: blur(8px);
  flex-shrink: 0;
}

.topbar-crumb {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
}

.crumb-root { color: var(--text-muted); }
.crumb-sep  { color: var(--text-muted); }
.crumb-active { color: #fff; font-weight: 600; }

.topbar-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.data-pill {
  background: rgba(0,202,114,0.06);
  border: 1px solid rgba(0,202,114,0.15);
  color: #00ca72;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 6px 14px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.dp-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #00ca72;
  box-shadow: 0 0 8px #00ca72;
}

.view-container {
  flex: 1;
  overflow-y: auto;
  padding: 36px;
}

/* ── Page Transitions ───────────────────────────────── */
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.slide-fade-enter-from { opacity: 0; transform: translateY(14px); }
.slide-fade-leave-to  { opacity: 0; transform: translateY(-8px); }
</style>
