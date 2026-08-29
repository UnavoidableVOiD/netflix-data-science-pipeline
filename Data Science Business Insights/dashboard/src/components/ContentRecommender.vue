<script setup>
import { ref, computed } from 'vue'
import netflixData from '../assets/netflix_data.json'
import recsData from '../assets/recs_data.json'

// Find default starting title ("Stranger Things") or fall back to index 0
const strangerIdx = netflixData.findIndex(t => t.title.toLowerCase() === 'stranger things')
const selectedIdx = ref(strangerIdx !== -1 ? strangerIdx : 0)

// Search State
const searchQuery = ref('')
const isFocused = ref(false)

// Autocomplete suggestions (limit to top 10)
const suggestions = computed(() => {
  const query = searchQuery.value.toLowerCase().trim()
  if (!query) return []
  return netflixData
    .map((item, index) => ({ item, index }))
    .filter(({ item }) => item.title.toLowerCase().includes(query))
    .slice(0, 10)
})

// Current selected item details
const currentItem = computed(() => netflixData[selectedIdx.value])

// Fetch top 5 recommendations details
const recommendations = computed(() => {
  const idxList = recsData[selectedIdx.value] || []
  return idxList.map(idx => ({
    index: idx,
    ...netflixData[idx]
  }))
})

// Action when selecting a title
const selectTitle = (index) => {
  selectedIdx.value = index
  searchQuery.value = ''
  isFocused.value = false
}
</script>

<template>
  <div class="content-recommender fade-in">
    <div class="welcome-header">
      <div>
        <h1>Recommendation Engine</h1>
        <p class="subtitle">Content-based filtering using TF-IDF and Cosine Similarity</p>
      </div>
    </div>

    <!-- Search Section -->
    <div class="search-section-wrapper">
      <div class="search-input-box">
        <span class="search-icon">🔍</span>
        <input 
          type="text" 
          v-model="searchQuery" 
          placeholder="Search catalog by title (e.g. Stranger Things, Kota Factory, Jeans)..."
          @focus="isFocused = true"
          @blur="setTimeout(() => isFocused = false, 200)"
          class="search-input"
        />
        <button v-if="searchQuery" @click="searchQuery = ''" class="clear-btn">✕</button>
      </div>
      
      <!-- Suggestion Dropdown -->
      <div v-if="isFocused && suggestions.length > 0" class="suggestions-dropdown glass-panel">
        <div 
          v-for="s in suggestions" 
          :key="s.index" 
          @mousedown="selectTitle(s.index)"
          class="suggestion-item"
        >
          <span class="s-title">{{ s.item.title }}</span>
          <span class="s-badge" :class="s.item.type.toLowerCase().replace(' ', '')">
            {{ s.item.type }}
          </span>
          <span class="s-genre">&bull; {{ s.item.primary_genre }}</span>
        </div>
      </div>
    </div>

    <div class="recommender-grid">
      <!-- Selected Title Detail Panel -->
      <div class="glass-panel active-detail-card">
        <div class="detail-badge" :class="currentItem.type.toLowerCase().replace(' ', '')">
          {{ currentItem.type }}
        </div>
        
        <h2 class="title-heading">{{ currentItem.title }}</h2>
        
        <div class="meta-tag-row">
          <span class="meta-tag year">🗓️ {{ currentItem.release_year }}</span>
          <span class="meta-tag rating" v-if="currentItem.rating">🏷️ {{ currentItem.rating }}</span>
          <span class="meta-tag country" v-if="currentItem.country">🌍 {{ currentItem.country }}</span>
        </div>

        <div class="detail-field" v-if="currentItem.director">
          <span class="field-label">Director</span>
          <p class="field-value">{{ currentItem.director }}</p>
        </div>

        <div class="detail-field">
          <span class="field-label">Genres & Tags</span>
          <p class="field-value">{{ currentItem.listed_in }}</p>
        </div>

        <div class="detail-footer-note">
          <p>This item is vectorized in a TF-IDF bag-of-words space mapping content format, genre tags, director metadata, and production origin coordinates. Angular distance checks produce the recommendations on the right.</p>
        </div>
      </div>

      <!-- Recommendation Cards List -->
      <div class="recommendations-section">
        <h3>Top 5 Similar Matches</h3>
        <p class="section-desc">Click any title to reload recommendations</p>

        <div class="recommendations-list">
          <div 
            v-for="(rec, index) in recommendations" 
            :key="rec.index"
            @click="selectTitle(rec.index)"
            class="glass-panel rec-card"
          >
            <div class="rec-header">
              <span class="rec-number">#{{ index + 1 }}</span>
              <span class="rec-badge" :class="rec.type.toLowerCase().replace(' ', '')">
                {{ rec.type }}
              </span>
            </div>
            
            <h4 class="rec-title">{{ rec.title }}</h4>
            
            <div class="rec-meta">
              <span>{{ rec.primary_genre }}</span>
              <span class="dot">&bull;</span>
              <span>{{ rec.release_year }}</span>
            </div>
            
            <div class="rec-hover-indicator">Inspect Profile →</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.welcome-header {
  margin-bottom: 24px;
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

/* Search Wrapper */
.search-section-wrapper {
  position: relative;
  margin-bottom: 32px;
  width: 100%;
}

.search-input-box {
  display: flex;
  align-items: center;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-glass);
  border-radius: 12px;
  padding: 4px 16px;
  width: 100%;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition-fast);
}

