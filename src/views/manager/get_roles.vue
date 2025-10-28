<template>   
  <div>
    <div class="card" style="margin-bottom: 5px">
      <el-input v-model="data.roleName" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入角色名称查询"></el-input>
      <el-button type="info" plain @click="reload">查询</el-button>
      <el-button type="warning" plain style="margin: 0 10px" @click="reset">重置</el-button>
    </div>
  
    <div class="card" style="margin-bottom: 5px">
      <el-button size="large" type="primary" plain @click="handleAdd">新增</el-button>
    </div>
  
    <el-dialog v-model="dialogVisible" title="新增角色" width="500" :before-close="handleClose">
      <el-form ref="ruleFormRef" :model="ruleForm" :rules="rules" label-width="80px">
        <el-form-item label="角色名称" prop="roleName">
          <el-input v-model="ruleForm.roleName" placeholder="请输入角色名称"></el-input>
        </el-form-item>
  
        <el-form-item label="角色描述" prop="description">
          <el-input v-model="ruleForm.description" placeholder="请输入角色描述"></el-input>
        </el-form-item>
  
        <el-form-item>
          <el-button size="large" type="primary" @click="submitForm(ruleFormRef)">提交</el-button>
          <el-button size="large" @click="resetForm(ruleFormRef)">重置</el-button>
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
        <el-table-column prop="id" label="角色ID" />
        <el-table-column prop="name" label="角色名称" />
        <el-table-column prop="description" label="角色描述" />
        <el-table-column label="操作" width="400" fixed="right">
          <template v-slot="scope">
            <el-button size="large" type="primary" :icon="Edit" @click="handleEdit(scope.row)">编辑</el-button>
            <el-button size="large" type="danger" :icon="Delete" @click="del(scope.row)">删除</el-button>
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
import { ElMessage, ElMessageBox } from 'element-plus';
import { FormInstance, FormRules } from 'element-plus';

const dialogVisible = ref(false);

// 表单数据和校验规则
const ruleFormRef = ref<FormInstance>();
const ruleForm = reactive({
  roleName: '',
  description: '',
});

const rules = reactive<FormRules<typeof ruleForm>>({
  roleName: [{ required: true, message: '请输入角色名称', trigger: 'blur' }],
  description: [{ required: true, message: '请输入角色描述', trigger: 'blur' }],
});

// 新增按钮点击处理
const handleAdd = () => {
  dialogVisible.value = true;
};

// 关闭弹窗确认
const handleClose = (done: () => void) => {
  ElMessageBox.confirm('确定关闭此对话框吗？')
    .then(() => { done(); })
    .catch(() => {});
};

const token = localStorage.getItem('token') || '';
const data = reactive({
  tableData: [],
  pageNum: 1,
  pageSize: 10,
  total: 0,
  roleName: null,
  isSearchActive: false,
});

// 加载数据
const load = () => {
  request.get('http://127.0.0.1:9999/api/user/roles', {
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
  data.roleName = null;
  data.isSearchActive = false;
  load();
};

const reload = () => {
  const params = {
    roleName: data.roleName || '',
  };

  if (data.roleName) {
    data.isSearchActive = true;
  } else {
    data.isSearchActive = false;
  }

  request.get('http://127.0.0.1:9999/api/user/roles', {
    params,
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

const submitForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return;
  formEl.validate((valid) => {
    if (valid) {
      const payload = {
        roleName: ruleForm.roleName,
        description: ruleForm.description,
      };

      request.post('http://127.0.0.1:9999/api/user/roles', payload, {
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
  ElMessageBox.confirm('确定要删除此角色吗？')
    .then(() => {
      const payload = {
        id: row.id.toString(),
      };

      request.post('http://127.0.0.1:9999/api/user/roles/delete', JSON.stringify(payload), {
        headers: {
          'Authorization': `Bearer ${token}`,
          'Content-Type': 'application/json',
        },
      }).then(res => {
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
.el-table {
  font-size: 15px; /* 根据需要调整字体大小 */
}

/* 确保表格每行高度为 120px */
.el-table__body-wrapper table tr {
  height: 120px !important;
}
</style>
