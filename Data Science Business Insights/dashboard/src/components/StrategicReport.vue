<script setup>
import { ref } from 'vue'

const activeReportTab = ref('content')
</script>

<template>
  <div class="strategic-report fade-in">
    <div class="welcome-header">
      <div>
        <h1>Strategic Business Report</h1>
        <p class="subtitle">Data-driven business recommendations and model execution reports</p>
      </div>
    </div>

    <!-- Tab Selection -->
    <div class="report-tabs">
      <button 
        class="report-tab-btn" 
        :class="{ active: activeReportTab === 'content' }"
        @click="activeReportTab = 'content'"
      >
        🎯 Content Strategy
      </button>
      <button 
        class="report-tab-btn" 
        :class="{ active: activeReportTab === 'regional' }"
        @click="activeReportTab = 'regional'"
      >
        🌍 Regional Dynamics
      </button>
      <button 
        class="report-tab-btn" 
        :class="{ active: activeReportTab === 'ml' }"
        @click="activeReportTab = 'ml'"
      >
        ⚙️ Algorithmic Operations
      </button>
    </div>

    <!-- Active Report Card -->
    <div class="glass-panel report-content-card">
      
      <!-- Content Strategy Report -->
      <div v-if="activeReportTab === 'content'" class="report-section fade-in">
        <div class="section-title-row">
          <h2>Production Volume Optimization</h2>
          <span class="report-badge high-priority">High Priority</span>
        </div>
        
        <p class="section-p">Analysis of Netflix's content catalog growth indicates a distinct plateauing and corrective phase starting post-2019. The polynomial forecast model projects an upper bound of 1,666 titles by 2026. However, real-world operational constraints suggest that maintaining this exponential production volume is counter-productive to library quality.</p>
        
        <div class="rec-bullet-box">
          <h4>Strategic Actions:</h4>
          <ul>
            <li>
              <strong>Curb Sheer Production Volume:</strong> Pivot resource allocations from high-volume catalog fills (which plateaued post-2019) to premium, higher-budget original series and films. Target a steady annual release volume of 1,200–1,300 high-quality titles.
            </li>
            <li>
              <strong>Double Down on Proven Genres:</strong> Dramas and Comedies represent over 30% of the entire library volume. Focus development resources on high-engagement Drama franchises to secure sustained subscriber retention.
            </li>
            <li>
              <strong>Consolidate Film vs TV Ratios:</strong> Standardize catalog split ratios close to the historical baseline of 70% Movies / 30% TV Shows, reserving TV Show formats for episodic, high-F1 engagement models.
            </li>
          </ul>
        </div>
      </div>

      <!-- Regional Dynamics Report -->
      <div v-if="activeReportTab === 'regional'" class="report-section fade-in">
        <div class="section-title-row">
          <h2>International Hub Expansion</h2>
          <span class="report-badge medium-priority">Medium Priority</span>
        </div>

        <p class="section-p">While the United States remains the primary driver of content (with 3,649 titles), regional content hubs show massive expansion and high clustering scores. Content produced in countries like India, South Korea, and the UK demonstrates strong localized micro-genre clustering, making them prime targets for regional subscriber scaling.</p>

        <div class="rec-bullet-box">
          <h4>Strategic Actions:</h4>
          <ul>
            <li>
              <strong>Regional Co-Productions:</strong> Expand licensing and co-production deals within emerging regional hubs (specifically India and South Korea). Localized dramas from these areas maintain average similarity vectors of 0.82+, proving they have tightly defined, loyal audience profiles.
            </li>
            <li>
              <strong>Sub-Genre Clustering for Local Licensing:</strong> Utilize recommendation similarity profiles to package localized micro-genres (e.g. Indian Academic Comedies, Korean Romantic TV) for cross-border distribution, introducing regional hits to global markets.
            </li>
          </ul>
        </div>
      </div>

      <!-- Algorithmic Operations Report -->
      <div v-if="activeReportTab === 'ml'" class="report-section fade-in">
        <div class="section-title-row">
          <h2>Metadata Operations & Leakage Correction</h2>
          <span class="report-badge warning-priority">Operational Notice</span>
        </div>

        <p class="section-p">The perfect classification performance ($1.0000$ Accuracy) of the Random Forest and Gradient Boosting models is attributed to <strong>target leakage</strong> within content metadata strings (e.g., words like <code>"TV"</code> or <code>"Movies"</code> embedded in rating and listed_in genres). For commercial deployment of recommendation engines and classification taggers, operational metadata must be restructured.</p>

        <div class="rec-bullet-box">
          <h4>Operational Actions:</h4>
          <ul>
            <li>
              <strong>Scrub Leaked Tokens:</strong> Enforce strict pre-vectorization filters to scrub target class keywords (e.g., <code>"TV Show"</code>, <code>"Movie"</code>, <code>"TV"</code>) from metadata fields before passing them to the TF-IDF vectorizer. This will build a more robust semantic representation that generalizes to fresh, unlabeled industry assets.
            </li>
            <li>
              <strong>Micro-Tagging Automation:</strong> Deploy the verified content classification pipeline to automatically assign fine-grained thematic tags, bypassing target leakage to identify underlying thematic features.
            </li>
          </ul>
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

/* Tabs */
.report-tabs {
  display: flex;
  gap: 12px;
  margin-bottom: 28px;
}

.report-tab-btn {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-glass);
  color: var(--text-secondary);
  border-radius: 12px;
  padding: 12px 24px;
  font-family: var(--font-family);
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.report-tab-btn:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
  color: #fff;
}

.report-tab-btn.active {
  background: rgba(229, 9, 20, 0.1);
  border-color: var(--accent-color);
  color: #fff;
  box-shadow: 0 0 10px rgba(229, 9, 20, 0.15);
}

/* Report Content Card */
.report-content-card {
  padding: 36px;
  min-height: 400px;
}

.section-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.section-title-row h2 {
  font-size: 1.6rem;
  font-weight: 700;
  color: #fff;
}

.report-badge {
  font-size: 0.75rem;
  font-weight: 700;
  padding: 4px 12px;
  border-radius: 6px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.report-badge.high-priority { background: rgba(229, 9, 20, 0.15); color: var(--accent-color); border: 1px solid rgba(229, 9, 20, 0.2); }
.report-badge.medium-priority { background: rgba(255, 161, 90, 0.15); color: #ffa15a; border: 1px solid rgba(255, 161, 90, 0.2); }
.report-badge.warning-priority { background: rgba(241, 196, 15, 0.15); color: #f1c40f; border: 1px solid rgba(241, 196, 15, 0.2); }

.section-p {
  color: var(--text-secondary);
  font-size: 1.05rem;
  line-height: 1.6;
  margin-bottom: 32px;
}

/* Bullet Box */
.rec-bullet-box {
  background: rgba(255, 255, 255, 0.01);
  border: 1px solid var(--border-glass);
  border-radius: 12px;
  padding: 24px;
}

.rec-bullet-box h4 {
  font-size: 1.1rem;
  font-weight: 600;
  color: #fff;
  margin-bottom: 16px;
}

.rec-bullet-box ul {
  list-style-type: none;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.rec-bullet-box li {
  position: relative;
  padding-left: 24px;
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
}

.rec-bullet-box li::before {
  content: "✦";
  position: absolute;
  left: 0;
  color: var(--accent-color);
  font-weight: bold;
}

.rec-bullet-box li strong {
  color: #fff;
}
</style>
