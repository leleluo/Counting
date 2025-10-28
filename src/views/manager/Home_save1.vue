<template> 
  <div>
    <div id="coze-container"></div>
  </div>
  <div>
    <div style="display: flex">
      <div style="flex: 1; margin-right: 5px; display: flex; height: 120px; align-items: center" class="card">
        <div style="flex: 1; text-align: center">
          <img src="@/assets/imgs/科研项目.png" alt="" style="width: 70px; height: 60px">
        </div>
        <div style="flex: 1">
          <div style="font-size: 20px; display: inline-block;">检测记录数量</div>
          <div style="font-size: 20px; margin-top: 10px; font-weight: bold; text-align: center; margin-left: 10px; display: inline-block;">{{ totalRecords }}</div>
        </div>
      </div>
      <div style="flex: 1; margin: 0 5px; display: flex; height: 120px; align-items: center" class="card">
        <div style="flex: 1; text-align: center">
          <img src="@/assets/imgs/反馈.png" alt="" style="width: 70px; height: 60px">
        </div>
        <div style="flex: 1">
          <div style="font-size: 20px; display: inline-block;">零件缺陷分类</div>
          <div style="font-size: 20px; margin-top: 10px; font-weight: bold ;margin-left: 10px; display: inline-block;">4</div>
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

      <!-- 当 reportUrl 有值时，在页面中嵌入 iframe 显示 Excel 文件 -->
      <div v-if="reportUrl" style="margin-top: 20px;">
        <iframe :src="reportUrl" style="width:100%; height:600px;" frameborder="0"></iframe>
      </div>
    </div>
    <div style="margin-top: 10px; display: flex">
      <div id="pie" style="flex: 1; margin-left: 5px; height: 400px" class="card"></div>
      <div id="bar1" style="flex: 1; margin-left: 5px; height: 400px" class="card"></div>
    </div>
    <div style="margin-top: 10px; display: flex">
      <div id="bar2" style="flex: 1; margin-right: 5px; height: 500px" class="card"></div>
      <div id="line" style="flex: 1; margin-left: 5px; height: 500px" class="card"></div>
    </div>
  </div>
</template>

