<template>  
  <div class="manager-container">
    <div class="manager-header">
      <div class="manager-header-left">
        <img src="@/assets/imgs/image.png" alt="" style="margin-left: 20px;">
        <!-- <div style="color:#00E5EE; font-size:18px; margin-left: 10px;">Inspection</div> -->
        <div style="color:black; font-size:18px; font-weight: bold; margin-left: 10px;">Inspection</div>
      </div>
      <div class="manager-header-center">
        <el-breadcrumb separator="/">
          <el-breadcrumb-item :to="{ path: '/manager/home' }">零件缺陷检测系统</el-breadcrumb-item>
          <el-breadcrumb-item>{{ router.currentRoute.value.meta.name }}</el-breadcrumb-item>
        </el-breadcrumb>
      </div>
      <div class="manager-header-right">
        <el-dropdown style="cursor: pointer">
          <div style="padding-right: 20px; display: flex; align-items: center">
            <img style="width: 40px; height: 40px; border-radius: 50%;" src="@/assets/imgs/1.png" alt="">
            <span style="margin-left: 5px">{{ data.user.name }}</span>
            <el-icon color="#fff"><arrow-down /></el-icon>
          </div>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item @click="router.push('/manager/person')">个人资料</el-dropdown-item>
              <el-dropdown-item @click="router.push('/manager/password')">修改密码</el-dropdown-item>
              <el-dropdown-item @click="logout">退出登录</el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>
    </div>
    <!-- 下面部分开始 -->
    <div style="display: flex">
      <div class="manager-main-left">
        <el-menu :default-active="router.currentRoute.value.path"
                 :default-openeds="[]"
                 router>
          <!-- 数据统计只有 roleId 为 1 时可见 -->
          <el-menu-item v-if="isRole1" index="/manager/home">
            <el-icon><HomeFilled /></el-icon>
            <span>数据统计</span>
          </el-menu-item>
          <el-menu-item index="/manager/dashboard">
            <el-icon><Odometer /></el-icon>
            <span>图像检测</span>
          </el-menu-item>
          <el-menu-item index="/manager/admin">
            <el-icon><Odometer /></el-icon>
            <span>图片识别记录</span>
          </el-menu-item>
          <el-sub-menu index="1">
            <template #title>
              <el-icon><Menu /></el-icon>
              <span>审核模块</span>
            </template>
            <el-menu-item index="/manager/checking">待审核记录</el-menu-item>
            <el-menu-item index="/manager/checked">已审核记录</el-menu-item>
            <el-menu-item index="/manager/personal_checked">个人审核记录</el-menu-item>
          </el-sub-menu>
          <el-sub-menu index="2">
            <template #title>
              <el-icon><Menu /></el-icon>
              <span>缺陷类型模块</span>
            </template>
            <el-menu-item index="/manager/defect">缺陷类型</el-menu-item>
          </el-sub-menu>
          <!-- 用户模块只有 roleId 为 1 时可见 -->
          <el-sub-menu v-if="isRole1" index="3">
            <template #title>
              <el-icon><Menu /></el-icon>
              <span>用户模块</span>
            </template>
            <el-menu-item index="/manager/get_users">用户查询</el-menu-item>
            <el-menu-item index="/manager/get_roles">角色查询</el-menu-item>
          </el-sub-menu>
          <el-menu-item index="/manager/teacher">
            <el-icon><Odometer /></el-icon>
            <span>个人信息</span>
          </el-menu-item>
        </el-menu>
      </div>
      <div class="manager-main-right">
        <RouterView @updateUser="updateUser" />
      </div>
    </div>
    <!-- 下面部分结束 -->
  </div>
</template>

<script setup>
import { ref, computed, reactive } from "vue";
import router from "@/router/index.js";
import { ElMessage } from "element-plus";

// 使用 ref 包装 localStorage 中的 roleId，使其具备响应式
const storedRoleId = ref(localStorage.getItem('userId'));

// computed 计算属性：只有当 roleId 为 "1" 时，返回 true
const isRole1 = computed(() => storedRoleId.value === '1');

const data = reactive({
  user: {
    id: 1,
    name: "LLL",
    avatar: "@/assets/imgs/用户.png",
    role: "ADMIN"
  }
});

const logout = () => {
  // 直接跳转到登录页面，无需清除 localStorage
  router.push('/login');
};

const updateUser = () => {
  // 示例：更新用户数据
  data.user = {
    id: 1,
    name: "张三",
    avatar: "./assets/imgs/user.png",
    role: "ADMIN"
  };
};

if (!data.user.id) {
  router.push('/login');
  ElMessage.error('请登录！');
}
</script>

<style scoped>
@import "@/assets/css/manager.css";
.manager-main-right {
  padding: 25px; /* 控制上下左右内边距 */
  margin-top: 0px; /* 加大与 header 的间距 */
  margin-left: 0px;
  width: 100%;
  box-sizing: border-box;
}

</style>
