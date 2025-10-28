<template>
  <div>
    <div id="coze-container"></div>
  </div>
  <div>
    <!-- 其他上面的卡片区域保持不变 -->
    <div style="display: flex">
      <div style="flex: 1; margin-right: 5px; display: flex; height: 120px; align-items: center" class="card">
        <div style="flex: 1; text-align: center">
          <img src="@/assets/imgs/科研项目.png" alt="" style="width: 70px; height: 60px">
        </div>
        <div style="flex: 1">
          <div style="font-size: 20px; display: inline-block;">检测记录数量</div>
          <div
            style="font-size: 20px; margin-top: 10px; font-weight: bold; text-align: center;margin-left: 10px; display: inline-block;">
            196</div>
        </div>
      </div>
      <div style="flex: 1; margin: 0 5px; display: flex; height: 120px; align-items: center" class="card">
        <div style="flex: 1; text-align: center">
          <img src="@/assets/imgs/反馈.png" alt="" style="width: 70px; height: 60px">
        </div>
        <div style="flex: 1">
          <div style="font-size: 20px; display: inline-block;">零件缺陷分类</div>
          <div style="font-size: 20px; margin-top: 10px; font-weight: bold ;margin-left: 10px; display: inline-block;">4
          </div>
        </div>
      </div>
      <div style="flex: 1; margin-left: 5px; display: flex; height: 120px; align-items: center" class="card">
        <div style="flex: 1; text-align: center">
          <img src="@/assets/imgs/教师.png" alt="" style="width: 70px; height: 60px">
        </div>
        <div style="flex: 1">
          <div style="font-size: 20px; display: inline-block;">用户人数</div>
          <div style="font-size: 20px; margin-left: 10px; font-weight: bold; display: inline-block;">2</div>
        </div>
      </div>
      <div style="flex: 1; margin: 0 5px; display: flex; height: 120px; align-items: center" class="card">
        <div class="button-container card">
          <div class="child-container">
            <img src="@/assets/imgs/活动.png" alt="" class="report-img">
          </div>
          <div class="child-container">
            <button @click="generateexcel" class="report-button">导出excel</button>
          </div>
          <div class="child-container">
            <button @click="generateReport" class="report-button">生成报告</button>
          </div>
        </div>
      </div>
      <el-dialog v-model="showProgressDialog" title="报告生成中" width="30%"
        :before-close="() => showProgressDialog = false">
        <div style="text-align: center;">
          <el-progress :percentage="progress" status="success"></el-progress>
        </div>
      </el-dialog>
      <!-- 当 reportUrl 有值时，在页面中嵌入 iframe 显示 Excel 文件 -->
      <div v-if="reportUrl" style="margin-top: 20px;">
        <iframe :src="reportUrl" style="width:100%; height:600px;" frameborder="0"></iframe>
      </div>
    </div>
    <!-- 只显示分批次缺陷数据这一张图表 -->
    <div style="margin-top: 10px; display: flex">
      <div id="bar2" style="flex: 1; margin-right: 5px;margin-top: 10px; height: 600px" class="card"></div>
    </div>
  </div>
</template>

<script setup>
import request from "@/utils/request.js";
import { ElMessage } from "element-plus";
import * as echarts from "echarts";
import { reactive, onMounted, ref } from "vue";
import axios from 'axios';
const progress = ref(0); // 进度变量
const isGenerating = ref(false); // 是否正在生成报告
const showProgressDialog = ref(false); // 控制进度条弹窗

// 省略 Coze SDK 加载部分...

const data = reactive({
  user: JSON.parse(localStorage.getItem('xm-user') || '{}'),
  baseData: {}
});

const loadBaseData = () => {
  // 使用静态数据模拟请求响应
  data.baseData = {
    project: '1234',
    feedback: '56',
    teacher: '78'
  };
};

const token = localStorage.getItem('token') || '';

const reportParams = ref({
  productionBatch: '',
  startTime: '',
  endTime: '',
});

const reportUrl = ref('');

