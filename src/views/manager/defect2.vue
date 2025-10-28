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
  
      <el-dialog
        v-model="dialogVisible"
        title="新增缺陷"
        width="500"
        :before-close="handleClose"
      >
        <el-form ref="ruleFormRef" :model="ruleForm" :rules="rules" label-width="80px">
          <el-form-item label="Password" prop="pass">
            <el-input v-model="ruleForm.pass" type="password" autocomplete="off" />
          </el-form-item>
          <el-form-item label="Confirm" prop="checkPass">
            <el-input v-model="ruleForm.checkPass" type="password" autocomplete="off" />
          </el-form-item>
          <el-form-item label="Age" prop="age">
            <el-input v-model.number="ruleForm.age" />
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="submitForm(ruleFormRef)">Submit</el-button>
            <el-button @click="resetForm(ruleFormRef)">Reset</el-button>
          </el-form-item>
        </el-form>
        <template #footer>
          <div class="dialog-footer">
            <el-button @click="dialogVisible = false">取消</el-button>
            <el-button type="primary" @click="dialogVisible = false">确定</el-button>
          </div>
        </template>
      </el-dialog>
  
      <div class="card" style="margin-bottom: 5px">
        <el-table stripe :data="data.tableData">
          <el-table-column prop="defectTypeId" label="缺陷类型ID" />
          <el-table-column prop="defectName" label="缺陷名称" />
          <el-table-column prop="description" label="缺陷描述" />
          <el-table-column label="操作" width="200" fixed="right">
            <template v-slot="scope">
              <el-button type="primary" :icon="Edit" @click="handleEdit(scope.row)">编辑</el-button>
              <el-button type="danger" :icon="Delete" @click="del(scope.row.id)">删除</el-button>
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
  
  // Form validation functions
  const checkAge = (rule: any, value: any, callback: any) => {
    if (!value) {
      return callback(new Error('Please input the age'));
    }
    setTimeout(() => {
      if (!Number.isInteger(value)) {
        callback(new Error('Please input digits'));
      } else {
        if (value < 18) {
          callback(new Error('Age must be greater than 18'));
        } else {
          callback();
        }
      }
    }, 1000);
  };
  
  const validatePass = (rule: any, value: any, callback: any) => {
    if (value === '') {
      callback(new Error('Please input the password'));
    } else {
      if (ruleForm.checkPass !== '') {
        if (!ruleFormRef.value) return;
        ruleFormRef.value.validateField('checkPass');
      }
      callback();
    }
  };
  
  const validatePass2 = (rule: any, value: any, callback: any) => {
    if (value === '') {
      callback(new Error('Please input the password again'));
    } else if (value !== ruleForm.pass) {
      callback(new Error("Two inputs don't match!"));
    } else {
      callback();
    }
  };
  
  // Form reference and data
  const ruleFormRef = ref<FormInstance>();
  const ruleForm = reactive({
    pass: '',
    checkPass: '',
    age: '',
  });
  
  // Validation rules
  const rules = reactive<FormRules<typeof ruleForm>>({
    pass: [{ validator: validatePass, trigger: 'blur' }],
    checkPass: [{ validator: validatePass2, trigger: 'blur' }],
    age: [{ validator: checkAge, trigger: 'blur' }],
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
      .catch(() => {
        // 捕获错误
      });
  };
  
  // Data loading and reloading
  const token = localStorage.getItem('token') || '';
  const data = reactive({
    user: JSON.parse(localStorage.getItem('xm-user') || '{}'),
    tableData: [],
    pageNum: 1,
    pageSize: 10,
    total: 0,
    defectTypeId: null,
    isSearchActive: false,
  });
  
  // Load data
  const load = () => {
    request.get('/api/defect/list', {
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
  
  // Reset search fields
  const reset = () => {
    data.defectTypeId = null;
    data.isSearchActive = false;
    load();
  };
  
  // Reload data based on search filters
  const reload = () => {
    const params = {
      defectTypeId: data.defectTypeId || '',
    };
  
    if (data.defectTypeId) {
      data.isSearchActive = true;
    } else {
      data.isSearchActive = false;
    }
  
    request.get('/api/defect/list', {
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
  
  // Submit form
  const submitForm = (formEl: FormInstance | undefined) => {
    if (!formEl) return;
    formEl.validate((valid) => {
      if (valid) {
        console.log('submit!');
      } else {
        console.log('error submit!');
      }
    });
  };
  
  // Reset form
  const resetForm = (formEl: FormInstance | undefined) => {
    if (!formEl) return;
    formEl.resetFields();
  };
  
  onMounted(() => {
    load(); // Load the data initially
  });
  </script>
  
  <style scoped>
  /* Optional custom styles */
  </style>
  