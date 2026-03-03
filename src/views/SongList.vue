<template>
  <el-container style="height: 100vh">
    <el-aside width="200px" style="background-color: #304156; color: white;">
      <h3 style="text-align: center; padding: 20px 0;">后台管理</h3>
      <el-menu background-color="#304156" text-color="#fff" active-text-color="#409EFF">
        <el-menu-item index="1">🎵 歌曲管理</el-menu-item>
        <el-menu-item index="2">👥 歌手管理</el-menu-item>
      </el-menu>
    </el-aside>

    <el-container>
      <el-header style="border-bottom: 1px solid #ddd; display: flex; align-items: center;">
        <h2>音乐播放器系统</h2>
      </el-header>

      <el-main>
        <el-button type="primary" style="margin-bottom: 20px">添加歌曲</el-button>
        
        <el-table :data="songList" stripe style="width: 100%">
          <el-table-column prop="title" label="歌名" />
          <el-table-column prop="artist" label="歌手" />
          <el-table-column prop="album" label="专辑" />
          <el-table-column label="操作">
            <template #default="scope">
              <el-button size="small" type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
            </template>
          </el-table-column>
        </el-table>
      </el-main>
    </el-container>
  </el-container>
</template>

<script setup>
    import { ref, onMounted } from 'vue';
    import axios from 'axios';

    // 1. 准备一个响应式的“盒子”来装歌曲数据
    const songList = ref([]);

    // 2. 定义获取数据的函数
    const getSongs = async () => {
    try {
        const res = await axios.get('/api/songs');
        // 把 Mock 返回的数据赋值给响应式变量
        songList.value = res.data.data; 
    } catch (error) {
        console.error('获取歌曲失败:', error);
    }
    };

    // 3. 在组件挂载完成后立刻“取货”
    onMounted(() => {
    getSongs();
    });

    // 4. 删除逻辑（我们待会儿实现）
    const handleDelete = (id) => {
    console.log('准备删除 ID 为：', id);
    // 这里需要你思考删除逻辑...
    };
</script>

<style scoped>
    /* 简单的样式让列表好看一点 */
    .song-item {
    display: flex;
    align-items: center;
    padding: 10px;
    border-bottom: 1px solid #eee;
    gap: 15px;
    }
</style>