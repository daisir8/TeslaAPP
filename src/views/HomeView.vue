<template>
  <div class="home">
    <div :class="['tesla-app', { 'show-dropdown': showDropdown }]">
      <!-- 顶部车辆名和下拉箭头 -->
      <div class="top-bar">
        <div class="car-title-block">
          <div class="car-title-row">
            <span class="car-title">{{ showDropdown ? '产品' : carName }}</span>
            <span class="dropdown-arrow" @click="toggleDropdown">
              <svg v-if="!showDropdown" width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M7 10l5 5 5-5" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
              <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M7 14l5-5 5 5" stroke="#fff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </span>
          </div>
          <img src="../assets/batter.png" alt="电池" class="top-battery-img" />
        </div>
        <div class="top-right-icons">
          <button class="icon-button">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#fff">
              <path d="M4 6h16a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-2l-4 4-4-4H4a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2z" stroke-width="2" stroke-linejoin="round"/>
              <circle cx="8" cy="12" r="1" fill="#fff"/>
              <circle cx="12" cy="12" r="1" fill="#fff"/>
              <circle cx="16" cy="12" r="1" fill="#fff"/>
            </svg>
          </button>
          <button class="icon-button" @click="goToMenu">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#fff">
              <path d="M3 12h18M3 6h18M3 18h18" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- 下拉框产品列表 -->
      <transition name="dropdown">
        <div v-if="showDropdown" class="product-dropdown-overlay" @click.stop>
          <div class="product-dropdown">
            <div v-for="product in products" :key="product.name" class="product-row">
              <div class="product-info">
                <span class="product-name">{{ product.name }}</span>
                <span class="product-mileage">{{ product.mileage }} km</span>
              </div>
              <img :src="product.img" class="product-img" alt="车辆" />
            </div>
            <div class="add-product-row">
              <span class="add-product">+ 添加产品</span>
            </div>
          </div>
        </div>
      </transition>

      <!-- 顶部车辆状态（收起时显示） -->
      <div class="car-status" >
        <img src="../assets/status_model-87fefb5a.png" alt="车辆主体" class="car-image-main" />
        <img src="../assets/xz.png" alt="车辆" class="car-image-xz" />
      </div>

      <!-- 图片网格替代原有按钮区 -->
      <div class="image-grid">
        <div class="image-item" @click="navigateTo('/route1')">
          <img src="../assets/1.jpg" alt="图片1" />
        </div>
        <div class="image-item" @click="navigateTo('/route2')">
          <img src="../assets/2.jpg" alt="图片2" />
        </div>
        <div class="image-item" @click="navigateTo('/route3')">
          <img src="../assets/3.jpg" alt="图片3" />
        </div>
        <div class="image-item" @click="navigateTo('/route4')">
          <img src="../assets/4.jpg" alt="图片4" />
        </div>
        <div class="image-item" @click="navigateTo('/route5')">
          <img src="../assets/5.jpg" alt="图片5" />
        </div>
        <div class="image-item" @click="navigateTo('/route6')">
          <img src="../assets/6.jpg" alt="图片6" />
        </div>
        <div class="image-item" @click="navigateTo('/route7')">
          <img src="../assets/7.jpg" alt="图片7" />
        </div>
        <div class="image-item" @click="navigateTo('/route8')">
          <img src="../assets/8.jpg" alt="图片8" />
        </div>
        <div class="image-item" @click="navigateTo('/route9')">
          <img src="../assets/9.jpg" alt="图片9" />
        </div>
        <div class="image-item" @click="navigateTo('/route10')">
          <img src="../assets/10.jpg" alt="图片10" />
        </div>
        <div class="image-item-1">
          <img src="../assets/11.jpg" alt="图片11" />
        </div>
      </div>

      <!-- 底部导航区域 -->
      <div class="bottom-nav">
        <div class="car-info">
          <p class="car-mileage">15,836 km</p>
          <p class="car-vin">VIN：LRW*************</p>
          <div class="software-info">
            <p>软件：v12（2025.14.200.5 6ad9e714154c）</p>
            <p>辅助驾驶软件：v13.2.9</p>
            <a class="release-notes">发行说明</a>
          </div>
          <button class="manage-driver-btn">管理驾驶员</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "HomeView",
  data() {
    return {
      carName: "红毛豆",
      showDropdown: false,
      products: [
        { name: "红毛豆", mileage: 250, img: "/src/assets/status_model-87fefb5a.png" },
        { name: "绿毛豆", mileage: 320, img: "/src/assets/status_model-87fefb5a.png" },
        { name: "紫毛豆", mileage: 180, img: "/src/assets/status_model-87fefb5a.png" },
      ],
    };
  },
  mounted() {
    document.addEventListener("click", this.handleClickOutside);
  },
  beforeDestroy() {
    document.removeEventListener("click", this.handleClickOutside);
  },
  methods: {
    toggleDropdown(event) {
      event.preventDefault();
      event.stopPropagation();
      this.showDropdown = !this.showDropdown;
    },
    handleClickOutside(event) {
      const dropdown = document.querySelector(".product-dropdown-overlay");
      const dropdownTrigger = document.querySelector(".dropdown-arrow");
      if (this.showDropdown && 
          dropdown && 
          !dropdown.contains(event.target) && 
          !dropdownTrigger.contains(event.target)) {
        this.showDropdown = false;
      }
    },
    goToMenu() {
      this.$router.push("/menu");
    },
    navigateTo(route) {
      console.log('将导航至:', route);
      // 实际路由导航先注释掉，仅占位
      // this.$router.push(route);
      // this.$router.push(route);
    }
  },
};
</script>

