<template>
  <section id="home" class="hero">
    <div class="hero-bg">
      <div class="hero-glow"></div>
      <div class="hero-grid"></div>
    </div>
    
    <div class="container hero-content">
      <div class="hero-badge">
        <span class="badge-dot"></span>
        AI 工具集合
      </div>
      
      <h1 class="hero-title">
        <span class="title-line">让 AI 触手可及</span>
        <span class="title-gradient">智能工具集合站</span>
      </h1>
      
      <p class="hero-description">
        汇聚最实用的 AI 工具，一站式体验人工智能的强大能力
        <br />
        <span class="highlight">免费使用 · 无需注册 · 持续更新</span>
      </p>
      
      <div class="hero-actions">
        <a href="#ai-tools" class="btn btn-primary">
          <span>探索工具</span>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </a>
        <a href="#fun-tools" class="btn btn-secondary">趣味工具</a>
      </div>
      
      <div class="hero-tags">
        <span class="tag">GPT-4</span>
        <span class="tag">Claude</span>
        <span class="tag">Midjourney</span>
        <span class="tag">Stable Diffusion</span>
        <span class="tag">更多...</span>
      </div>
    </div>
    
    <div class="hero-scroll-hint">
      <span>向下滚动</span>
      <div class="scroll-arrow"></div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 100px 0 80px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.hero-glow {
  position: absolute;
  width: 900px;
  height: 900px;
  top: -300px;
  right: -300px;
  background: radial-gradient(circle, rgba(129, 140, 248, 0.18) 0%, rgba(167, 139, 250, 0.08) 40%, transparent 70%);
  filter: blur(80px);
  animation: float 10s ease-in-out infinite;
}

.hero-grid {
  position: absolute;
  inset: 0;
  background-image: 
    radial-gradient(circle at 30% 40%, rgba(129, 140, 248, 0.06) 0%, transparent 50%),
    radial-gradient(circle at 70% 60%, rgba(167, 139, 250, 0.05) 0%, transparent 50%);
  opacity: 0.8;
}

.hero-content {
  position: relative;
  z-index: 1;
  text-align: center;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(129, 140, 248, 0.08);
  border: 1px solid rgba(129, 140, 248, 0.2);
  padding: 6px 14px;
  border-radius: 100px;
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--primary);
  margin-bottom: 28px;
  animation: fadeInUp 0.6s ease-out;
  letter-spacing: 0.01em;
}

.badge-dot {
  width: 6px;
  height: 6px;
  background: var(--accent);
  border-radius: 50%;
  animation: pulse 2s infinite;
}

.hero-title {
  font-size: clamp(2.25rem, 7vw, 4.5rem);
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 20px;
  letter-spacing: -0.03em;
  animation: fadeInUp 0.6s ease-out 0.1s backwards;
}

.title-line {
  display: block;
  color: var(--text-primary);
}

.title-gradient {
  display: block;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-description {
  font-size: 1.125rem;
  color: var(--text-secondary);
  max-width: 520px;
  margin: 0 auto 36px;
  line-height: 1.7;
  animation: fadeInUp 0.6s ease-out 0.2s backwards;
}

.highlight {
  color: var(--text-muted);
  font-size: 0.9375rem;
}

.hero-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
  animation: fadeInUp 0.6s ease-out 0.3s backwards;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  border-radius: 100px;
  font-weight: 600;
  font-size: 0.9375rem;
  transition: var(--transition-spring);
}

.btn-primary {
  background: var(--gradient-primary);
  color: white;
  box-shadow: 0 4px 24px rgba(129, 140, 248, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(129, 140, 248, 0.4);
}

.btn-secondary {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background: var(--bg-card-hover);
  border-color: rgba(129, 140, 248, 0.3);
}

.hero-tags {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 44px;
  animation: fadeInUp 0.6s ease-out 0.4s backwards;
}

.tag {
  padding: 6px 14px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 100px;
  font-size: 0.8125rem;
  color: var(--text-muted);
  transition: var(--transition);
}

.tag:hover {
  border-color: rgba(129, 140, 248, 0.3);
  color: var(--text-secondary);
}

.hero-scroll-hint {
  position: absolute;
  bottom: 36px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  color: var(--text-faint);
  font-size: 0.75rem;
  animation: fadeInUp 0.6s ease-out 0.5s backwards;
  letter-spacing: 0.05em;
}

.scroll-arrow {
  width: 20px;
  height: 20px;
  border-right: 1.5px solid var(--text-faint);
  border-bottom: 1.5px solid var(--text-faint);
  transform: rotate(45deg);
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: rotate(45deg) translateY(0); }
  40% { transform: rotate(45deg) translateY(5px); }
  60% { transform: rotate(45deg) translateY(2px); }
}

@media (max-width: 768px) {
  .hero {
    padding: 90px 0 60px;
  }
  
  .hero-description {
    font-size: 1rem;
  }
}
</style>
