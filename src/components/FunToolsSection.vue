<template>
  <section id="fun-tools" class="fun-tools">
    <div class="container">
      <h2 class="section-title">趣味工具</h2>
      <p class="section-subtitle">有趣的测试工具，发现不一样的自己</p>
      
      <div class="fun-cards">
        <a href="https://yusenju.cn/wbti/" target="_blank" class="fun-card" @click="trackClick('wbti')">
          <div class="card-decoration wbti-decoration"></div>
          <div class="card-content">
            <div class="card-icon">💼</div>
            <h3 class="card-title">WBTI</h3>
            <p class="card-subtitle">职场人格风格探索</p>
            <p class="card-description">
              基于大五人格模型的职场行为风格测试
              <br />
              32题情境分析 · 21维度评估 · 34种行为风格
            </p>
            <div class="card-tags">
              <span class="tag">大五人格</span>
              <span class="tag">职场心理</span>
              <span class="tag">行为分析</span>
            </div>
            <div class="card-cta">
              <span>开始探索</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </div>
          </div>
        </a>
        
        <a href="https://yusenju.cn/internet-waste/" target="_blank" class="fun-card" @click="trackClick('internet-waste')">
          <div class="card-decoration waste-decoration"></div>
          <div class="card-content">
            <div class="card-icon">🗑️</div>
            <h3 class="card-title">互联网废物检测报告</h3>
            <p class="card-subtitle">描述你的日常行为，看看你有多废</p>
            <p class="card-description">
              一个趣味测试，看看你的互联网使用习惯
              <br />
              描述你的废物行为，生成专属检测报告
            </p>
            <div class="card-tags">
              <span class="tag tag-warm">趣味测试</span>
              <span class="tag tag-warm">互联网</span>
              <span class="tag tag-warm">自我检测</span>
            </div>
            <div class="card-cta card-cta-warm">
              <span>开始检测</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </div>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const trackClick = (tool: string) => {
  console.log(`用户点击了趣味工具: ${tool}`)
}
</script>

<style scoped>
.fun-tools {
  padding: 100px 0;
}

.fun-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.fun-card {
  position: relative;
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  transition: var(--transition-spring);
  display: block;
}

.fun-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-glow);
}

.card-decoration {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
}

.wbti-decoration {
  background: linear-gradient(90deg, #818cf8, #a78bfa);
}

.waste-decoration {
  background: linear-gradient(90deg, #fb7185, #fbbf24);
}

.card-content {
  padding: 36px;
  position: relative;
  z-index: 1;
}

.card-icon {
  font-size: 3.5rem;
  margin-bottom: 20px;
}

.card-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 6px;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.01em;
}

.card-subtitle {
  color: var(--accent);
  font-size: 0.9375rem;
  font-weight: 500;
  margin-bottom: 14px;
}

.card-description {
  color: var(--text-secondary);
  font-size: 0.875rem;
  line-height: 1.65;
  margin-bottom: 20px;
}

.card-tags {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 24px;
}

.tag {
  padding: 4px 12px;
  background: rgba(129, 140, 248, 0.08);
  border: 1px solid rgba(129, 140, 248, 0.15);
  border-radius: 100px;
  font-size: 0.75rem;
  color: var(--primary);
  font-weight: 500;
}

.tag-warm {
  background: rgba(251, 113, 133, 0.08);
  border-color: rgba(251, 113, 133, 0.15);
  color: var(--accent-warm);
}

.card-cta {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  background: var(--gradient-primary);
  border-radius: 100px;
  font-weight: 600;
  font-size: 0.875rem;
  color: white;
  transition: var(--transition-spring);
}

.card-cta-warm {
  background: linear-gradient(135deg, #fb7185 0%, #fbbf24 100%);
}

.fun-card:hover .card-cta {
  gap: 12px;
}

@media (max-width: 768px) {
  .fun-cards {
    grid-template-columns: 1fr;
  }
  
  .card-content {
    padding: 28px;
  }
  
  .card-title {
    font-size: 1.375rem;
  }
  
  .card-icon {
    font-size: 2.75rem;
  }
}
</style>
