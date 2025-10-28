<template>
	<div>
		<div class="card" style="margin-bottom: 15px">
			<el-input v-model="data.id" prefix-icon="Search" style="width: 240px; margin-right: 10px"
				placeholder="请输入项目ID查询"></el-input>
			<el-input v-model="data.productionBatch" prefix-icon="Search" style="width: 240px; margin-right: 10px"
				placeholder="请输入生产批次查询"></el-input>
			<el-button type="info" plain @click="reload">查询</el-button>
			<el-button type="warning" plain style="margin: 0 10px" @click="reset">重置</el-button>
		</div>

		<div class="card" style="margin-bottom: 15px" v-if="data.user.role === 'TEACHER'">
			<el-button type="primary" plain @click="handleAdd">新增</el-button>
		</div>

		<div class="card" style="margin-bottom: 15px">
			<!-- 固定行高为 120px，同时使用 object-fit 保证图片完整显示 -->
			<el-table :row-style="{ height: '120px' }" :cell-style="{ padding: '0px' }" stripe :data="data.tableData"
				style="table-layout: fixed; width: 100%;">
				<el-table-column prop="productionTime" label="生产时间" width="150" />
				<el-table-column prop="productionBatch" label="生产批次" width="150" />
				<el-table-column prop="uploadTime" label="上传时间" width="150" />
				<el-table-column prop="originalImage" label="原始图片" width="300">
					<template v-slot="scope">
						<img :src="scope.row.originalImage" alt="Original" class="table-image"
							referrerpolicy="no-referrer" />
					</template>
				</el-table-column>
				<el-table-column prop="processedImage" label="处理后图片" width="300">
					<template v-slot="scope">
						<img :src="scope.row.processedImage" alt="Processed" class="table-image" />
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
				v-model:current-page="data.current" :total="data.total" />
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
	current: 1,
	pageSize: 10,
	total: 0,
	id: null,
	productionBatch: null,
	isSearchActive: false, // 用来标识是否为查询状态
  });
  
  const reload = () => {
	const params = {
	  current: data.current.toString(),
	  pageSize: data.pageSize.toString(),
	  id: data.id || '',
	  productionBatch: data.productionBatch || '',
	};
  
	data.isSearchActive = !!(data.id || data.productionBatch);
  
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
		data.current = res.data.current || 1;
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
	  current: data.current.toString(),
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
		data.current = res.data.current || 1;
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
  /* 调整 .card 的间距 */
  .card {
	margin-bottom: 35px !important;
  }
  
  /* 修改图片样式：
	 固定图片宽高与单元格一致，并使用 object-fit: contain 保证图片完整显示 */
  .table-image {
	width: 100%;
	height: 100%;
	object-fit: contain;
	display: block;
	margin: 0 auto;
  }
  </style>
  