.search-input-box:focus-within {
  border-color: var(--border-glass-hover);
  box-shadow: var(--shadow-glow);
  background: rgba(255, 255, 255, 0.04);
}

.search-icon {
  font-size: 1.1rem;
  margin-right: 12px;
  color: var(--text-muted);
}

.search-input {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 1rem;
  font-family: var(--font-family);
  height: 46px;
  width: 100%;
  outline: none;
}

.clear-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 8px;
  font-size: 0.9rem;
}

.clear-btn:hover {
  color: #fff;
}

/* Dropdown */
.suggestions-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  margin-top: 8px;
  padding: 8px 0;
  z-index: 100;
  max-height: 350px;
  overflow-y: auto;
  border-color: rgba(255, 255, 255, 0.1);
}

.suggestion-item {
  display: flex;
  align-items: center;
  padding: 10px 20px;
  cursor: pointer;
  transition: background var(--transition-fast);
}

.suggestion-item:hover {
  background: rgba(229, 9, 20, 0.15);
}

.s-title {
  font-weight: 500;
  color: #fff;
  margin-right: 12px;
}

.s-badge {
  font-size: 0.75rem;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: 600;
  text-transform: uppercase;
}

.s-badge.movie { background: rgba(0, 113, 235, 0.15); color: #3b90ff; }
.s-badge.tvshow { background: rgba(142, 68, 173, 0.15); color: #af7ac5; }

.s-genre {
  margin-left: 8px;
  color: var(--text-secondary);
  font-size: 0.85rem;
}

/* Recommender Grid */
.recommender-grid {
  display: grid;
  grid-template-columns: 1fr 1.25fr;
  gap: 28px;
}

@media (max-width: 900px) {
  .recommender-grid {
    grid-template-columns: 1fr;
  }
}

/* Active Detail Card */
.active-detail-card {
  padding: 32px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  min-height: 400px;
}

.detail-badge {
  font-size: 0.8rem;
  padding: 4px 10px;
  border-radius: 6px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 20px;
}

.detail-badge.movie { background: rgba(229, 9, 20, 0.1); border: 1px solid rgba(229, 9, 20, 0.2); color: var(--accent-color); }
.detail-badge.tvshow { background: rgba(255, 255, 255, 0.05); border: 1px solid var(--border-glass); color: #fff; }

.title-heading {
  font-size: 2rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 20px;
  line-height: 1.2;
}

.meta-tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 28px;
}

.meta-tag {
  font-size: 0.85rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-glass);
  padding: 6px 12px;
  border-radius: 8px;
  color: var(--text-secondary);
}

.detail-field {
  width: 100%;
  margin-bottom: 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.03);
  padding-bottom: 16px;
}

.field-label {
  font-size: 0.8rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.field-value {
  font-size: 1rem;
  color: var(--text-primary);
  margin-top: 4px;
  font-weight: 500;
}

.detail-footer-note {
  margin-top: auto;
  padding-top: 20px;
  font-size: 0.8rem;
  color: var(--text-muted);
  line-height: 1.5;
}

/* Recommendations list */
.recommendations-section h3 {
  font-size: 1.25rem;
  font-weight: 600;
  color: #fff;
}

.section-desc {
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-bottom: 20px;
}

.recommendations-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.rec-card {
  padding: 16px 20px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  transition: all var(--transition-fast);
  position: relative;
  overflow: hidden;
}

.rec-card:hover {
  transform: translateX(6px);
  border-color: var(--border-glass-hover);
  box-shadow: var(--shadow-sm);
}

.rec-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.rec-number {
  font-size: 0.8rem;
  color: var(--text-muted);
  font-weight: 700;
}

.rec-badge {
  font-size: 0.7rem;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: 600;
  text-transform: uppercase;
}

.rec-badge.movie { background: rgba(0, 113, 235, 0.1); color: #3b90ff; }
.rec-badge.tvshow { background: rgba(255, 255, 255, 0.05); color: #ccc; }

.rec-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #fff;
}

.rec-meta {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-top: 6px;
}

.rec-meta .dot {
  color: var(--text-muted);
}

.rec-hover-indicator {
  position: absolute;
  right: 20px;
  bottom: 16px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent-color);
  opacity: 0;
  transform: translateX(-10px);
  transition: all var(--transition-fast);
}

.rec-card:hover .rec-hover-indicator {
  opacity: 1;
  transform: translateX(0);
}
</style>
