<template>  
    <div class="container">
      <div style="width: 40%" class="card">
        <el-form ref="user" :model="data.user" label-width="100px" style="padding: 20px">
          <!-- 固定头像 -->
          <el-form-item label="头像">
            <img src="@/assets/imgs/user.jpg" alt="头像" class="avatar-fixed" />
          </el-form-item>
          <!-- 用户ID -->
          <el-form-item label="用户ID">
            <el-input disabled v-model="data.user.id"></el-input>
          </el-form-item>
          <!-- 用户名 -->
          <el-form-item label="用户名">
            <el-input disabled v-model="data.user.account"></el-input>
          </el-form-item>
          <!-- 姓名 -->
          <el-form-item label="姓名">
            <el-input v-model="data.user.name" placeholder="请输入姓名"></el-input>
          </el-form-item>
          <!-- 用户状态 -->
          <el-form-item label="用户状态">
            <el-input disabled :value="data.user.enabled ? '已启用' : '已禁用'"></el-input>
          </el-form-item>
          <!-- 开户时间 -->
          <el-form-item label="开户时间">
            <el-input disabled v-model="data.user.createdAt"></el-input>
          </el-form-item>
          <!-- 角色描述，多行显示 -->
          <el-form-item label="角色描述">
            <div v-if="data.user.roles && data.user.roles.length">
              <div v-for="role in data.user.roles" :key="role.id">
                {{ role.description }}
              </div>
            </div>
            <div v-else>无角色信息</div>
          </el-form-item>
          <div style="text-align: center">
            <el-button type="primary" @click="update">保 存</el-button>
          </div>
        </el-form>
      </div>
    </div>
  </template>
  
  <script setup>
  import { reactive, onMounted } from "vue";
  import request from "@/utils/request.js";
  import { ElMessage } from "element-plus";
  
  const baseUrl = import.meta.env.VITE_BASE_URL;
  
  // 初始化时先从 localStorage 中读取已有的用户数据（如果有的话）
  const data = reactive({
    user: JSON.parse(localStorage.getItem('xm-user') || '{}')
  });
  
  const token = localStorage.getItem('token') || '';
  
  // 在页面初始化时，根据 localStorage 中存储的 userId 获取用户详情
  onMounted(() => {
    const userId = localStorage.getItem('userId');
    console.log("当前用户ID:", userId);
    if (userId) {
      request.get('http://localhost:9999/api/user/userdetail', {
        params: { userId: userId },
        headers: {
          Authorization: `Bearer ${token}`,
        },
      }).then(res => {
        if (res.status === 'success') {
          data.user = res.data;
          console.log("获取的用户详情:", res.data);
        } else {
          ElMessage.error('获取用户详情失败: ' + res.message);
        }
      }).catch(error => {
        console.error("获取用户详情请求失败:", error);
        ElMessage.error('请求失败');
      });
    } else {
      console.log("localStorage 中未存储 userId");
    }
  });
  
  const emit = defineEmits(['updateUser']);
  const update = () => {
    let url = data.user.role === 'ADMIN' ? '/admin/update' : '/teacher/update';
    request.put(url, data.user).then(res => {
      if (res.code === '200') {
        ElMessage.success('保存成功');
        localStorage.setItem('xm-user', JSON.stringify(data.user));
        emit('updateUser');
      } else {
        ElMessage.error(res.msg);
      }
    });
  };
  </script>
  
  <style scoped>
  .container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }
  
  .avatar-fixed {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    display: block;
    margin: 0 auto;
  }
  </style>
  