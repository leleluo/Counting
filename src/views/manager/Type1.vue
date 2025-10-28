<template>
    <div>
      <!-- 新增备份操作按钮 -->
      <div class="backup-buttons">
        <el-button type="primary" @click="createBackup">创建系统备份</el-button>
        <el-button type="success" @click="downloadBackup">下载系统备份</el-button>
        <el-button type="danger" @click="deleteBackup">删除系统备份</el-button>
      </div>
  
      <div class="card" style="margin-bottom: 5px">
        <el-input v-model="data.id" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入项目ID查询"></el-input>
        <el-input v-model="data.productionBatch" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入生产批次查询"></el-input>
        <el-button type="info" plain @click="reload">查询</el-button>
        <el-button type="warning" plain style="margin: 0 10px" @click="reset">重置</el-button>
      </div>
    
      <div class="card" style="margin-bottom: 5px" v-if="data.user.role === 'TEACHER'">
        <el-button type="primary" plain @click="handleAdd">新增</el-button>
      </div>
    
      <div class="card" style="margin-bottom: 5px">
        <el-table stripe :data="data.tableData">
          <el-table-column prop="id" label="ID" />
          <el-table-column prop="employeeId" label="员工ID" />
          <el-table-column prop="productionTime" label="生产时间" />
          <el-table-column prop="productionBatch" label="生产批次" />
          <el-table-column prop="uploadTime" label="上传时间" />
          <el-table-column prop="originalImage" label="原始图片">
            <template v-slot="scope">
              <img :src="scope.row.originalImage" alt="Original" width="100" />
            </template>
          </el-table-column>
          <el-table-column prop="processedImage" label="处理后图片">
            <template v-slot="scope">
              <img :src="scope.row.processedImage" alt="Processed" width="100" />
            </template>
          </el-table-column>
          <el-table-column label="缺陷类型">
            <template v-slot="scope">
              <div v-for="defect in scope.row.defectTypes" :key="defect.defectTypeId">
                {{ defect.defectName }}: {{ defect.description }}
              </div>
            </template>
          </el-table-column>
        </el-table>
      </div>
    
      <div class="card" v-if="data.total && !data.isSearchActive">
        <el-pagination @current-change="load" background layout="prev, pager, next" :page-size="data.pageSize" v-model:current-page="data.pageNum" :total="data.total" />
      </div>
    </div>
  </template>
    
  <script setup>
  import { onMounted, reactive, ref } from 'vue';
  import request from "@/utils/request.js";
  import { ElMessage } from "element-plus";
  
  const token = localStorage.getItem('token') || '';
  const data = reactive({
    user: JSON.parse(localStorage.getItem('xm-user') || '{}'),
    tableData: [],
    pageNum: 1,
    pageSize: 10,
    total: 0,
    id: null,
    productionBatch: null,
    isSearchActive: false, // 用于标识是否处于搜索状态
  });
  
  // 备份文件名称（存储在 localStorage 中）
  const backupName = ref(localStorage.getItem('backupName') || '');
  
  // 创建系统备份，调用后端接口，并保存返回的 zip 文件名称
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
  
  // 下载系统备份，调用后端接口传递 filename 参数，接收到后端返回的 zip 文件后直接下载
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
      console.log("后端返回内容:", res);
      let blob;
      if (res.data instanceof Blob) {
        blob = res.data;
      } else {
        blob = new Blob([res.data], { type: 'application/zip' });
      }
      const downloadUrl = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = downloadUrl;
      a.download = backupName.value; // 下载文件名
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
  
  // 删除系统备份，向后端接口发送 token 和 string 类型的 filename 参数
  // 如果后端成功响应，则以消息形式显示“备份文件 xxx 已删除”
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
  
  const reload = () => {
    const params = {
      pageNum: data.pageNum.toString(),
      pageSize: data.pageSize.toString(),
      id: data.id || '',
      productionBatch: data.productionBatch || '',
    };
    data.isSearchActive = data.id || data.productionBatch ? true : false;
    
    request.get('/api/upload/records', {
      params,
      headers: {
        Authorization: `Bearer ${token}`,
      },
    }).then(res => {
      if (res.status === 'success') {
        if (res.data.records && res.data.records.length > 0) {
          data.tableData = res.data.records.filter(record => {
            return (data.id ? record.id === data.id : true) && 
                   (data.productionBatch ? record.productionBatch === data.productionBatch : true);
          });
          data.total = res.data.total;
        } else {
          data.tableData = [];
          data.total = 0;
        }
        data.pageNum = res.data.current || 1;
      } else {
        ElMessage.error('加载数据失败');
      }
    }).catch(error => {
      console.error("API 请求失败:", error);
      ElMessage.error('请求失败');
    });
  };
  
  const reset = () => {
    data.id = null;
    data.productionBatch = null;
    data.isSearchActive = false;
    load();
  };
  
  const load = () => {
    const params = {
      pageNum: data.pageNum.toString(),
      pageSize: data.pageSize.toString(),
      id: data.id || '',
      productionBatch: data.productionBatch || '',
    };
    request.get('/api/upload/records', {
      params,
      headers: {
        Authorization: `Bearer ${token}`,
      },
    }).then(res => {
      if (res.status === 'success') {
        if (res.data.records && res.data.records.length > 0) {
          data.tableData = res.data.records;
          data.total = res.data.total;
        } else {
          data.tableData = [];
          data.total = 0;
        }
        data.pageNum = res.data.current || 1;
      } else {
        ElMessage.error('加载数据失败');
      }
    }).catch(error => {
      console.error("API 请求失败:", error);
      ElMessage.error('请求失败');
    });
  };
  
  onMounted(() => {
    load();
  });
  </script>
    
  <style scoped>
  .backup-buttons {
    display: flex;
    width: 100%;
    margin-bottom: 10px;
    /* 清新配色背景，可选 */
    background-color: #f0f9eb;
    padding: 10px;
    border-radius: 8px;
  }
  
  .backup-buttons .el-button {
    flex: 1;
    margin-right: 10px;
    height: 60px;
    font-size: 18px;
    /* 如果需要进一步自定义按钮颜色，可以通过覆盖 CSS 变量或者内联样式 */
  }
  
  /* 去除最后一个按钮右侧间距 */
  .backup-buttons .el-button:last-child {
    margin-right: 0;
  }
  </style>
  