function generateexcel() {
  const msgInstance1 = ElMessage({
    message: '正在导出excel，请耐心等待',
    type: 'success',
    duration: 0
  });

  const { productionBatch, startTime, endTime } = reportParams.value;

  request({
    url: 'http://127.0.0.1:9999/api/report/export/excel',
    method: 'get',
    params: {
      productionBatch: productionBatch || '',
      startTime: startTime || '',
      endTime: endTime || ''
    },
    responseType: 'blob',
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })
    .then(res => {
      msgInstance1.close();
      let blob;
      if (res.data instanceof Blob) {
        blob = res.data;
      } else {
        blob = new Blob([res], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
      }
      const downloadUrl = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = downloadUrl;
      a.download = 'report.xlsx';
      document.body.appendChild(a);
      a.click();
      a.remove();
      window.URL.revokeObjectURL(downloadUrl);
    })
    .catch(error => {
      msgInstance1.close();
      ElMessage.error('请求失败');
    });
}

async function generateReport() {
  if (isGenerating.value) {
    ElMessage.warning("报告正在生成，请勿重复点击");
    return;
  }

  isGenerating.value = true;
  progress.value = 0;
  showProgressDialog.value = true;

  const { productionBatch, startTime, endTime } = reportParams.value;

  const interval = setInterval(() => {
    if (progress.value < 90) {
      progress.value += Math.floor(Math.random() * 10);
    }
  }, 1000);

  try {
    const response = await request({
      url: 'http://127.0.0.1:9999/api/report/export/pdf',
      method: 'get',
      params: {
        productionBatch: productionBatch || '',
        startTime: startTime || '',
        endTime: endTime || ''
            },
      responseType: "blob",
      timeout: 60000,
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });

    clearInterval(interval);
    progress.value = 100;
    setTimeout(() => {
      showProgressDialog.value = false;
      isGenerating.value = false;
    }, 500);

    // let blob = response.data instanceof Blob ? response.data : new Blob([response.data], { type: "application/pdf" });
    // const downloadUrl = window.URL.createObjectURL(blob);
    // const a = document.createElement("a");
    // a.href = downloadUrl;
    // a.download = "report.pdf";
    // document.body.appendChild(a);
    // a.click();
    // a.remove();
    // window.URL.revokeObjectURL(downloadUrl);
    // ElMessage.success("PDF 报告已生成并下载成功");
    let rawData = response?.data ?? response;
    let blob = rawData instanceof Blob ? rawData : new Blob([rawData], { type: "application/pdf" });

    // 可选：检测 blob 内容是否太小（可能是错误信息）
    if (blob.size < 10240) {
      const reader = new FileReader();
      reader.onload = () => {
        console.warn("返回内容可能不是 PDF：", reader.result.slice(0, 200));
        ElMessage.error("生成报告失败，服务端返回的不是有效 PDF");
      };
      reader.readAsText(blob);
      return;
    }

    // 下载 PDF
    const downloadUrl = window.URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = downloadUrl;
    a.download = "report.pdf";
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => window.URL.revokeObjectURL(downloadUrl), 100);
    ElMessage.success("PDF 报告已生成并下载成功");
  } catch (error) {
    clearInterval(interval);
    showProgressDialog.value = false;
    isGenerating.value = false;
    ElMessage.error("生成报告失败，请稍后重试");
  }
}

// ECharts 图表配置数据
let templateOption = {
  title: {
    text: '分批次缺陷数据',
    subtext: '',
    left: 'center'
  },
  legend: {
    data: ['夹杂物', '补丁', '划痕', '其它缺陷'],
    top: '47%',
    left: 'center',
    padding: [20, 0, 0, 0]  // 增加上边距，使图例文字离顶部更远
  },
  tooltip: {
    trigger: 'axis',
    showContent: false
  },
  dataset: {
    source: [
      ['product', 'Batch001', 'Batch002', 'Batch003', 'Batch004', 'Batch005', 'Batch006'],
      ['夹杂物', 56.5, 82.1, 88.7, 70.1, 53.4, 85.1],
      ['补丁', 51.1, 51.4, 55.1, 53.3, 73.8, 68.7],
      ['划痕', 40.1, 62.2, 69.5, 36.4, 45.2, 32.5],
      ['其它缺陷', 25.2, 37.1, 41.2, 18, 33.9, 49.1]
    ]
  },
  xAxis: { type: 'category' },
  yAxis: { gridIndex: 0 },
  grid: { top: '55%' },
  series: [
    {
      name: '夹杂物',
      type: 'line',
      smooth: true,
      seriesLayoutBy: 'row',
      emphasis: { focus: 'series' }
    },
    {
      name: '补丁',
      type: 'line',
      smooth: true,
      seriesLayoutBy: 'row',
      emphasis: { focus: 'series' }
    },
    {
      name: '划痕',
      type: 'line',
      smooth: true,
      seriesLayoutBy: 'row',
      emphasis: { focus: 'series' }
    },
    {
      name: '其它缺陷',
      type: 'line',
      smooth: true,
      seriesLayoutBy: 'row',
      emphasis: { focus: 'series' }
    },
    {
      type: 'pie',
      id: 'pie',
      radius: '30%',
      center: ['50%', '25%'],
      emphasis: {
        focus: 'self'
      },
      label: {
        formatter: '{b}: {@[1]} ({d}%)'
      },
      encode: {
        itemName: 'product',
        value: 1,
        tooltip: 1
      }
    }
  ]
};


loadBaseData();
onMounted(() => {
  // 只初始化分批次缺陷数据图表
  const templateDom = document.getElementById('bar2');
  const templateChart = echarts.init(templateDom);
  templateChart.setOption(templateOption);
});
</script>

<style>
#chat-container {
  width: 600px;
  height: 100px;
  border: 1px solid #ccc;
  margin-bottom: 500px;
  overflow: hidden;
}

.card {
  padding: 0px;
  box-shadow: none;
}

.button-container {
  width: 100%;
  display: flex;
  margin: 0 5px;
  height: 120px;
  align-items: center;
}

.child-container {
  flex: 1;
  text-align: center;
}

/* 图片样式 */
.report-img {
  width: 70px;
  height: 60px;
  margin-right: 10px;
}

/* 按钮样式 */
.report-button {
  width: 80%;
  height: 60px;
  font-size: 18px;
  color: #fff;
  background-color: #409eff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
  white-space: nowrap;
}

.report-button:hover {
  background-color: #66b1ff;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

.report-button:active {
  background-color: #337ecc;
}
</style>
