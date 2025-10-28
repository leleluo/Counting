<template>
    <div class="page-container">
      <!-- 顶部操作按钮 -->
      <div class="backup-buttons">
        <el-button type="primary" @click="createBackup">创建系统备份</el-button>
        <el-button type="success" @click="downloadBackup">下载系统备份</el-button>
        <el-button type="danger" @click="deleteBackup">删除系统备份</el-button>
      </div>
      <!-- 下方显示整屏图片 -->
      <div class="image-container">
        <img src="@/assets/imgs/系统.png" alt="系统" class="full-img" />
      </div>
    </div>
  </template>
    
  <script setup>
  import { reactive, ref } from 'vue';
  import request from "@/utils/request.js";
  import { ElMessage } from "element-plus";
  
  const token = localStorage.getItem('token') || '';
  // 备份文件名称（存储在 localStorage 中）
  const backupName = ref(localStorage.getItem('backupName') || '');
  
  // 创建系统备份
  function createBackup() {
    request.post('http://localhost:9999/api/backup/create', {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    })
    .then(res => {
      if (res.status === 'success') {
        backupName.value = res.data;
        localStorage.setItem('backupName', res.data);
        ElMessage.success(`已备份：${res.data}`);
      } else {
        ElMessage.error('创建备份失败');
      }
    })
    .catch(error => {
      console.error("创建备份请求失败:", error);
      ElMessage.error('请求失败');
    });
  }
  
  // 下载系统备份
  function downloadBackup() {
    if (!backupName.value) {
      ElMessage.error('暂无备份文件');
      return;
    }
    const url = `http://localhost:9999/api/backup/download?filename=${encodeURIComponent(backupName.value)}`;
    request.get(url, {
      responseType: 'blob',
      headers: {
        Authorization: `Bearer ${token}`,
      },
    })
    .then(res => {
      let blob;
      if (res.data instanceof Blob) {
        blob = res.data;
      } else {
        blob = new Blob([res], { type: 'application/zip' });
      }
      const downloadUrl = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = downloadUrl;
      a.download = backupName.value;
      document.body.appendChild(a);
      a.click();
      a.remove();
      window.URL.revokeObjectURL(downloadUrl);
    })
    .catch(error => {
      console.error("下载备份请求失败:", error);
      ElMessage.error('请求失败');
    });
  }
  
  // 删除系统备份
  function deleteBackup() {
    if (!backupName.value) {
      ElMessage.error('暂无备份文件');
      return;
    }
    const url = `http://localhost:9999/api/backup/delete?filename=${encodeURIComponent(backupName.value)}`;
    request.delete(url, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    })
    .then(res => {
      if (res.status === 'success') {
        ElMessage.success(`备份文件 ${backupName.value} 已删除`);
        backupName.value = '';
        localStorage.removeItem('backupName');
      } else {
        ElMessage.error('删除备份失败');
      }
    })
    .catch(error => {
      console.error("删除备份请求失败:", error);
      ElMessage.error('请求失败');
    });
  }
  </script>
    
  <style scoped>
  /* 整个页面容器 */
  .page-container {
    display: flex;
    flex-direction: column;
    height: 100vh;
  }
  
  /* 顶部按钮区域 */
  .backup-buttons {
    display: flex;
    justify-content: center;
    width: 100%;
    background-color: #f0f9eb; /* 浅绿色背景 */
    padding: 10px;
    border-radius: 8px;
    margin-bottom: 10px;
  }
  
  .backup-buttons .el-button {
    width: 150px;          /* 固定宽度 */
    height: 60px;
    font-size: 18px;
    margin: 0 30px;        /* 左右间距 */
  }
  
  /* 下方图片区域 */
  .image-container {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
  }
  
  .full-img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
  }
  </style>
  