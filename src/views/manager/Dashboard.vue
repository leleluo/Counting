<template>
  <div class="system-predict-container layout-padding">
    <div class="header">
      <div class="weight">
        <el-select
          v-model="weight"
          placeholder="请选择模型"
          size="large"
          style="width: 200px"
        >
          <el-option
            v-for="item in state.weight_items"
            :key="item.value"
            :label="item.label"
            :value="item.value"
          />
        </el-select>
      </div>
      <div
        class="conf"
        style="margin-left: 20px; display: flex; flex-direction: row;"
      >
        <div style="font-size: 14px; margin-right: 20px; color: #909399;">
          设置最小置信度阈值
        </div>
        <el-slider
          v-model="conf"
          :format-tooltip="formatTooltip"
          style="width: 300px;"
        />
      </div>
      <div class="button-section" style="margin-left: 20px">
        <el-button type="primary" @click="upData" class="predict-button"
          >开始预测</el-button
        >
      </div>
    </div>

    <div class="main-content">
      <!-- 左侧区域 -->
      <div class="left-section">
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
              <img
                v-if="originalImageUrl"
                :src="originalImageUrl"
                class="avatar"
                @load="setOriginalSize"
              />
              <el-icon v-else class="avatar-uploader-icon"
                ><Plus /></el-icon
              >
            </el-upload>
          </el-card>
        </div>

        <div class="processed-image" style="margin-top: 15px;">
          <el-card shadow="hover" class="card">
            <img
              v-if="processedImageUrl"
              :src="processedImageUrl"
              class="avatar"
              :style="{ width: originalWidth + 'px', height: originalHeight + 'px' }"
            />
            <div v-else class="no-image">检测结果图像</div>
          </el-card>
        </div>
      </div>

      <!-- 右侧区域 -->
      <div class="right-section">
        <el-card class="result-section">
          <div class="result-text">
            识别结果：
            <span v-if="state.predictionResult.defects.length === 0"
              >没有缺陷</span
            >
            <span v-else
              >{{ state.predictionResult.defects.join(', ') }}</span
            >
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

const action = `http://127.0.0.1:9999/api/upload/images`;

// 预览与处理后图像 URL
const originalImageUrl = ref<string>("");
const processedImageUrl = ref<string>("");
// 记录原图的自然宽高
const originalWidth = ref<number>(0);
const originalHeight = ref<number>(0);

const conf = ref<number>(0);
const weight = ref<string>("");
const uploadFile = ref();

// 用户 Token
const token = localStorage.getItem("token") || "";

const state = reactive({
  weight_items: [] as { label: string; value: string }[],
  predictionResult: {
    defects: [] as string[],
    confidence: "",
    allTime: "",
  },
  form: {
    productionTime: "2025-02-04T00:00:00",
    productionBatch: "Batch001",
  },
});

const formatTooltip = (val: number) => val / 100;

// 记录原图真实尺寸
function setOriginalSize(e: Event) {
  const img = e.target as HTMLImageElement;
  originalWidth.value = img.naturalWidth;
  originalHeight.value = img.naturalHeight;
}

// 上传成功回调
function handleAvatarSuccessone(response: any) {
  console.log(response);
  if (response.status === "success") {
    processedImageUrl.value = response.data[0].processedImage;
    state.predictionResult.defects = response.data[0].defects;
    ElMessage.success("图片上传成功，已处理！");
  } else {
    ElMessage.error("上传失败，请重试");
  }
}

// 文件选择预览
function handleFileChange(file: any) {
  const reader = new FileReader();
  reader.onload = (e) => {
    originalImageUrl.value = e.target!.result as string;
  };
  reader.readAsDataURL(file.raw);
}

const uploadData = reactive({
  productionTime: state.form.productionTime,
  productionBatch: state.form.productionBatch,
  token: token,
});

const uploadHeaders = reactive({
  Authorization: `Bearer ${token}`,
});

// 上传前校验
function beforeUpload(file: File) {
  const isImage =
    file.type === "image/jpeg" || file.type === "image/png";
  if (!isImage) {
    ElMessage.error("只能上传 JPG/PNG 格式的图片");
    return false;
  }
  const isFileSizeValid = file.size / 1024 / 1024 < 5;
  if (!isFileSizeValid) {
    ElMessage.error("文件大小不能超过 5MB");
    return false;
  }
  return true;
}

function upData() {
  ElMessage.success("开始预测！");
}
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

/* 左侧上下区域 */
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

/* 图片在容器内等比缩放，实际尺寸由 inline style 控制 */
.avatar {
  max-width: 100%;
  height: auto;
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
