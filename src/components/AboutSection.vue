<template>
  <section id="about" class="about">
    <div class="container">
      <div class="about-content">
        <div class="about-text">
          <h2 class="section-title">关于 AI 工具集合</h2>
          <p class="about-description">
            我们致力于汇聚最优秀的 AI 工具，为用户提供便捷、高效的人工智能体验。
            无论是写作、绘画、编程还是数据分析，这里都能找到适合你的工具。
          </p>
          <div class="about-features">
            <div class="about-feature">
              <div class="feature-icon">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M12 2L2 7l10 5 10-5-10-5z"/>
                  <path d="M2 17l10 5 10-5"/>
                  <path d="M2 12l10 5 10-5"/>
                </svg>
              </div>
              <div class="feature-info">
                <h3>精选聚合</h3>
                <p>精心筛选市面上最实用的 AI 工具</p>
              </div>
            </div>
            <div class="about-feature">
              <div class="feature-icon">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="10"/>
                  <path d="M12 6v6l4 2"/>
                </svg>
              </div>
              <div class="feature-info">
                <h3>实时更新</h3>
                <p>紧跟 AI 技术发展，持续引入新工具</p>
              </div>
            </div>
            <div class="about-feature">
              <div class="feature-icon">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                </svg>
              </div>
              <div class="feature-info">
                <h3>安全可靠</h3>
                <p>所有工具经过安全验证，放心使用</p>
              </div>
            </div>
          </div>
        </div>
        <div class="about-visual">
          <div class="visual-card card-1">
            <div class="card-icon">🤖</div>
            <span>AI 智能</span>
          </div>
          <div class="visual-card card-2">
            <div class="card-icon">⚡</div>
            <span>高效便捷</span>
          </div>
          <div class="visual-card card-3">
            <div class="card-icon">🎯</div>
            <span>精准实用</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  padding: 100px 0;
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.about-text .section-title {
  text-align: left;
  margin-bottom: 20px;
}

.about-description {
  color: var(--text-secondary);
  font-size: 1.0625rem;
  line-height: 1.75;
  margin-bottom: 36px;
}

.about-features {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.about-feature {
  display: flex;
  align-items: flex-start;
  gap: 14px;
}

.feature-icon {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(129, 140, 248, 0.08);
  border: 1px solid rgba(129, 140, 248, 0.15);
  border-radius: 10px;
  color: var(--primary);
  flex-shrink: 0;
  transition: var(--transition);
}

.about-feature:hover .feature-icon {
  background: rgba(129, 140, 248, 0.12);
  border-color: rgba(129, 140, 248, 0.25);
}

.feature-info h3 {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 2px;
  color: var(--text-primary);
}

.feature-info p {
  color: var(--text-muted);
  font-size: 0.875rem;
}

.about-visual {
  position: relative;
  height: 380px;
}

.visual-card {
  position: absolute;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 28px 24px;
  transition: var(--transition-spring);
}

.visual-card:hover {
  transform: translateY(-6px);
  border-color: rgba(129, 140, 248, 0.25);
  box-shadow: var(--shadow-glow);
}

.card-icon {
  font-size: 2.5rem;
}

.visual-card span {
  font-weight: 600;
  font-size: 0.875rem;
  color: var(--text-primary);
}

.card-1 {
  top: 22%;
  left: 8%;
  animation: float 6s ease-in-out infinite;
}

.card-2 {
  top: 8%;
  right: 8%;
  animation: float 6s ease-in-out infinite 1s;
}

.card-3 {
  bottom: 22%;
  left: 28%;
  animation: float 6s ease-in-out infinite 2s;
}

@media (max-width: 968px) {
  .about-content {
    grid-template-columns: 1fr;
    gap: 48px;
  }
  
  .about-text .section-title {
    text-align: center;
  }
  
  .about-visual {
    height: 280px;
  }
  
  .visual-card {
    padding: 20px;
  }
  
  .card-icon {
    font-size: 2rem;
  }
}
</style>
