<template>
	<div>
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
  
	  <div class="card" v-if="data.total && !isSearchActive">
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
	isSearchActive: false, // Add a flag to track if search is active
  });
  
  const reload = () => {
	const params = {
	  pageNum: data.pageNum.toString(),
	  pageSize: data.pageSize.toString(),
	  id: data.id || '', // Ensure empty string is sent when id is not provided
	  productionBatch: data.productionBatch || '', // Same for productionBatch
	};
  
	// Set search flag based on whether either id or productionBatch is provided
	if (data.id || data.productionBatch) {
	  data.isSearchActive = true; // Set the flag when a search is active
	} else {
	  data.isSearchActive = false; // Reset the flag for normal pagination
	}
  
	// Make API request with the search params
	request.get('/api/audit/reviewed', {
	  params,
	  headers: {
		Authorization: `Bearer ${token}`,
	  },
	}).then(res => {
	  if (res.status === 'success') {
		if (res.data.records && res.data.records.length > 0) {
		  // Filter records based on id or productionBatch
		  data.tableData = res.data.records.filter(record => {
			return (data.id ? record.id === data.id : true) && 
				   (data.productionBatch ? record.productionBatch === data.productionBatch : true);
		  });
		  data.total = res.data.total;
		} else {
		  data.tableData = []; // If no records found, clear table data
		  data.total = 0; // Set total to 0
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
	data.isSearchActive = false; // Reset search active flag
	load(); // Reload all data
  };
  
  const load = () => {
	// Prepare request params
	const params = {
	  pageNum: data.pageNum.toString(),
	  pageSize: data.pageSize.toString(),
	  id: data.id || '', // Ensure empty string is sent when id is not provided
	  productionBatch: data.productionBatch || '', // Same for productionBatch
	};
  
	// Make API request with the search params
	request.get('/api/audit/reviewed', {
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
		  data.tableData = []; // If no records found, clear table data
		  data.total = 0; // Set total to 0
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
	load(); // Load the data initially with no search active
  });
  </script>
  
  <style scoped>
  /* Styles here */
  </style>
  