<style scoped>
/* 从 App.vue 复制的样式 */
.tesla-app {
  background: #181818;
  color: #fff;
  min-height: 750px;
  width: 350px;
  height: 750px;
  font-family: "Helvetica Neue", Arial, sans-serif;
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

.tesla-app.show-dropdown {
  overflow: hidden;
  position: relative;
  height: 750px;
}

.tesla-app::-webkit-scrollbar {
  display: none;
}

.top-bar {
  width: 100%;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding: 18px 24px 0 24px;
  font-size: 1.3em;
  font-weight: bold;
  position: relative;
}

.top-right-icons {
  display: flex;
  gap: 5px;
  margin-top: 12px;
  margin-right: 20px;
}

.icon-button {
  background: none;
  border: none;
  padding: 4px;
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

.car-title-block {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  margin-left: 26px;
  margin-top: 12px;
}

.car-title-row {
  display: flex;
  align-items: center;
  gap: 0px;
}

.top-battery-img {
  width: 120px;
  margin-top: 4px;
  margin-left: -10px;
}

.car-title {
  color: #fff;
  font-weight: bold;
  font-size: 1.1em;
  margin-right: 8px;
}

.dropdown-arrow {
  cursor: pointer;
  display: flex;
  align-items: center;
}

.product-dropdown-overlay {
  position: absolute;
  top: 65px;
  left: 0;
  right: 0;
  width: 100%;
  z-index: 1000;
  pointer-events: auto;
  background: #181818;
}

.product-dropdown {
  width: 100%;
  background: #181818;
  border-radius: 0 0 18px 18px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.8);
  padding: 8px 0 8px 0;
}

.product-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  border-bottom: 1px solid #333;
  cursor: pointer;
}

.product-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
}

.product-name {
  color: #fff;
  font-weight: bold;
  font-size: 1.1em;
}

.product-mileage {
  color: #888;
  font-size: 0.9em;
}

.product-img {
  width: 80px;
  height: 45px;
  object-fit: contain;
}

.add-product-row {
  padding: 12px 24px;
  border-bottom: none;
}

.add-product {
  color: #888;
  font-size: 0.9em;
  font-weight: normal;
  cursor: pointer;
  display: block;
  text-align: left;
}

.dropdown-enter-active, .dropdown-leave-active {
  transition: all 0.2s ease;
}

.dropdown-enter-from, .dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.car-status {
  width: 100%;
  margin-top: 8px;
  text-align: left;
  padding: 0 18px;
}

.car-image-main {
  width: 100%;
  max-width: 100%;
  margin: 0 0 0px 0;
  display: block;
}

.car-image-xz {
  width: 100%;
  max-width: 100%;
  margin: 0 0 -10px 0;
  display: block;
}

/* 新增图片网格样式 */
.image-grid {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 24px 0 0 0;
  padding: 0 18px;
}

.image-item {
  background: #181818;
  border-radius: 12px;
  overflow: hidden;
  width: 100%;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.image-item-1 {
  background: #181818;
  border-radius: 12px;
  overflow: hidden;
  width: 100%;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.image-item-1 img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 12px;
}

.image-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.image-item img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 12px;
}

.bottom-nav {
  width: 100%;
  background: #181818;
  padding: 3px;
  z-index: 20;
  border-radius: 0 0 32px 32px;
  margin-top: -8px;
  margin-left: 80px;
  margin-right: 0px;
  margin-bottom: 26px;
  width: calc(100% + 36px);
}

.car-info {
  color: #fff;
  text-align: left;
}

.car-model {
  font-size: 24px;
  font-weight: 500;
  margin: 0 0 0px 0;
  font-family: 'Poor Richard', serif;
}

.car-mileage {
  font-size: 14px;
  margin: 0 0 0px 0;
  color: #888;
}

.car-vin {
  color: #888;
  font-size: 14px;
  margin: 0 0 0px 0;
}

.software-info {
  margin-bottom: 16px;
}

.software-info p {
  color: #888;
  font-size: 14px;
  margin: 0 0 0px 0;
  line-height: 1.4;
}

.release-notes {
  color: #888;
  font-size: 14px;
  text-decoration: underline;
  cursor: pointer;
  display: inline-block;
  margin-top: 0px;
}

.manage-driver-btn {
  background: #333;
  border: none;
  border-radius: 6px;
  color: #888;
  padding: 6px 6px;
  font-size: 14px;
  cursor: pointer;
  width: auto;
  transition: background-color 0.2s;
  display: inline-block;
  line-height: 1.2;
  margin-top: 8px;
  
}

.manage-driver-btn:hover {
  background: #3a3a3a;
}

.dropdown-enter-active, .dropdown-leave-active {
  transition: all 0.3s cubic-bezier(.25,.8,.25,1);
}

.dropdown-enter, .dropdown-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
</style>
