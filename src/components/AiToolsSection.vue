<template>
  <section id="ai-tools" class="ai-tools">
    <div class="container">
      <h2 class="section-title">AI 工具集合</h2>
      <p class="section-subtitle">精选优质 AI 工具，即将陆续上线</p>
      
      <div class="tools-grid">
        <div class="tool-card" v-for="(tool, index) in tools" :key="index">
          <div class="tool-icon">{{ tool.emoji }}</div>
          <div class="tool-info">
            <h3 class="tool-name">{{ tool.name }}</h3>
            <p class="tool-description">{{ tool.description }}</p>
          </div>
          <div class="tool-status">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"/>
              <polyline points="12 6 12 12 16 14"/>
            </svg>
            敬请期待
          </div>
        </div>
      </div>
      
      <div class="tools-footer">
        <p>更多工具正在开发中...</p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const tools = [
  {
    emoji: '✍️',
    name: 'AI 写作助手',
    description: '智能文章生成，内容创作好帮手'
  },
  {
    emoji: '🎨',
    name: 'AI 绘画工具',
    description: '文字转图片，创意无限'
  },
  {
    emoji: '💻',
    name: 'AI 编程助手',
    description: '代码补全，Bug 修复小能手'
  },
  {
    emoji: '📊',
    name: 'AI 数据分析',
    description: '数据可视化，洞察一目了然'
  },
  {
    emoji: '🔍',
    name: 'AI 工具 5',
    description: '更多功能，敬请期待'
  },
  {
    emoji: '⚡',
    name: 'AI 工具 6',
    description: '更多功能，敬请期待'
  }
]
</script>

<style scoped>
.ai-tools {
  padding: 100px 0;
}

.tools-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-bottom: 48px;
}

.tool-card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 24px;
  transition: var(--transition-spring);
  position: relative;
  overflow: hidden;
}

.tool-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--gradient-primary);
  opacity: 0;
  transition: var(--transition);
}

.tool-card:hover {
  transform: translateY(-4px);
  border-color: rgba(129, 140, 248, 0.2);
  box-shadow: var(--shadow-glow);
}

.tool-card:hover::before {
  opacity: 1;
}

.tool-icon {
  font-size: 2.25rem;
  margin-bottom: 14px;
}

.tool-name {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 6px;
  color: var(--text-primary);
}

.tool-description {
  color: var(--text-muted);
  font-size: 0.8125rem;
  line-height: 1.5;
}

.tool-status {
  position: absolute;
  top: 14px;
  right: 14px;
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 4px 10px;
  background: rgba(129, 140, 248, 0.06);
  border: 1px solid rgba(129, 140, 248, 0.15);
  border-radius: 100px;
  font-size: 0.6875rem;
  color: var(--text-muted);
  font-weight: 500;
  letter-spacing: 0.01em;
}

.tools-footer {
  text-align: center;
  padding-top: 32px;
  border-top: 1px solid var(--border-subtle);
}

.tools-footer p {
  color: var(--text-muted);
  font-size: 0.9375rem;
}

@media (max-width: 1024px) {
  .tools-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .tools-grid {
    grid-template-columns: 1fr;
  }
}
</style>
