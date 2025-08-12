<template>
  <div id="app">
    <router-view></router-view>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style scoped>
/* 手机模拟器宽度适配 */
/* 手机模拟器宽度适配，圆角设计 */
/* 支持滚动查看全部内容 */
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
  scrollbar-width: none; /* Firefox */
}

.tesla-app.show-dropdown {
  overflow: hidden;
  position: relative;
  height: 750px;
}
.tesla-app::-webkit-scrollbar {
  display: none;
}
/* 顶部栏样式，车名左侧留更大间距 */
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
/* 车名整体离左边更远，车名和下拉箭头靠近 */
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
/* 下拉框浮层覆盖顶部内容但不影响下方内容 */
/* 下拉框样式 */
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

/* 下拉动画 */
.dropdown-enter-active, .dropdown-leave-active {
  transition: all 0.2s ease;
}

.dropdown-enter-from, .dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
/* 顶部车辆状态区样式 */
.car-status {
  width: 100%;
  margin-top: 8px;
  text-align: left;
  padding: 0 18px;
}
.car-status-row {
  display: flex;
  align-items: center;
  margin-top: 8px;
}
.battery-icon {
  width: 38px;
  height: 18px;
  margin-right: 0px;
  margin-bottom: 0px;
}
.car-mileage {
  color: #fff;
  font-size: 1.1em;
  font-weight: bold;
}
/* 主体车图和xz图样式 */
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
/* 按钮一行一个，宽度与页面一致 */
.quick-actions {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 0;
  margin: 24px 0 0 0;
  padding: 0 18px;
}
.quick-actions > button {
  background: #181818;
  border: none;
  border-radius: 12px;
  color: #fff;
  padding: 14px 20px;
  width: 100%;
  margin: 0 0 8px 0;
  display: flex;
  flex-direction: row;
  align-items: center;
  font-size: 1em;
  cursor: pointer;
  transition: background 0.2s;
  position: relative;
}

.quick-actions .button-content {
  display: flex;
  align-items: center;
  gap: 12px;
}

.quick-actions button:hover {
  background: #222;
}

.quick-actions img {
  width: 28px;
  height: 28px;
  object-fit: contain;
}

.quick-actions button svg {
  position: absolute;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
}
/* 车辆控制按钮一行一个 */
.car-controls {
  display: none;
}
/* 页脚放进模拟器页面内 */
/* 页脚在按钮区最底端 */
.bottom-nav {
  width: 100%;
  background: #181818;
  padding: 24px;
  z-index: 20;
  border-radius: 0 0 32px 32px;
  margin-top: auto;
  margin-left: 0px;
  margin-right: 0px;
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
  padding: 6px 12px;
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
/* 下拉动画 */
.dropdown-enter-active, .dropdown-leave-active {
  transition: all 0.3s cubic-bezier(.25,.8,.25,1);
}
.dropdown-enter, .dropdown-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
</style>
