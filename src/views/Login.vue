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
import request from "@/utils/request.js";
import { ElMessage } from "element-plus";
import router from "@/router";

const data = reactive({
  form: {
    account: "",
    password: ""
  },
  rules: {
    account: [{ required: true, message: '请输入账号', trigger: 'blur' }],
    password: [{ required: true, message: '请输入密码', trigger: 'blur' }]
  }
});

const formRef = ref();

const login = () => {
  formRef.value.validate(async valid => {
    if (!valid) {
      return ElMessage.error('请完善表单');
    }
    try {
      const response = await request({
        url: 'http://127.0.0.1:9999/api/login',
        method: 'post',
        data: {
          account: data.form.account,
          password: data.form.password
        }
      });

      if (response.status === 'success') {
        const { token, roles } = response.data;
        // 取第一个 role 的 id
        const firstRoleId = Array.isArray(roles) && roles.length > 0
          ? roles[0].id
          : '';

        localStorage.setItem('token', token);
        localStorage.setItem('userId', firstRoleId);
        localStorage.setItem('account', data.form.account);

        console.log(firstRoleId);
        ElMessage.success('登录成功');
        await router.push('/manager/home');
      } else {
        ElMessage.error(`登录失败：${response.message}`);
      }
    } catch (err) {
      ElMessage.error(`请求失败：${err.message}`);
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
  
  .bg-bubbles {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    overflow: hidden;
  }
  
  .bg-bubbles li {
    position: absolute;
    list-style: none;
    display: block;
    width: 40px;
    height: 40px;
    background-color: rgba(255, 255, 255, 0.15);
    bottom: -160px;
    animation: square 25s infinite;
    transition-timing-function: linear;
  }
  
  .bg-bubbles li:nth-child(1) {
    left: 10%;
    width: 80px;
    height: 80px;
    animation-delay: 0s;
  }
  
  .bg-bubbles li:nth-child(2) {
    left: 20%;
    width: 90px;
    height: 90px;
    animation-delay: 2s;
    animation-duration: 17s;
  }
  
  .bg-bubbles li:nth-child(3) {
    left: 25%;
    animation-delay: 4s;
  }
  
  .bg-bubbles li:nth-child(4) {
    left: 40%;
    width: 60px;
    height: 60px;
    animation-duration: 22s;
  }
  
  .bg-bubbles li:nth-child(5) {
    left: 70%;
    width: 120px;
    height: 120px;
  }
  
  .bg-bubbles li:nth-child(6) {
    left: 80%;
    width: 90px;
    height: 90px;
    animation-delay: 3s;
  }
  
  .bg-bubbles li:nth-child(7) {
    left: 32%;
    width: 60px;
    height: 60px;
    animation-delay: 7s;
  }
  
  .bg-bubbles li:nth-child(8) {
    left: 55%;
    width: 20px;
    height: 20px;
    animation-delay: 15s;
    animation-duration: 40s;
  }
  
  .bg-bubbles li:nth-child(9) {
    left: 25%;
    width: 10px;
    height: 10px;
    animation-delay: 2s;
    animation-duration: 40s;
  }
  
  .bg-bubbles li:nth-child(10) {
    left: 90%;
    width: 160px;
    height: 160px;
    animation-delay: 11s;
  }
  
  @keyframes square {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 1;
    }
    100% {
      transform: translateY(-1000px) rotate(600deg);
      opacity: 0;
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
  
  :deep(.el-form-item) {
    opacity: 0;
  }
  
  :deep(.el-form-item:nth-child(odd)) {
    transform: translateX(-50px);
    animation: slideRightIn 0.5s forwards;
  }
  
  :deep(.el-form-item:nth-child(even)) {
    transform: translateX(50px);
    animation: slideLeftIn 0.5s forwards;
  }
  
  :deep(.el-form-item:nth-child(1)) {
    animation-delay: 0.2s;
  }
  :deep(.el-form-item:nth-child(2)) {
    animation-delay: 0.4s;
  }
  
  @keyframes slideRightIn {
    from {
      transform: translateX(-50px);
      opacity: 0;
    }
    to {
      transform: translateX(0);
      opacity: 1;
    }
  }
  
  @keyframes slideLeftIn {
    from {
      transform: translateX(50px);
      opacity: 0;
    }
    to {
      transform: translateX(0);
      opacity: 1;
    }
  }
  
  .login-btn {
    transition: all 0.3s ease;
  }
  
  .login-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 7px 14px rgba(50, 50, 93, 0.1), 0 3px 6px rgba(0, 0, 0, 0.08);
  }
  
  .login-btn:active {
    transform: translateY(-1px);
  }
  
  :deep(.el-input__wrapper.is-focus) {
    animation: pulse 0.3s ease-in-out;
  }
  
  @keyframes pulse {
    0% {
      transform: scale(1);
    }
    50% {
      transform: scale(1.02);
    }
    100% {
      transform: scale(1);
    }
  }
</style><style scoped>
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
  
  .bg-bubbles {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    overflow: hidden;
  }
  
  .bg-bubbles li {
    position: absolute;
    list-style: none;
    display: block;
    width: 40px;
    height: 40px;
    background-color: rgba(255, 255, 255, 0.15);
    bottom: -160px;
    animation: square 25s infinite;
    transition-timing-function: linear;
  }
  
  .bg-bubbles li:nth-child(1) {
    left: 10%;
    width: 80px;
    height: 80px;
    animation-delay: 0s;
  }
  
  .bg-bubbles li:nth-child(2) {
    left: 20%;
    width: 90px;
    height: 90px;
    animation-delay: 2s;
    animation-duration: 17s;
  }
  
  .bg-bubbles li:nth-child(3) {
    left: 25%;
    animation-delay: 4s;
  }
  
  .bg-bubbles li:nth-child(4) {
    left: 40%;
    width: 60px;
    height: 60px;
    animation-duration: 22s;
  }
  
  .bg-bubbles li:nth-child(5) {
    left: 70%;
    width: 120px;
    height: 120px;
  }
  
  .bg-bubbles li:nth-child(6) {
    left: 80%;
    width: 90px;
    height: 90px;
    animation-delay: 3s;
  }
  
  .bg-bubbles li:nth-child(7) {
    left: 32%;
    width: 60px;
    height: 60px;
    animation-delay: 7s;
  }
  
  .bg-bubbles li:nth-child(8) {
    left: 55%;
    width: 20px;
    height: 20px;
    animation-delay: 15s;
    animation-duration: 40s;
  }
  
  .bg-bubbles li:nth-child(9) {
    left: 25%;
    width: 10px;
    height: 10px;
    animation-delay: 2s;
    animation-duration: 40s;
  }
  
  .bg-bubbles li:nth-child(10) {
    left: 90%;
    width: 160px;
    height: 160px;
    animation-delay: 11s;
  }
  
  @keyframes square {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 1;
    }
    100% {
      transform: translateY(-1000px) rotate(600deg);
      opacity: 0;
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
  
  :deep(.el-form-item) {
    opacity: 0;
  }
  
  :deep(.el-form-item:nth-child(odd)) {
    transform: translateX(-50px);
    animation: slideRightIn 0.5s forwards;
  }
  
  :deep(.el-form-item:nth-child(even)) {
    transform: translateX(50px);
    animation: slideLeftIn 0.5s forwards;
  }
  
  :deep(.el-form-item:nth-child(1)) {
    animation-delay: 0.2s;
  }
  :deep(.el-form-item:nth-child(2)) {
    animation-delay: 0.4s;
  }
  
  @keyframes slideRightIn {
    from {
      transform: translateX(-50px);
      opacity: 0;
    }
    to {
      transform: translateX(0);
      opacity: 1;
    }
  }
  
  @keyframes slideLeftIn {
    from {
      transform: translateX(50px);
      opacity: 0;
    }
    to {
      transform: translateX(0);
      opacity: 1;
    }
  }
  
  .login-btn {
    transition: all 0.3s ease;
  }
  
  .login-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 7px 14px rgba(50, 50, 93, 0.1), 0 3px 6px rgba(0, 0, 0, 0.08);
  }
  
  .login-btn:active {
    transform: translateY(-1px);
  }
  
  :deep(.el-input__wrapper.is-focus) {
    animation: pulse 0.3s ease-in-out;
  }
  
  @keyframes pulse {
    0% {
      transform: scale(1);
    }
    50% {
      transform: scale(1.02);
    }
    100% {
      transform: scale(1);
    }
  }
</style>
