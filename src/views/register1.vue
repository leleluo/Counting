<template> 
    <div class="login-container">
      <div class="login-box">
        <div style="font-weight: bold; font-size: 24px; text-align: center; margin-bottom: 30px; color: #1450aa">欢 迎 注 册</div>
        <el-form ref="formRef" :model="data.form" :rules="data.rules">
          <el-form-item prop="username">
            <el-input :prefix-icon="User" size="large" v-model="data.form.username" placeholder="请输入账号"></el-input>
          </el-form-item>
          <el-form-item prop="password">
            <el-input show-password :prefix-icon="Lock" size="large" v-model="data.form.password" placeholder="请输入密码"></el-input>
          </el-form-item>
          <el-form-item prop="confirmPassword">
            <el-input show-password :prefix-icon="Lock" size="large" v-model="data.form.confirmPassword" placeholder="请确认密码"></el-input>
          </el-form-item>
          <el-form-item>
            <el-button size="large" type="primary" style="width: 100%" @click="register">注 册</el-button>
          </el-form-item>
          <div style="text-align: right">
            已有账号？请 <a href="/login">登录</a>
          </div>
        </el-form>
      </div>
    </div>
  </template>
  
  <script setup>
  import { reactive, ref } from "vue";
  import { User, Lock } from "@element-plus/icons-vue";
  import request from "@/utils/request.js";
  import { ElMessage } from "element-plus";
  import router from "@/router/index.js";
  
  // 确认密码验证
  const validatePass = (rule, value, callback) => {
    if (!value) {
      callback(new Error('请确认密码'))
    } else {
      if (value !== data.form.password) {
        callback(new Error("确认密码跟原密码不一致!"))
      }
      callback()
    }
  }
  
  // 表单数据和校验规则
  const data = reactive({
    form: {
      username: '', // 账号
      password: '', // 密码
      confirmPassword: '', // 确认密码
      role: 'TEACHER' // 默认角色
    },
    rules: {
      username: [
        { required: true, message: '请输入账号', trigger: 'blur' }
      ],
      password: [
        { required: true, message: '请输入密码', trigger: 'blur' }
      ],
      confirmPassword: [
        { validator: validatePass, trigger: 'blur' }
      ]
    }
  })
  
  const formRef = ref()
  
  // 注册逻辑
  const register = () => {
    formRef.value.validate(valid => {
      if (valid) { // 表示表单校验通过
        const { username, password } = data.form;
        // 请求接口注册
        request.post('/api/register', {
          account: username,
          password: password,
          name: username // 假设用用户名作为name
        }).then(res => {
          if (res.success) {
            ElMessage.success('注册成功');
            setTimeout(() => {
              location.href = '/login';
            }, 500);
          } else {
            // 根据返回的 message 错误提示
            ElMessage.error(res.message || '注册失败');
          }
        }).catch(err => {
          ElMessage.error('注册失败，请重试');
        });
      }
    })
  }
  </script>
  
  <style scoped>
  .login-container {
    height: 100vh;
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(to top, #00467f, #a5cc82);
  }
  .login-box {
    width: 350px;
    padding: 30px;
    border-radius: 5px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    background-color: rgba(255, 255, 255, 0.5);
  }
  </style>
  