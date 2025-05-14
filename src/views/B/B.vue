<template>
  <div class="b-container">
    <div class="header">
      <div class="header-left">
        <h1><el-icon><Document /></el-icon>B页面首页</h1>
        <el-tag type="info" effect="plain" class="version-tag">Version 1.0</el-tag>
      </div>
      <div class="user-info">
        <span class="welcome">欢迎，</span>
        <el-avatar :size="32" class="user-avatar">
          <el-icon><User /></el-icon>
        </el-avatar>
        <span class="username">{{ username }}</span>
        <el-tooltip content="退出登录" placement="bottom">
          <button class="logout-btn" @click="handleLogout">
            <el-icon><SwitchButton /></el-icon> 退出登录
          </button>
        </el-tooltip>
      </div>
    </div>
    <div class="welcome-section">
      <el-card class="welcome-card">
        <template #header>
          <div class="card-header">
            <el-icon><Document /></el-icon>
            <span>数据列表</span>
          </div>
        </template>
        <div class="welcome-content">
          <el-empty v-if="loading === false && dataList.length === 0" description="暂无数据" />
          <el-skeleton v-if="loading" rows="4" animated />
          <div v-else>
            <el-card v-for="item in paginatedData" :key="item.id" class="data-item-card" shadow="hover">
              <div class="data-item-header">
                <span class="data-title">{{ item.articleTitle || '无标题' }}</span>
                <div class="data-actions">
                  <el-button type="primary" size="small" @click="downloadFile(item.fileId)">
                    下载文献
                  </el-button>
                  <el-button type="success" size="small" @click="downloadQAFile(item.fileId)">
                    下载QA对
                  </el-button>
                </div>
              </div>
            </el-card>
            <div class="pagination-bar">
              <el-pagination
                v-model:current-page="currentPage"
                v-model:page-size="pageSize"
                :total="dataList.length"
                :page-sizes="[10, 20, 50]"
                layout="total, sizes, prev, pager, next, jumper"
                @size-change="val => { pageSize.value = val; currentPage.value = 1; }"
                @current-change="val => { currentPage.value = val; }"
              />
            </div>
          </div>
        </div>
      </el-card>
    </div>
  </div>
</template>

<script setup>
import { baseURL, ip } from '@/config/baseURL';
import { ref, onMounted, computed } from 'vue';
import { useRouter } from 'vue-router';
import { Document, User, SwitchButton } from '@element-plus/icons-vue';
import { ElMessage } from 'element-plus';
import axios from 'axios';

const router = useRouter();
const username = ref(localStorage.getItem('username') || '用户');
const dataList = ref([]);
const loading = ref(false);
const currentPage = ref(1);
const pageSize = ref(10);

const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value;
  const end = start + pageSize.value;
  return dataList.value.slice(start, end);
});

function handleLogout() {
  localStorage.removeItem('isLoggedIn');
  localStorage.removeItem('username');
  localStorage.removeItem('userRole');
  localStorage.removeItem('token');
  router.push('/login');
}

function getStatusText(status) {
  const statusMap = {
    7: '审核通过',
    1: '审核未通过',
    '-1': '处理失败',
    0: '待处理',
    8: '处理失败',
    9: '等待处理',
    2: '审核成功',
    3: '等待标记',
    5: '等待专业老师审核',
    'pending': '待处理',
    'processing': '处理中',
    'completed': '已完成',
    'failed': '处理失败',
  };
  return statusMap[status] || '未知状态';
}
function getStatusTagType(status) {
  const typeMap = {
    7: 'success',
    1: 'danger',
    '-1': 'danger',
    0: 'info',
    8: 'danger',
    9: 'info',
    2: 'success',
    3: 'warning',
    5: 'primary',
    'pending': 'warning',
    'processing': 'primary',
    'completed': 'success',
    'failed': 'danger',
  };
  return typeMap[status] || 'info';
}
function formatTime(time) {
  if (!time) return '-';
  try {
    return new Date(time).toLocaleString();
  } catch {
    return time;
  }
}

