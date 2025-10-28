<template>
  <div class="login-container">
    <div class="login-box">
      <div class="title">
        <h2>欢迎登录零件缺陷检测系统</h2>
        <p>Surface Defect Vision Detection System for Vehicle Components</p>
      </div>

      <el-form ref="formRef" :model="data.form" :rules="data.rules">
        <el-form-item prop="account">
          <el-input :prefix-icon="User" size="large" v-model="data.form.account" placeholder="请输入账号"></el-input>
        </el-form-item>
        <el-form-item prop="password">
          <el-input show-password :prefix-icon="Lock" size="large" v-model="data.form.password" placeholder="请输入密码"></el-input>
        </el-form-item>
        <el-form-item>
          <el-button size="large" type="primary" class="login-btn" @click="login">登 录</el-button>
        </el-form-item>
        <div class="options">
          还没有账号？请 <a href="/register">注册</a>
        </div>
      </el-form>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";
import { User, Lock } from "@element-plus/icons-vue";
import request from "@/utils/request.js"; // 封装好的请求工具
import { ElMessage } from "element-plus";
import router from "@/router/index.js";

const data = reactive({
  form: {},
  dialogVisible: true,
  rules: {
    account: [
      { required: true, message: '请输入账号', trigger: 'blur' }
    ],
    password: [
      { required: true, message: '请输入密码', trigger: 'blur' }
    ]
  }
});

const formRef = ref();

const login = async () => {
  formRef.value.validate(async (valid) => {
    if (valid) {
      try {
        // 登录请求
        const response = await request({
          url: '/api/login', // 登录接口地址
          method: 'post',
          data: {
            account: data.form.account,
            password: data.form.password
          }
        });

        if (response.status === 'success') {
          const token = response.data; // 假设返回的data为token
          localStorage.setItem('token', token);
          localStorage.setItem('account', data.form.account); // 存储当前用户的account

          // 根据存储的account向后端请求用户列表数据，
          // 并发送参数 current=1, pageSize=10（均为string类型）
          const usersResponse = await request.get('http://localhost:9999/api/user/users', {
            params: { current: "1", pageSize: "10" },
            headers: { Authorization: `Bearer ${token}` }
          });

          if (usersResponse.status === 'success' && Array.isArray(usersResponse.data)) {
            // 根据当前存储的 account 匹配后端返回的数据中的用户
            const currentUser = usersResponse.data.find(user => user.account === data.form.account);
            if (currentUser && currentUser.roles && currentUser.roles.length > 0) {
              // 将匹配用户的第一个角色id存入localStorage
              localStorage.setItem('roleId', currentUser.roles[0].id);
              console.log("存储的角色ID:", currentUser.roles[0].id);
            } else {
              console.log("没有找到匹配的用户或者用户没有角色信息");
            }
          } else {
            console.log("获取用户列表失败");
          }

          ElMessage.success('登录成功');
          router.push('/manager/home').then(() => {
            console.log('Redirected to /manager/home');
          }).catch(err => {
            console.error('Router push failed:', err);
          });
        } else {
          ElMessage.error('登录失败: ' + response.message);
        }
      } catch (error) {
        ElMessage.error('请求失败: ' + error.message);
      }
    } else {
      ElMessage.error('请完善表单');
    }
  });
};
</script>

<style scoped>
.login-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #56ccf2 0%, #2f80ed 100%);
  padding: 20px;
}

.login-box {
  position: relative;
  z-index: 2;
  transform: translateY(20px);
  animation: slideUp 0.8s forwards;
  opacity: 0;
  width: 500px !important;
  padding: 40px 50px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
}

.title {
  text-align: center;
  margin-bottom: 35px;
}

.title h2 {
  font-size: 24px;
  color: #2c3e50;
  margin-bottom: 10px;
  font-weight: 600;
}

.title p {
  font-size: 14px;
  color: #7f8c8d;
  letter-spacing: 1px;
}

:deep(.custom-input .el-input__wrapper) {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border-radius: 8px;
  padding: 12px 15px;
  background: #f8fafc;
}

:deep(.custom-input .el-input__wrapper:hover) {
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
}

:deep(.custom-input .el-input__wrapper.is-focus) {
  box-shadow: 0 0 0 1px #409eff;
  background: #fff;
}

.login-btn {
  width: 100%;
  padding: 12px 0;
  font-size: 16px;
  font-weight: 500;
  letter-spacing: 1px;
  border-radius: 8px;
  background: linear-gradient(to right, #2f80ed 0%, #56ccf2 100%);
  border: none;
  margin-top: 10px;
  transition: transform 0.3s ease;
}

.login-btn:hover {
  transform: translateY(-2px);
  background: linear-gradient(to right, #2f80ed 0%, #56ccf2 100%);
  opacity: 0.9;
}

.options {
  margin-top: 25px;
  text-align: center;
}

.options a {
  color: #2f80ed;
  text-decoration: none;
  font-size: 15px;
  transition: all 0.3s ease;
  font-weight: 500;
}

.options span {
  color: #ddd;
  margin: 0 15px;
}

.options a:hover {
  color: #56ccf2;
  text-decoration: underline;
}

@media (max-width: 768px) {
  .login-box {
    width: 90%;
    padding: 30px 20px;
  }

  .title h2 {
    font-size: 24px;
  }

  .title p {
    font-size: 14px;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}
</style>
