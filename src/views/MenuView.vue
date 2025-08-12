<template>
  <div class="tesla-app">
    <!-- 顶部栏 -->
    <div class="top-bar">
      <button class="icon-button back-button" @click="goBack">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#fff">
          <path d="M15 6l-6 6 6 6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
      <span class="page-title">菜单</span>
      <button class="icon-button help-button">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#fff">
          <circle cx="12" cy="12" r="10" stroke-width="2"/>
          <path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          <circle cx="12" cy="17" r="0.5" fill="#fff"/>
        </svg>
      </button>
    </div>

    <!-- 用户信息栏 -->
    <div class="user-info-bar">
      <div class="user-avatar">
        <img src="../assets/status_model-87fefb5a.png" alt="用户头像" />
      </div>
      <div class="user-details">
        <div class="user-name">斯克 马</div>
        <div class="user-email">*****@tesla.com</div>
      </div>
      <div class="profile-arrow-container">
        <button class="icon-button profile-arrow">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#666">
            <path d="M9 6l6 6-6 6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- 礼券和福利信息 -->
    <div class="rewards-bar">
      <button class="rewards-item">
        <div class="rewards-info">
          <div class="rewards-title">我的礼券</div>
          <div class="rewards-detail">
            <span class="rewards-count">0</span>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#666">
              <path d="M9 6l6 6-6 6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
        </div>
      </button>
      <div class="rewards-divider"></div>
      <button class="rewards-item">
        <div class="rewards-info">
          <div class="rewards-title">更多福利</div>
          <div class="rewards-detail">
            <span class="rewards-action">前往领取</span>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#666">
              <path d="M9 6l6 6-6 6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
        </div>
      </button>
    </div>

    <!-- 菜单页面的具体内容 -->
    <div class="menu-content">
      <div class="menu-section">
        <!-- 图片网格替换原有按钮 -->
        <div class="image-grid">
          <div class="image-item" @click="navigateTo('/route1')">
            <img src="../assets/2.1.jpg" alt="图片2.1" />
          </div>
          <div class="image-item" @click="navigateTo('/route2')">
            <img src="../assets/2.2.jpg" alt="图片2.2" />
          </div>
          <div class="image-item" @click="navigateTo('/route3')">
            <img src="../assets/2.3.jpg" alt="图片2.3" />
          </div>
          <div class="image-item" @click="navigateTo('/route4')">
            <img src="../assets/2.4.jpg" alt="图片2.4" />
          </div>
          <div class="image-item" @click="navigateTo('/route5')">
            <img src="../assets/2.5.jpg" alt="图片2.5" />
          </div>
          <div class="image-item" @click="navigateTo('/route6')">
            <img src="../assets/2.6.jpg" alt="图片2.6" />
          </div>
          <div class="image-item" @click="navigateTo('/route7')">
            <img src="../assets/2.7.jpg" alt="图片2.7" />
          </div>
        </div>
      </div>

      <!-- 版本信息和备案号 -->
      <div class="app-info">
        <div class="version-info">
          <span class="info-label">应用程序版本</span>
          <span class="info-value">4.46.6-3411版</span>
        </div>
        <div class="icp-info">
          <span class="info-label">ICP备案号</span>
          <span class="info-value">沪ICP备2021004806号-2A</span>
        </div>
        <div class="footer-links">
          <a href="#" class="footer-link">隐私和法律</a>
          <a href="#" class="footer-link">致谢</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MenuView',
  methods: {
    goBack() {
      this.$router.push('/');
    },
    navigateTo(route) {
      console.log('将导航至:', route);
      // 实际路由导航先注释掉，仅占位
      // this.$router.push(route);
    }
  }
};
</script>

<style scoped>
.tesla-app {
  background: #181818;
  color: #fff;
  min-height: 750px;
  width: 350px;
  height: 750px;
  font-family: 'Helvetica Neue', Arial, sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 32px auto;
  position: relative;
  box-shadow: 0 0 24px #000a;
  border-radius: 32px;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: none;
}

.top-bar {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px;
  position: relative;
}

.icon-button {
  background: none;
  border: none;
  padding: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0.9;
  transition: opacity 0.2s;
}

.icon-button:hover {
  opacity: 1;
}

.back-button {
  padding-left: 20px;
}

.help-button {
  padding-right: 20px;
}

.page-title {
  color: #fff;
  font-weight: bold;
  font-size: 1.2em;
  flex: 1;
  text-align: center;
}

.user-info-bar {
  width: 100%;
  display: flex;
  align-items: center;
  
  background: #181818;
  margin-top: 8px;
  cursor: pointer;
}

.user-avatar {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  overflow: hidden;
  background: #181818;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16px;
  margin-left: 20px;
}

.user-avatar img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.user-details {
  flex: 1;
  text-align: left;
}

.user-name {
  color: #fff;
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 4px;
}

.user-email {
  color: #888;
  font-size: 14px;
}

.profile-arrow-container {
  margin-left: auto;
}

.profile-arrow {
  padding-right: 20px;
}

.rewards-bar {
  width: 100%;
  display: flex;
  margin-top: 1px;
  background: #222;
}

.rewards-item {
  flex: 1;
  background: #181818;
  border: none;
  padding: 16px 24px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.rewards-item:hover {
  background: #2a2a2a;
}

.rewards-info {
  text-align: left;
}

.rewards-title {
  color: #666;
  font-size: 15px;
  margin-bottom: 4px;
}

.rewards-detail {
  display: flex;
  align-items: center;
  gap: 4px;
  color: #666;
  font-size: 14px;
}

.rewards-count {
  color: #fff;
}

.rewards-action {
  color: #fff;
}

.rewards-divider {
  width: 1px;
  background: #333;
  margin: 16px 0;
}

.menu-content {
  width: 100%;
  padding: 20px;
}

.menu-section {
  margin-bottom: 30px;
}

/* 新增图片网格样式 */
.image-grid {
  display: flex;
  flex-direction: column;
  background: #222;
  border-radius: 12px;
  overflow: hidden;
  
}

.image-item {
  width: 100%;
  cursor: pointer;
  transition: transform 0.2s, opacity 0.2s;
  border-radius: 8px;
  overflow: hidden;
}

.image-item:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

.image-item img {
  width: 100%;
  height: auto;
  display: block;
}

.app-info {
  padding: 0 20px 30px 20px;
}

.version-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.icp-info {
  display: flex;
  justify-content: space-between;
  color: #666;
  font-size: 14px;
  margin-bottom: 16px;
}

.info-label {
  color: #fff;
  font-size: 14px;
}

.info-value {
  color: #666;
  font-size: 14px;
}

.back-arrow {
  font-size: 20px;
  color: #fff;
}

.footer-links {
  display: flex;
  flex-direction: row;
  gap: 10px;
}

.footer-link {
  color: #666;
  text-decoration: underline;
  font-size: 14px;
}
</style>
