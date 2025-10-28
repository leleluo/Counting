<template>
  <div>
    <div class="card" style="margin-bottom: 5px">
      <el-input v-model="data.id" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入项目ID查询">
      </el-input>
      <el-input v-model="data.productionBatch" prefix-icon="Search" style="width: 240px; margin-right: 10px"
        placeholder="请输入生产批次查询">
      </el-input>
      <el-button type="info" plain @click="reload">查询</el-button>
      <el-button type="warning" plain style="margin: 0 10px" @click="reset">重置</el-button>
    </div>

    <div class="card" style="margin-bottom: 5px" v-if="data.user.role === 'TEACHER'">
      <el-button type="primary" plain @click="handleAdd">新增</el-button>
    </div>

    <div class="card" style="margin-bottom: 5px">
      <el-table stripe :data="data.tableData" :row-style="{ height: '120px' }" :cell-style="{ padding: '0px' }"
        style="table-layout: fixed; width: 100%;">
        <!-- 根据需要设置各列的宽度 -->
        <el-table-column prop="id" label="ID" width="150" />
        <el-table-column prop="employeeId" label="员工ID" width="80" />
        <el-table-column prop="productionTime" label="生产时间" width="120" />
        <el-table-column prop="productionBatch" label="生产批次" width="120" />
        <el-table-column prop="uploadTime" label="上传时间" width="150" />
        <el-table-column prop="originalImage" label="原始图片" width="300">
          <template v-slot="scope">
            <!-- 移除固定 width 属性，使用 CSS 类控制图片样式 -->
            <img :src="scope.row.originalImage" alt="Original" class="table-image" referrerpolicy="no-referrer" />
          </template>
        </el-table-column>
        <el-table-column prop="processedImage" label="处理后图片" width="300">
          <template v-slot="scope">
            <img :src="scope.row.processedImage" alt="Processed" class="table-image" referrerpolicy="no-referrer" />
          </template>
        </el-table-column>
        <el-table-column label="缺陷类型" min-width="200">
          <template v-slot="scope">
            <div v-for="defect in scope.row.defectTypes" :key="defect.defectTypeId">
              {{ defect.defectName }}: {{ defect.description }}
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <div class="card" v-if="data.total && !isSearchActive">
      <el-pagination @current-change="load" background layout="prev, pager, next" :page-size="data.pageSize"
        v-model:current-page="data.pageNum" :total="data.total" />
    </div>
  </div>
</template>
    
  <script setup>
  import { onMounted, reactive } from 'vue';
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
    isSearchActive: false // 用于标识是否处于搜索状态
  });
    
  const reload = () => {
    const params = {
      pageNum: data.pageNum.toString(),
      pageSize: data.pageSize.toString(),
      id: data.id || '',
      productionBatch: data.productionBatch || ''
    };
    data.isSearchActive = !!(data.id || data.productionBatch);
    request.get('/api/audit/my-reviews', {
      params,
      headers: {
        Authorization: `Bearer ${token}`
      }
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
      productionBatch: data.productionBatch || ''
    };
    request.get('/api/audit/my-reviews', {
      params,
      headers: {
        Authorization: `Bearer ${token}`
      }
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
    load(); // 页面初始加载数据
  });
  </script>
    
  <style scoped>
  /* 调整 .card 的间距 */
  .card {
    margin-bottom: 35px !important;
  }
  
  /* 固定表格每行高度为 120px */
  .el-table__body-wrapper table tr {
    height: 120px !important;
  }
  
  /* 设置图片充满所在单元格：宽度为100%，高度强制为110px */
  .table-image {
    width: 100%;
    height: 110px;
    object-fit: fill;
    display: block;
    margin: 0 auto;
  }
  
  /* 操作列样式 */
  .action-column {
    background-color: #f5f5f5;
    text-align: center;
  }
  </style>
  