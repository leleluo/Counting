<template>
  <div>
    <!-- 搜索区域 -->
    <div class="card" style="margin-bottom: 10px;">
      <el-input v-model="searchAccount" prefix-icon="Search" style="width: 240px; margin-right: 10px" placeholder="请输入账号查询"></el-input>
      <el-button type="primary" plain @click="load">查询</el-button>
      <el-button type="warning" plain @click="reset">重置</el-button>
    </div>

    <!-- 操作按钮 -->
    <!-- 操作按钮 -->
<div class="card" style="margin-bottom: 10px;">
  <el-button size="large" type="primary" plain @click="handleAdd">新增</el-button>
</div>


    <!-- 用户数据表格 -->
    <!-- 用户数据表格 -->
<el-table :data="userList" stripe style="width: 100%" class="custom-table">
  <el-table-column prop="id" label="用户ID" width="180" />
  <el-table-column prop="account" label="账号" width="180" />
  <el-table-column prop="name" label="用户名" width="180" />
  <el-table-column prop="enabled" label="状态" width="150">
    <template #default="scope">
      <el-tag :type="scope.row.enabled ? 'success' : 'danger'">
        {{ scope.row.enabled ? '启用' : '禁用' }}
      </el-tag>
    </template>
  </el-table-column>
  <el-table-column prop="createdAt" label="创建时间" width="230" />
  <el-table-column label="角色" width="220">
    <template #default="scope">
      <div v-for="role in scope.row.roles" :key="role.id">
        <el-tag size="large" type="info" class="role-tag">{{ role.description }}</el-tag>
      </div>
    </template>
  </el-table-column>
  <el-table-column label="操作" width="300" fixed="right">
    <template #default="scope">
      <el-button type="primary" size="large" @click="handleEdit(scope.row)">编辑</el-button>
      <el-button type="danger" size="large" @click="del(scope.row)">删除</el-button>
    </template>
  </el-table-column>
</el-table>


    <!-- 编辑角色弹窗 -->
    <el-dialog v-model="dialogVisible" title="编辑角色" width="500px">
      <el-form ref="ruleFormRef" :model="ruleForm" :rules="rules" label-width="80px">
        <el-form-item label="用户ID" prop="userId">
          <el-input v-model="ruleForm.userId" disabled />
        </el-form-item>
        <el-form-item label="角色编号" prop="roleIds">
          <el-input v-model="ruleForm.roleIds" placeholder="多个角色ID用逗号分隔" />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="submitForm(ruleFormRef)">提交</el-button>
          <el-button @click="resetForm(ruleFormRef)">重置</el-button>
        </el-form-item>
      </el-form>
    </el-dialog>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive, onMounted } from 'vue';
import { ElMessage, ElMessageBox, FormInstance, FormRules } from 'element-plus';
import request from '@/utils/request';

const token = localStorage.getItem('token') || '';

// 表格数据
const userList = ref([]);

// 搜索输入
const searchAccount = ref('');

// 弹窗控制
const dialogVisible = ref(false);

// 表单及验证规则
const ruleFormRef = ref<FormInstance>();
const ruleForm = reactive({
  userId: '',
  roleIds: '',
});
const rules = reactive<FormRules<typeof ruleForm>>({
  userId: [{ required: true, message: '请输入用户ID', trigger: 'blur' }],
  roleIds: [{ required: true, message: '请输入角色编号', trigger: 'blur' }],
});

// 数据加载函数
const load = () => {
  request.get('http://127.0.0.1:9999/api/user/users', {
    headers: { Authorization: `Bearer ${token}` },
  }).then(res => {
    if (res.status === 'success') {
      userList.value = searchAccount.value
        ? res.data.filter(user => user.account.includes(searchAccount.value))
        : res.data;
    } else {
      ElMessage.error('数据加载失败');
    }
  }).catch(err => {
    console.error(err);
    ElMessage.error('请求失败');
  });
};

// 重置搜索
const reset = () => {
  searchAccount.value = '';
  load();
};

// 弹窗操作
const handleAdd = () => {
  ruleForm.userId = '';
  ruleForm.roleIds = '';
  dialogVisible.value = true;
};

const handleEdit = (row: any) => {
  ruleForm.userId = String(row.id);
  ruleForm.roleIds = row.roles.map(r => r.id).join(',');
  dialogVisible.value = true;
};

const submitForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return;
  formEl.validate(valid => {
    if (valid) {
      const payload = {
        userId: Number(ruleForm.userId),
        roleIds: ruleForm.roleIds.split(',').map(id => parseInt(id.trim())),
      };
      request.put('http://127.0.0.1:9999/api/user/users/role/update', payload, {
        headers: { Authorization: `Bearer ${token}` },
      }).then(res => {
        if (res.status === 'success') {
          ElMessage.success('更新成功');
          dialogVisible.value = false;
          load();
        } else {
          ElMessage.error(res.message || '更新失败');
        }
      }).catch(err => {
        console.error(err);
        ElMessage.error('请求失败');
      });
    }
  });
};

const resetForm = (formEl: FormInstance | undefined) => {
  if (!formEl) return;
  formEl.resetFields();
};

const del = (row: any) => {
  ElMessageBox.confirm(`确定要删除用户 ${row.account} 吗？`)
    .then(() => {
      ElMessage.success('模拟删除成功');
      load();
    })
    .catch(() => {});
};

onMounted(() => {
  load();
});
</script>

<style scoped>
.card {
  display: flex;
  align-items: center;
}

/* 表格字体大小为 15px */
::v-deep .el-table {
  font-size: 17px;
}

/* 表格每一行设置高度为 120px */
::v-deep .el-table__body tr {
  height: 120px !important;
}

/* 单元格文字垂直居中 */
::v-deep .el-table__cell {
  vertical-align: middle;
  padding: 8px;
}

/* 去除表格竖线和横线 */
::v-deep .el-table__inner-wrapper,
::v-deep .el-table__row,
::v-deep .el-table td,
::v-deep .el-table th {
  border: none !important;
}

/* 去除 header 背景和边框 */
::v-deep .el-table thead {
  background-color: #fff !important;
}

::v-deep .role-tag {
  font-size: 17px;
}

</style>



