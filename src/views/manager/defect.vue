<template> 
  <div>
    <div class="card" style="margin-bottom: 5px">
      <el-input v-model="data.defectTypeId" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入缺陷类型ID查询"></el-input>
      <el-button type="info" plain @click="reload">查询</el-button>
      <el-button type="warning" plain style="margin: 0 10px" @click="reset">重置</el-button>
    </div>
  
    <div class="card" style="margin-bottom: 5px">
      <el-button type="primary" plain @click="handleAdd">新增</el-button>
    </div>
  
    <el-dialog v-model="dialogVisible" title="新增缺陷" width="500" :before-close="handleClose">
      <el-form ref="ruleFormRef" :model="ruleForm" :rules="rules" label-width="80px">
        <el-form-item label="缺陷名称" prop="defectName">
          <el-input v-model="ruleForm.defectName" placeholder="请输入缺陷名称"></el-input>
        </el-form-item>
  
        <el-form-item label="缺陷描述" prop="description">
          <el-input v-model="ruleForm.description" placeholder="请输入缺陷描述"></el-input>
        </el-form-item>
  
        <el-form-item>
          <el-button type="primary" @click="submitForm(ruleFormRef)">提交</el-button>
          <el-button @click="resetForm(ruleFormRef)">重置</el-button>
        </el-form-item>
      </el-form>
    </el-dialog>
  
    <div class="card" style="margin-bottom: 5px">
      <el-table stripe 
                :data="data.tableData" 
                :row-style="{ height: '120px' }"
                :cell-style="{ padding: '0px', textAlign: 'center' }"
                :header-cell-style="{ textAlign: 'center' }"
                style="table-layout: fixed; width: 100%;">
        <el-table-column prop="defectTypeId" label="缺陷类型ID" />
        <el-table-column prop="defectName" label="缺陷名称" />
        <el-table-column prop="description" label="缺陷描述" />
        <el-table-column label="操作" width="400" fixed="right">
          <template v-slot="scope"> 
            <el-button type="primary" :icon="Edit" @click="handleEdit(scope.row)">编辑</el-button>
            <el-button type="danger" :icon="Delete" @click="del(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>
  
    <div class="card" v-if="data.total && !isSearchActive">
      <el-pagination @current-change="load" background layout="prev, pager, next" 
                     :page-size="data.pageSize" v-model:current-page="data.pageNum" :total="data.total" />
    </div>
  </div>
</template>
  
<script lang="ts" setup>
import { onMounted, reactive, ref } from 'vue';
import request from "@/utils/request.js";
import { ElMessage, ElMessageBox } from "element-plus";
import { FormInstance, FormRules } from 'element-plus';

const dialogVisible = ref(false);

// Form data and validation rules
const ruleFormRef = ref<FormInstance>();
const ruleForm = reactive({
  defectName: '',
  description: '',
});

const rules = reactive<FormRules<typeof ruleForm>>({
  defectName: [{ required: true, message: '请输入缺陷名称', trigger: 'blur' }],
  description: [{ required: true, message: '请输入缺陷描述', trigger: 'blur' }],
});

// Handle Add button click
const handleAdd = () => {
  dialogVisible.value = true;
};

// Close dialog confirmation
const handleClose = (done: () => void) => {
  ElMessageBox.confirm('确定关闭此对话框吗？')
    .then(() => {
      done();
    })
    .catch(() => {});
};

const token = localStorage.getItem('token') || '';
const data = reactive({
  tableData: [],
  pageNum: 1,
  pageSize: 10,
  total: 0,
  defectTypeId: null,
  isSearchActive: false,
});

// Load data
const load = () => {
  request.get('http://127.0.0.1:9999/api/defect/list', {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  }).then(res => {
    if (res.status === 'success') {
      data.tableData = res.data?.length ? res.data : [];
      data.total = res.data.length;
    } else {
      ElMessage.error('加载数据失败');
    }
  }).catch(error => {
    console.error("API 请求失败:", error);
    ElMessage.error('请求失败');
  });
};

const reset = () => {
  data.defectTypeId = null;
  data.isSearchActive = false;
  load();
};

const reload = () => {
  const params = {
    defectTypeId: data.defectTypeId || '',
  };
  data.isSearchActive = !!(data.defectTypeId);
  request.get('http://127.0.0.1:9999/api/defect/list', {
    params,
    headers: {
      Authorization: `Bearer ${token}`,
    },
  }).then(res => {
    if (res.status === 'success') {
      if (data.defectTypeId) {
        res.data = res.data.filter(item => item.defectTypeId === data.defectTypeId);
      }
      data.tableData = res.data?.length ? res.data : [];
      data.total = res.data.length;
    } else {
      ElMessage.error('加载数据失败');
    }
  }).catch(error => {
    console.error("API 请求失败:", error);
    ElMessage.error('请求失败');
  });
};

const submitForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return;
  formEl.validate((valid) => {
    if (valid) {
      const payload = {
        defectName: ruleForm.defectName,
        description: ruleForm.description,
      };
      request.post('http://127.0.0.1:9999/api/defect/add', payload, {
        headers: {
          Authorization: `Bearer ${token}`,
        },
      }).then(res => {
        if (res.status === 'success') {
          ElMessage.success('操作成功');
          resetForm(formEl);
          load();
          dialogVisible.value = false;
        } else {
          ElMessage.error('操作失败');
        }
      }).catch(error => {
        console.error("API 请求失败:", error);
        ElMessage.error('请求失败');
      });
    } else {
      console.log('error submit!');
    }
  });
};

const resetForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return;
  formEl.resetFields();
};

const del = (row: any) => {
  ElMessageBox.confirm('确定要删除此缺陷吗？')
    .then(() => {
      const payload = {
        defectTypeId: row.defectTypeId.toString(),
      };
      console.log("上传给后端的数据:", payload);
      request.post('http://127.0.0.1:9999/api/defect/delete', JSON.stringify(payload), {
        headers: {
          'Authorization': `Bearer ${token}`,
          'Content-Type': 'application/json',
        },
      }).then(res => {
        console.log("后端返回的数据:", res);
        if (res.status === 'success') {
          ElMessage.success('删除成功');
          reset();
        } else {
          ElMessage.error('删除失败');
        }
      }).catch(error => {
        console.error("API 请求失败:", error);
        ElMessage.error('请求失败');
      });
    })
    .catch(() => {});
};

onMounted(() => {
  load();
});
</script>
  
<style scoped>
/* 调整 .card 的间距 */

/* 确保表格每行高度为 120px（覆盖可能的内嵌样式） */
.el-table__body-wrapper table tr {
  height: 120px !important;
}

/* 设置图片充满所在单元格：宽度100%，高度固定为110px */
.table-image {
  width: 100%;
  height: 110px;
  object-fit: fill;
  display: block;
  margin: 0 auto;
}
.el-table {
  font-size: 15px;  /* 修改为你想要的大小 */
}
</style>
