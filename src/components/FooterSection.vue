<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-brand">
          <div class="footer-logo">
            <span class="logo-icon">AI</span>
            <span class="logo-text">工具集合</span>
          </div>
          <p class="footer-description">
            让 AI 触手可及，汇聚最实用的 AI 工具
          </p>
        </div>
        
        <div class="footer-links">
          <div class="footer-column">
            <h4>导航</h4>
            <ul>
              <li><a href="#home">首页</a></li>
              <li><a href="#about">关于我们</a></li>
              <li><a href="#features">核心功能</a></li>
            </ul>
          </div>
          
          <div class="footer-column">
            <h4>工具</h4>
            <ul>
              <li><a href="#ai-tools">AI 工具</a></li>
              <li><a href="#fun-tools">趣味工具</a></li>
            </ul>
          </div>
          
          <div class="footer-column">
            <h4>趣味测试</h4>
            <ul>
              <li><a href="https://yusenju.cn/wbti/" target="_blank">WBTI</a></li>
              <li><a href="https://yusenju.cn/internet-waste/" target="_blank">互联网废物检测</a></li>
            </ul>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <div class="footer-bottom-left">
          <p>&copy; 2026 AI 工具集合. All rights reserved.</p>
          <p class="icp"><a href="https://beian.miit.gov.cn/" target="_blank" rel="nofollow">湘ICP备2026014543号</a></p>
        </div>
        <p class="footer-tech">Made with ❤️ using Vue 3 + Vite</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--bg-card);
  border-top: 1px solid var(--border-subtle);
  padding: 56px 0 28px;
}

.footer-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 80px;
  margin-bottom: 44px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  font-size: 1.125rem;
  margin-bottom: 14px;
}

.logo-icon {
  background: var(--gradient-primary);
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 700;
}

.footer-description {
  color: var(--text-muted);
  font-size: 0.875rem;
  max-width: 240px;
  line-height: 1.6;
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
}

.footer-column h4 {
  font-size: 0.875rem;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--text-primary);
  letter-spacing: 0.01em;
}

.footer-column ul {
  list-style: none;
}

.footer-column li {
  margin-bottom: 10px;
}

.footer-column a {
  color: var(--text-muted);
  font-size: 0.875rem;
  transition: var(--transition);
}

.footer-column a:hover {
  color: var(--primary);
}

.footer-bottom {
  padding-top: 28px;
  border-top: 1px solid var(--border-subtle);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.footer-bottom-left {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.footer-bottom p {
  color: var(--text-faint);
  font-size: 0.8125rem;
}

.footer-bottom .icp a {
  color: var(--text-faint);
  transition: var(--transition);
}

.footer-bottom .icp a:hover {
  color: var(--primary);
}

.footer-tech {
  display: flex;
  align-items: center;
  gap: 5px;
}

@media (max-width: 968px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .footer-links {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .footer-links {
    grid-template-columns: 1fr;
    gap: 28px;
  }
  
  .footer-bottom {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
}
</style>
