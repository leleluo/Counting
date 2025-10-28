<template>  
  <div class="system-predict-container layout-padding">
    <div class="header">
      <div class="weight">
        <el-select v-model="weight" placeholder="请选择模型" size="large" style="width: 200px">
          <el-option v-for="item in state.weight_items" :key="item.value" :label="item.label" :value="item.value" />
        </el-select>
      </div>
      <div class="conf" style="margin-left: 20px; display: flex; flex-direction: row;">
        <div style="font-size: 14px; margin-right: 20px; color: #909399;">设置最小置信度阈值</div>
        <el-slider v-model="conf" :format-tooltip="formatTooltip" style="width: 300px;" />
      </div>
      <div class="button-section" style="margin-left: 20px">
        <el-button type="primary" @click="upData" class="predict-button">开始预测</el-button>
      </div>
    </div>
    
    <div class="main-content">
      <!-- 左侧区域 -->
      <div class="left-section">
        <!-- 上传并展示原图 -->
        <div class="upload-image">
          <el-card shadow="hover" class="card">
            <el-upload
              name="files"
              ref="uploadFile"
              class="avatar-uploader"
              :action="action"
              :show-file-list="false"
              :headers="uploadHeaders"
              :on-success="handleAvatarSuccessone"
              :before-upload="beforeUpload"
              :data="uploadData"
              :on-change="handleFileChange"
            >
              <img v-if="originalImageUrl" :src="originalImageUrl" class="avatar" />
              <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
            </el-upload>
          </el-card>
        </div>
        <!-- 展示检测后的图像 -->
        <div class="processed-image" style="margin-top: 15px;">
          <el-card shadow="hover" class="card">
            <img v-if="processedImageUrl" :src="processedImageUrl" class="avatar" />
            <div v-else class="no-image">检测结果图像</div>
          </el-card>
        </div>
      </div>
      
      <!-- 右侧区域，显示识别结果 -->
      <div class="right-section">
        <el-card class="result-section">
          <div class="result-text">
            识别结果：
            <span v-if="state.predictionResult.defects.length === 0">没有缺陷</span>
            <span v-else>{{ state.predictionResult.defects.join(', ') }}</span>
          </div>
        </el-card>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from "vue";
import { ElMessage } from "element-plus";
import { Plus } from "@element-plus/icons-vue";

const action = `/api/api/upload/images`;
// 用于显示用户上传的原图预览
const originalImageUrl = ref('');
// 用于显示服务器返回的处理后的图像
const processedImageUrl = ref('');
const conf = ref('');
const weight = ref('');
const uploadFile = ref();

const token = localStorage.getItem('token') || '';

const state = reactive({
  weight_items: [],
  predictionResult: {
    defects: [],
    confidence: '',
    allTime: '',
  },
  form: {
    productionTime: '2025-02-04T00:00:00',
    productionBatch: 'Batch001',
  },
});

const formatTooltip = (val: number) => val / 100;

// 上传成功后的回调，处理服务器返回的检测结果
const handleAvatarSuccessone = (response) => {
  console.log(response);
  if (response.status === 'success') {
    processedImageUrl.value = response.data[0].processedImage;
    state.predictionResult.defects = response.data[0].defects;
    ElMessage.success('图片上传成功，已处理！');
  } else {
    ElMessage.error('上传失败，请重试');
  }
};

// 当用户选择图片时，利用 FileReader 生成预览图
const handleFileChange = (file, fileList) => {
  const reader = new FileReader();
  reader.onload = (e) => {
    originalImageUrl.value = e.target.result as string;
  };
  reader.readAsDataURL(file.raw);
};

const uploadData = reactive({
  productionTime: state.form.productionTime,
  productionBatch: state.form.productionBatch,
  token: token,
});

const uploadHeaders = reactive({
  Authorization: `Bearer ${token}`,
});

const beforeUpload = (file: File) => {
  const isImage = file.type === 'image/jpeg' || file.type === 'image/png';
  if (!isImage) {
    ElMessage.error('只能上传 JPG/PNG 格式的图片');
    return false;
  }
  const isFileSizeValid = file.size / 1024 / 1024 < 5;
  if (!isFileSizeValid) {
    ElMessage.error('文件大小不能超过 5MB');
    return false;
  }
  return isImage;
};

const upData = () => {
  ElMessage.success('开始预测！');
};
</script>

<style scoped>
.system-predict-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.header {
  display: flex;
  align-items: center;
  font-size: 20px;
  margin-bottom: 15px;
}

.main-content {
  display: flex;
  width: 100%;
  height: calc(100% - 60px);
}

/* 左侧区域分为上下两部分 */
.left-section {
  width: 60%;
  display: flex;
  flex-direction: column;
}

.upload-image,
.processed-image {
  flex: 1;
}

.card {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 修改待检测图片样式：宽度固定770px，在宽度固定的前提下，高度不足290px时强行拉伸 */
.avatar-uploader .avatar {
  width: 770px;
  height: 290px;
  object-fit: fill;
}

.el-icon.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 100%;
  height: 200px;
  text-align: center;
  line-height: 200px;
}

/* 右侧区域 */
.right-section {
  width: 40%;
  padding-left: 15px;
}

.result-section {
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 18px;
}
</style>
