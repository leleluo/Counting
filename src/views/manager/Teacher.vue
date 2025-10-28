<template>
  <div class="container">
    <!-- 备份按钮区域 -->
    <div class="backup-btn-container">
      <el-button type="primary" @click="handleBackupProcess">
        下载系统备份
      </el-button>
    </div>
    <!-- 用户详情卡片 -->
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
import { reactive, ref, onMounted } from 'vue';
import request from "@/utils/request.js";
import { ElMessage } from "element-plus";

const token = localStorage.getItem('token') || '';
const backupName = ref(localStorage.getItem('backupName') || '');

// 创建系统备份，返回 Promise
function createBackup() {
  return request.post('http://localhost:9999/api/backup/create', {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })
  .then(res => {
    if (res.status === 'success') {
      backupName.value = res.data;
      localStorage.setItem('backupName', res.data);
      ElMessage.success(`已备份：${res.data}`);
      return res.data;
    } else {
      ElMessage.error('创建备份失败');
      return Promise.reject('创建备份失败');
    }
  })
  .catch(error => {
    console.error("创建备份请求失败:", error);
    ElMessage.error('请求失败');
    return Promise.reject(error);
  });
}

// 下载系统备份，返回 Promise
function downloadBackup() {
  if (!backupName.value) {
    ElMessage.error('暂无备份文件');
    return Promise.reject('暂无备份文件');
  }
  const url = `http://localhost:9999/api/backup/download?filename=${encodeURIComponent(backupName.value)}`;
  return request.get(url, {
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
    return true;
  })
  .catch(error => {
    console.error("下载备份请求失败:", error);
    ElMessage.error('请求失败');
    return Promise.reject(error);
  });
}

// 删除系统备份，返回 Promise
function deleteBackup() {
  if (!backupName.value) {
    ElMessage.error('暂无备份文件');
    return Promise.reject('暂无备份文件');
  }
  const url = `http://localhost:9999/api/backup/delete?filename=${encodeURIComponent(backupName.value)}`;
  return request.delete(url, {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })
  .then(res => {
    if (res.status === 'success') {
      ElMessage.success(`备份文件 ${backupName.value} 已删除`);
      backupName.value = '';
      localStorage.removeItem('backupName');
      return true;
    } else {
      ElMessage.error('删除备份失败');
      return Promise.reject('删除备份失败');
    }
  })
  .catch(error => {
    console.error("删除备份请求失败:", error);
    ElMessage.error('请求失败');
    return Promise.reject(error);
  });
}

// 新增函数，顺序调用创建、下载、删除备份操作
async function handleBackupProcess() {
  try {
    await createBackup();
    await downloadBackup();
    await deleteBackup();
  } catch (error) {
    console.error("备份流程失败:", error);
    // 各个步骤内已有错误提示
  }
}

// 用户信息部分
const data = reactive({
  user: JSON.parse(localStorage.getItem('xm-user') || '{}')
});

// 初始化时根据 localStorage 中的 userId 获取用户详情
onMounted(() => {
  const userId = localStorage.getItem('userId');
  console.log("当前用户ID:", userId);
  if (userId) {
    request.get('http://localhost:9999/api/user/userdetail', {
      params: { userId },
      headers: { Authorization: `Bearer ${token}` }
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
  flex-direction: column;
  align-items: center;
  padding-top: 40px;
}

.backup-btn-container {
  margin-bottom: 20px;
}

.card {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  background: #fff;
}

.avatar-fixed {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  display: block;
  margin: 0 auto;
}
</style>