<script setup>
import request from "@/utils/request.js";
import { ElMessage } from "element-plus";
import * as echarts from "echarts";
import { reactive, onMounted, ref } from "vue";
import axios from 'axios';
const totalRecords = ref(0);
// 动态加载 Coze SDK
function loadCozeSDK() {
  return new Promise((resolve, reject) => {
    const script = document.createElement("script");
    script.src = "https://lf-cdn.coze.cn/obj/unpkg/flow-platform/chat-app-sdk/1.2.0-beta.4/libs/cn/index.js";
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

// 页面挂载后加载 SDK 并初始化智能体
onMounted(async () => {
  try {
    await loadCozeSDK();
    if (window.CozeWebSDK) {
      new window.CozeWebSDK.WebChatClient({
        config: {
          bot_id: '7479677402617724962',
        },
        componentProps: {
          title: 'Coze',
        },
        auth: {
          type: 'token',
          token: 'pat_tfd6vAq2xzMxHjhUDQzaMDIz5vhPJ9qLJlewAdiYVzRRyDuXWQTHTOnL8NWKoeGn',
          onRefreshToken: () => 'pat_tfd6vAq2xzMxHjhUDQzaMDIz5vhPJ9qLJlewAdiYVzRRyDuXWQTHTOnL8NWKoeGn'
        },
        chatBot: {
          title: "Kids' Playmate | Snowy",
          uploadable: true,
          width: 500,
          el: document.getElementById('chat-container'),
          onHide: () => {},
          onShow: () => {},
        }
      });
    } else {
      console.error('Coze SDK 加载失败');
    }
  } catch (error) {
    console.error('加载 Coze SDK 出错:', error);
  }
});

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
  // 显示消息提示，duration 设置为 0 表示消息一直显示，后续可手动关闭
  const msgInstance = ElMessage({
    message: '正在导出 Excel，请耐心等待',
    type: 'success',
    duration: 0
  });

  const { productionBatch, startTime, endTime } = reportParams.value;
  const url = `http://localhost:9999/api/report/export/excel?productionBatch=${encodeURIComponent(productionBatch)}&startTime=${encodeURIComponent(startTime)}&endTime=${encodeURIComponent(endTime)}`;
  
  request.get(url, {
    responseType: 'blob',
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })
  .then(res => {
    // 请求成功后关闭提示消息
    msgInstance.close();

    console.log("后端返回内容:", res);
    let blob;
    // 如果返回的数据不是 Blob，则包装成 Blob 对象
    if (res.data instanceof Blob) {
      blob = res.data;
    } else {
      blob = new Blob([res], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
    }

    // 创建下载链接并触发下载
    const downloadUrl = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = downloadUrl;
    a.download = 'report.xlsx';
    document.body.appendChild(a);
    a.click();
    a.remove();
    window.URL.revokeObjectURL(downloadUrl);

    // **增加消息提示：Excel 下载成功**
    ElMessage.success('Excel 文件已导出并下载成功');
  })
  .catch(error => {
    // 请求失败时关闭提示消息
    msgInstance.close();
    console.error("导出 Excel 失败:", error);

    // **增加消息提示：Excel 导出失败**
    ElMessage.error('导出 Excel 失败，请稍后重试');
  });
}

// 生成报告函数：发送 token 及 productionBatch、startTime、endTime 参数，并下载后端返回的 PDF 文件
function generateReport() { 
  // 显示消息提示，duration设置为0表示消息一直显示，后续可手动关闭
  const msgInstance = ElMessage({
    message: '正在生成pdf报告，请耐心等待',
    type: 'success',
    duration: 0
  });

  const { productionBatch, startTime, endTime } = reportParams.value;
  const url = `http://localhost:9999/api/report/export/pdf?productionBatch=${encodeURIComponent(productionBatch)}&startTime=${encodeURIComponent(startTime)}&endTime=${encodeURIComponent(endTime)}`;
  request.get(url, {
    responseType: 'blob',
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })
  .then(res => {
    // 请求成功后关闭提示消息
    msgInstance.close();

    let blob;
    if (res.data instanceof Blob) {
      blob = res.data;
    } else {
      blob = new Blob([res], { type: 'application/pdf' });
    }
    const downloadUrl = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = downloadUrl;
    a.download = 'report.pdf';
    document.body.appendChild(a);
    a.click();
    a.remove();
    window.URL.revokeObjectURL(downloadUrl);
  })
  .catch(error => {
    // 请求失败时关闭提示消息
    msgInstance.close();
    console.error("生成报告请求失败:", error);
    ElMessage.error('生成报告失败');
  });
}

const loadStatisticsData = async () => {
  try {
    const response = await axios.get("http://localhost:9999/api/upload/statistics", {
      params: {
        productionBatch: "1",
        startTime: "2025-01-01",
        endTime: "2025-03-20",
        defectType: "3",
        current: "6",
        pageSize: "10"
      },
      headers: {
        Authorization: `Bearer ${token}`
      }
    });

    // 解析后端返回的数据
    const resData = response.data;

    if (resData.status === "success" && resData.data?.pagination) {
      totalRecords.value = resData.data.pagination.total;
    } else {
      ElMessage.error("获取数据失败");
    }
  } catch (error) {
    console.error("请求统计数据失败:", error);
    ElMessage.error("无法加载统计数据");
  }
};

// --- 以下为 ECharts 配置数据 ---
// 饼图数据配置
let rosePieOptions = {
  title: {
    text: '缺陷类型分布总览',
    subtext: '', 
    left: 'center'
  },
  legend: {
    top: 'bottom'
  },
  toolbox: {
    show: true,
    feature: {
      mark: { show: true },
      dataView: { show: true, readOnly: false },
      restore: { show: true },
      saveAsImage: { show: true }
    }
  },
  tooltip: {
    trigger: 'item',
    formatter: '{b}: {c} ({d}%)'
  },
  series: [
    {
      name: '缺陷类型占比',
      type: 'pie',
      radius: [30, 150],
      center: ['50%', '50%'],
      roseType: 'area',
      itemStyle: {
        borderRadius: 8
      },
      data: []
    }
  ]
};

// 折线图（柱状图1）数据配置
let bar1Options = {
  title: {
    text: '系统中零件检测的数量',
    subtext: '统计维度：系统检测数量',
    left: 'center'
  },
  xAxis: {
    type: 'category',
    data: ['2024-06-05', '2024-06-06', '2024-06-07', '2024-06-08', '2024-06-09', '2024-06-10', '2024-06-11'],
    axisLabel: {
      interval: 0,
      rotate: 15,
      textStyle: {
        color: '#666666',
        fontSize: 10
      }
    }
  },
  yAxis: {
    type: 'value'
  },
  tooltip: {
    trigger: 'axis',
    formatter: '{b}: {c}'
  },
  series: [
    {
      data: [116, 129, 135, 86, 73, 85, 73],
      type: 'line',
      smooth: false,
      itemStyle: {
        normal: {
          color: '#ffb6c1'
        }
      },
      lineStyle: {
        width: 2,
        color: new echarts.graphic.LinearGradient(0, 0, 1, 1, [
          { offset: 0, color: '#00bfff' },
          { offset: 1, color: '#00fa9a' }
        ])
      }
    }
  ]
};

// 模板图（柱状图2）数据配置
let templateOption = { 
  title: {
    text: '分批次缺陷数据',
    subtext: '', 
    left: 'center'
  },
  legend: {
    data: ['夹杂物', '补丁', '划痕', '其它缺陷'],
    top: '47%',
    left: 'center'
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

// 平滑折线图数据配置
let lineOptions = {
  title: {
    text: '分时间缺陷数据',
    subtext: '', 
    left: 'center'
  },
  xAxis: {
    type: 'category',
    data: ['2025-01-01', '2025-01-02', '2025-01-03', '2025-01-04', '2025-01-05']
  },
  yAxis: {
    type: 'value'
  },
  tooltip: {
    trigger: 'axis'
  },
  legend: {
    data: ['夹杂物', '划痕', '补丁', '其它缺陷'],
    top: '6%',
    left: 'center',
    bottom: '10%'
  },
  series: [
    {
      name: '夹杂物',
      type: 'bar',
      data: [],
      label: {
        show: false,
        position: 'insideBottom',
        distance: 15,
        align: 'left',
        verticalAlign: 'middle',
        rotate: 90,
        formatter: '{c}  {name|{a}}',
        fontSize: 16,
        rich: {
          name: {}
        }
      }
    },
    {
      name: '划痕',
      type: 'bar',
      data: [],
      label: {
        show: false,
        position: 'insideBottom',
        distance: 15,
        align: 'left',
        verticalAlign: 'middle',
        rotate: 90,
        formatter: '{c}  {name|{a}}',
        fontSize: 16,
        rich: {
          name: {}
        }
      }
    },
    {
      name: '补丁',
      type: 'bar',
      data: [],
      label: {
        show: false,
        position: 'insideBottom',
        distance: 15,
        align: 'left',
        verticalAlign: 'middle',
        rotate: 90,
        formatter: '{c}  {name|{a}}',
        fontSize: 16,
        rich: {
          name: {}
        }
      }
    },
    {
      name: '其它缺陷',
      type: 'bar',
      data: [],
      label: {
        show: false,
        position: 'insideBottom',
        distance: 15,
        align: 'left',
        verticalAlign: 'middle',
        rotate: 90,
        formatter: '{c}  {name|{a}}',
        fontSize: 16,
        rich: {
          name: {}
        }
      }
    }
  ]
};

loadBaseData();
onMounted(() => {
  // 初始化各图表
  // 玫瑰饼图
  loadStatisticsData();
  const pieDom = document.getElementById('pie');
  const pieChart = echarts.init(pieDom);
  rosePieOptions.series[0].data = [
    { name: '夹杂物', value: 40 },
    { name: '补丁', value: 30 },
    { name: '划痕', value: 20 },
    { name: '其它缺陷', value: 10 }
  ];
  pieChart.setOption(rosePieOptions);

  // 柱状图1
  const bar1Dom = document.getElementById('bar1');
  const bar1Chart = echarts.init(bar1Dom);
  bar1Options.xAxis.data = ['2000-06-05', '2000-06-06', '2000-06-07', '2000-06-08', '2000-06-09', '2000-06-10', '2000-06-11'];
  bar1Options.series[0].data = [116, 129, 135, 86, 73, 85, 73];
  bar1Chart.setOption(bar1Options);

  // 模板图（柱状图2）
  const templateDom = document.getElementById('bar2');
  const templateChart = echarts.init(templateDom);
  templateChart.setOption(templateOption);

  // 平滑折线图
  const lineDom = document.getElementById('line');
  const lineChart = echarts.init(lineDom);
  const templateData = {
    xAxis: ['2025-01-01', '2025-01-02', '2025-01-03', '2025-01-04', '2025-01-05'],
    seriesData: [
      [320, 332, 301, 334, 390],
      [220, 182, 191, 234, 290],
      [150, 232, 201, 154, 190],
      [98, 77, 101, 99, 40]
    ]
  };
  lineOptions.xAxis.data = templateData.xAxis;
  lineOptions.series[0].data = templateData.seriesData[0];
  lineOptions.series[1].data = templateData.seriesData[1];
  lineOptions.series[2].data = templateData.seriesData[2];
  lineOptions.series[3].data = templateData.seriesData[3];
  lineChart.setOption(lineOptions);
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
.card{
  padding:0px;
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
