<template>
  <div class="container py-4">
    <h2 class="mb-4">管理后台</h2>

    <ul class="nav nav-tabs mb-4">
      <li class="nav-item">
        <a class="nav-link" :class="{ active: tab === 'audit' }" href="#" @click.prevent="tab = 'audit'">
          审核管理 <span class="badge bg-danger">{{ pendingCount }}</span>
        </a>
      </li>
      <li class="nav-item">
        <a class="nav-link" :class="{ active: tab === 'users' }" href="#" @click.prevent="tab = 'users'">用户管理</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" :class="{ active: tab === 'foods' }" href="#" @click.prevent="tab = 'foods'">美食管理</a>
      </li>
    </ul>

    <!-- 审核管理 -->
    <div v-if="tab === 'audit'">
      <h4>待审核美食</h4>
      <div v-if="pendingFoods.content.length === 0" class="text-muted">暂无待审核内容</div>
      <div class="row">
        <div class="col-md-6 mb-3" v-for="food in pendingFoods.content" :key="food.id">
          <div class="card">
            <div class="card-body">
              <h5>{{ food.title }}</h5>
              <p class="text-muted">{{ food.description }}</p>
              <div class="mb-2">
                <span class="badge bg-secondary">{{ food.category }}</span>
                <span class="badge bg-info ms-1">{{ food.location }}</span>
              </div>
              <p class="mb-2">作者: {{ food.username }}</p>
              <div class="d-flex gap-2">
                <button class="btn btn-success btn-sm" @click="approveFood(food.id)">通过</button>
                <button class="btn btn-danger btn-sm" @click="rejectFood(food.id)">拒绝</button>
                <router-link class="btn btn-primary btn-sm" :to="'/food/' + food.id">查看详情</router-link>
              </div>
            </div>
          </div>
        </div>
      </div>
      <nav v-if="pendingFoods.totalPages > 1">
        <ul class="pagination">
          <li class="page-item" :class="{ disabled: pendingPage === 0 }">
            <a class="page-link" href="#" @click.prevent="changePendingPage(pendingPage - 1)">上一页</a>
          </li>
          <li class="page-item" v-for="i in pendingFoods.totalPages" :key="i" :class="{ active: pendingPage === i - 1 }">
            <a class="page-link" href="#" @click.prevent="changePendingPage(i - 1)">{{ i }}</a>
          </li>
          <li class="page-item" :class="{ disabled: pendingPage >= pendingFoods.totalPages - 1 }">
            <a class="page-link" href="#" @click.prevent="changePendingPage(pendingPage + 1)">下一页</a>
          </li>
        </ul>
      </nav>
    </div>

    <div v-if="tab === 'users'">
      <h4>用户列表</h4>
      <table class="table table-striped">
        <thead>
          <tr>
            <th>ID</th>
            <th>用户名</th>
            <th>邮箱</th>
            <th>角色</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in users.content" :key="user.id">
            <td>{{ user.id }}</td>
            <td>{{ user.username }}</td>
            <td>{{ user.email }}</td>
            <td>
              <span class="badge" :class="user.role === 'ADMIN' ? 'bg-danger' : 'bg-secondary'">
                {{ user.role }}
              </span>
            </td>
            <td>
              <button
                class="btn btn-sm btn-danger"
                @click="deleteUser(user.id)"
                :disabled="user.role === 'ADMIN'"
              >删除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div v-if="tab === 'foods'">
      <h4>美食列表</h4>
      <table class="table table-striped">
        <thead>
          <tr>
            <th>ID</th>
            <th>标题</th>
            <th>分类</th>
            <th>作者</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="food in foods.content" :key="food.id">
            <td>{{ food.id }}</td>
            <td>{{ food.title }}</td>
            <td>{{ food.category }}</td>
            <td>{{ food.username }}</td>
            <td>
              <button class="btn btn-sm btn-danger" @click="deleteFood(food.id)">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { adminAPI } from '../api'

const tab = ref('audit')
const users = ref({ content: [] })
const foods = ref({ content: [] })
const pendingFoods = ref({ content: [] })
const pendingPage = ref(0)
const pendingCount = ref(0)

const loadUsers = async () => {
  try {
    const res = await adminAPI.getUsers()
    users.value = res.data
  } catch (error) {
    console.error('加载失败', error)
  }
}

const loadFoods = async () => {
  try {
    const res = await adminAPI.getAllFoods()
    foods.value = res.data
  } catch (error) {
    console.error('加载失败', error)
  }
}

const loadPendingFoods = async (page = 0) => {
  try {
    const res = await adminAPI.getPendingFoods(page, 10)
    pendingFoods.value = res.data
    pendingPage.value = page
  } catch (error) {
    console.error('加载失败', error)
  }
}

const loadPendingCount = async () => {
  try {
    const res = await adminAPI.getPendingFoods(0, 1)
    pendingCount.value = res.data.totalElements
  } catch (error) {
    console.error('加载失败', error)
  }
}

const changePendingPage = (page) => {
  loadPendingFoods(page)
}

const approveFood = async (id) => {
  try {
    await adminAPI.approveFood(id)
    loadPendingFoods(pendingPage.value)
    loadPendingCount()
  } catch (error) {
    console.error('审核失败', error)
  }
}

const rejectFood = async (id) => {
  try {
    await adminAPI.rejectFood(id)
    loadPendingFoods(pendingPage.value)
    loadPendingCount()
  } catch (error) {
    console.error('审核失败', error)
  }
}

const deleteUser = async (id) => {
  if (!confirm('确定删除该用户？')) return
  try {
    await adminAPI.deleteUser(id)
    loadUsers()
  } catch (error) {
    console.error('删除失败', error)
  }
}

const deleteFood = async (id) => {
  if (!confirm('确定删除该美食？')) return
  try {
    await adminAPI.deleteFood(id)
    loadFoods()
    alert('删除成功')
  } catch (error) {
    alert('删除失败: ' + (error.response?.data?.message || error.message))
  }
}

onMounted(() => {
  loadPendingFoods()
  loadPendingCount()
  loadUsers()
  loadFoods()
})
</script>

<style scoped>
</style>