async function fetchData() {
  loading.value = true;
  try {
    const res = await axios.get(ip + '/api/b', {
      headers: { auth: localStorage.getItem('auth') }
    });
    console.log("返回的数据", res.data);
    if (res.data && res.data.code === 200) {
      dataList.value = res.data.data || [];
    } else {
      dataList.value = [];
      ElMessage.error(res.data?.msg || '获取数据失败');
    }
  } catch (e) {
    dataList.value = [];
    ElMessage.error('获取数据失败');
  } finally {
    loading.value = false;
  }
}

function downloadFile(fileId) {
  if (!fileId) {
    ElMessage.error('文件ID无效，无法下载');
    return;
  }
  // const url = `http://10.137.10.169:8080/api/file/download/${fileId}`;
  const url = ip + `/api/file/download/${fileId}`;
  const link = document.createElement('a');
  link.href = url;
  link.setAttribute('download', '');
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  ElMessage.success('文献下载已开始');
}

async function downloadQAFile(fileId) {
  if (!fileId) {
    ElMessage.error('文件ID无效，无法下载QA对');
    return;
  }
  try {
    const res = await axios.get(ip + `/api/Static/qa/${fileId}`, {
      headers: { auth: localStorage.getItem('token') }
    });
    
    if (res.data.code === 200 && res.data.data) {
      // 将QA对数据转换为特定格式的JSON
      const qaData = res.data.data.map(qa => ({
        instruction: qa.instruction || '',
        output: qa.output || '',
        input: '',
        system: ''
      }));
      
      // 创建并下载JSON文件
      const jsonStr = JSON.stringify(qaData, null, 2);
      const blob = new Blob([jsonStr], { type: 'application/json' });
      const url = window.URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', `QA对_${fileId}.json`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      window.URL.revokeObjectURL(url);
      
      ElMessage.success('QA对下载成功');
    } else {
      throw new Error(res.data?.msg || '获取QA对数据失败');
    }
  } catch (error) {
    console.error('下载QA对失败:', error);
    ElMessage.error('下载QA对失败');
  }
}

onMounted(fetchData);
</script>

<style scoped>
.b-container {
  width: 100%;
  min-width: 1200px;
  padding: 30px;
  box-sizing: border-box;
  position: relative;
  background-color: #f5f7fa;
  min-height: 100vh;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
}
.header h1 {
  color: #2c3e50;
  font-size: 24px;
  margin: 0;
}
.user-info {
  display: flex;
  align-items: center;
  gap: 15px;
}
.welcome {
  font-size: 16px;
  color: #606266;
}
.username {
  font-size: 16px;
  font-weight: 600;
  color: #409EFF;
  margin: 0 10px;
}
.logout-btn {
  background-color: #f56c6c;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 10px 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}
.logout-btn:hover {
  background-color: #e64242;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(245, 108, 108, 0.3);
}
.welcome-section {
  margin-top: 40px;
}
.welcome-card {
  padding: 30px;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
}
.card-header {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 18px;
  color: #303133;
  font-weight: 600;
}
.welcome-content {
  font-size: 16px;
  color: #606266;
  padding: 20px 0 0 0;
}
.version-tag {
  font-size: 12px;
}
.user-avatar {
  background-color: #409EFF;
  color: white;
}
.data-item-card {
  margin-bottom: 18px;
}
.data-item-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}
.data-title {
  font-size: 17px;
  font-weight: 600;
  color: #2c3e50;
}
.data-item-info {
  font-size: 14px;
  color: #444;
  line-height: 1.8;
  word-break: break-all;
}
.pagination-bar {
  margin-top: 24px;
  display: flex;
  justify-content: center;
}
.data-actions {
  display: flex;
  gap: 10px;
  margin-left: 20px;
}
</style>
