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

    <!-- 编辑角色弹窗 -->
    <el-dialog v-model="dialogVisible" title="编辑角色" width="500" :before-close="handleClose">
      <el-form ref="ruleFormRef" :model="ruleForm" :rules="rules" label-width="80px">
        <el-form-item label="用户编号" prop="userId">
          <el-input v-model="ruleForm.userId" placeholder="请输入用户编号"></el-input>
        </el-form-item>

        <el-form-item label="角色编号" prop="roleIds">
          <el-input v-model="ruleForm.roleIds" placeholder="请输入角色编号，多个编号用逗号分隔"></el-input>
        </el-form-item>

        <el-form-item>
          <el-button type="primary" @click="submitForm(ruleFormRef)">提交</el-button>
          <el-button @click="resetForm(ruleFormRef)">重置</el-button>
        </el-form-item>
      </el-form>
    </el-dialog>

    <div class="card" style="margin-bottom: 5px">
      <el-table stripe :data="data.tableData">
        <el-table-column prop="id" label="用户ID" />
        <el-table-column prop="account" label="账号" />
        <el-table-column prop="name" label="用户名" />
        <el-table-column prop="age" label="年龄" />
        <el-table-column prop="createdAt" label="创建时间" />
        <el-table-column label="角色" width="200">
          <template v-slot="scope">
            <div v-for="role in scope.row.roles" :key="role.id">{{ role.name }}</div>
          </template>
        </el-table-column>
        <el-table-column prop="enabled" label="用户状态">
          <template v-slot="scope">
              <el-tag :type="scope.row.enabled ? 'success' : 'danger'">
                {{ scope.row.enabled ? '已启用' : '已禁用' }}
              </el-tag>
            </template>
        </el-table-column>
        <el-table-column label="操作" width="300" fixed="right">
          <template v-slot="scope">
            <el-button type="primary" :icon="Edit" @click="handleEdit(scope.row)">编辑</el-button>
            <el-button type="primary" :icon="Edit" @click="handleEdit_user(scope.row)">编辑状态</el-button>
            <el-button type="danger" :icon="Delete" @click="del(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <div class="card" v-if="data.total && !isSearchActive">
      <el-pagination @current-change="load" background layout="prev, pager, next" :page-size="data.pageSize" v-model:current-page="data.pageNum" :total="data.total" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { onMounted, reactive, ref } from 'vue';
import request from "@/utils/request.js";
import { ElMessage } from "element-plus";
import { ElMessageBox } from 'element-plus';
import { FormInstance, FormRules } from 'element-plus';

const dialogVisible = ref(false);

// Form data and validation rules
const ruleFormRef = ref<FormInstance>();
const ruleForm = reactive({
  userId: '',
  roleIds: '',
});

const rules = reactive<FormRules<typeof ruleForm>>({
  userId: [{ required: true, message: '请输入用户编号', trigger: 'blur' }],
  roleIds: [{ required: true, message: '请输入角色编号', trigger: 'blur' }],
});

// Handle Add button click
const handleAdd = () => {
  dialogVisible.value = true;
};

// Close dialog confirmation
const handleClose = (done: () => void) => {
  ElMessageBox.confirm('确定关闭此对话框吗？')
    .then(() => { done(); })
    .catch(() => {});
};

const token = localStorage.getItem('token') || '';
const data = reactive({
  tableData: [], // 用于表格的数据
  pageNum: 1,
  pageSize: 10,
  total: 0,
  defectTypeId: null,
  isSearchActive: false,
});

// 修改后的 load 函数：请求用户信息后，找到与 localStorage 中 account 对应的用户 id
const load = () => {
  request.get('/api/user/users').then(res => {
    if (res.status === 'success') {
      data.tableData = res.data?.length ? res.data : [];
      data.total = res.data.length;
      
      // 根据 localStorage 中存储的 account 查找对应的用户id
      const storedAccount = localStorage.getItem('account');
      if (storedAccount) {
        const currentUser = res.data.find((user: any) => user.account === storedAccount);
        if (currentUser) {
          localStorage.setItem('userId', currentUser.id);
          console.log("当前用户ID:", currentUser.id);
        } else {
          console.log("未找到与账号匹配的用户");
        }
      }
      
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

  data.isSearchActive = data.defectTypeId ? true : false;

  request.get('/api/defect/list', {
    params,
    headers: {
      Authorization: `Bearer ${token}`,
    },
  }).then(res => {
    if (res.status === 'success') {
      if (data.defectTypeId) {
        res.data = res.data.filter((item: any) => item.defectTypeId === data.defectTypeId);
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
      const roleIds = ruleForm.roleIds.split(',').map(id => parseInt(id.trim(), 10));
      const payload = {
        userId: ruleForm.userId,
        roleIds,
      };
      request.put('/api/user/users/role/update', payload, {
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
          ElMessage.error(res.message || '操作失败');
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

const handleEdit = (row: any) => {
  ruleForm.userId = row.id;
  ruleForm.roleIds = row.roles.map((role: any) => role.id).join(',');
  dialogVisible.value = true;
};

const handleEdit_user = (row: any) => {
  ElMessageBox.confirm(
    `确定要${row.enabled ? '禁用' : '启用'}该用户吗？`,
    '提示',
    {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning',
    }
  ).then(() => {
    const userId = String(row.id);
    const enabled = row.enabled ? '0': '1';
    console.log('发送给后端的数据:', { userId, enabled });
    request.put(`/api/user/users/status?userId=${userId}&enabled=${enabled}`, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    }).then(res => {
      if (res.status === 'success') {
        ElMessage.success(res.message || '操作成功');
        reset();
      } else {
        ElMessage.error(res.message || '操作失败');
      }
    }).catch(error => {
      console.error("API 请求失败:", error);
      ElMessage.error('请求失败');
    });
  }).catch(() => {
    ElMessage.info('操作已取消');
  });
};

onMounted(() => {
  load();
});
</script>

<style scoped>
/* Optional custom styles */
</style>

