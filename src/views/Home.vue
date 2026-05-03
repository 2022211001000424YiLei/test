<template>
  <div>
    <div class="hero-carousel">
      <div
        class="hero-slide"
        v-for="(slide, index) in heroSlides"
        :key="index"
        :style="{ backgroundImage: `linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url(${slide.image})` }"
        v-show="currentSlide === index"
      >
        <div class="hero-content">
          <h1>{{ slide.title }}</h1>
          <p class="lead">{{ slide.subtitle }}</p>
        </div>
      </div>
      <!-- 轮播指示器 -->
      <div class="hero-indicators">
        <span
          v-for="(_, index) in heroSlides"
          :key="index"
          :class="{ active: currentSlide === index }"
          @click="goToSlide(index)"
        ></span>
      </div>
      <!-- 左右箭头 -->
      <button class="hero-arrow hero-arrow-left" @click="prevSlide">❮</button>
      <button class="hero-arrow hero-arrow-right" @click="nextSlide">❯</button>
    </div>

    <div class="container">
      <div class="mb-4">
        <div class="row justify-content-center">
          <div class="col-md-3 col-6 mb-3" v-for="category in categories" :key="category.name">
            <router-link :to="'/category/' + category.name" class="text-decoration-none">
              <div class="card category-card" :style="{ background: category.color }">
                <div class="card-body text-white text-center">
                  <h3>{{ category.icon }}</h3>
                  <h5>{{ category.name }}</h5>
                </div>
              </div>
            </router-link>
          </div>
        </div>
      </div>

      <h4 class="mb-3">🔥 热门美食</h4>
      <div class="row">
        <div class="col-md-3 mb-4" v-for="food in topFoods" :key="food.id">
          <div class="food-card card" @click="goToDetail(food.id)">
            <img :src="getImageUrl(food.imageUrl) || 'https://via.placeholder.com/300x200'" class="card-img-top" :alt="food.title">
            <div class="card-body">
              <h6 class="card-title">{{ food.title }}</h6>
              <p class="card-text text-muted">{{ food.location }}</p>
              <div class="d-flex justify-content-between align-items-center">
                <span class="text-warning">❤️ {{ food.likeCount }}</span>
                <small class="text-muted">{{ food.category }}</small>
              </div>
            </div>
          </div>
        </div>
      </div>

      <h4 class="mb-3 mt-4">📝 最新发布</h4>
      <div class="row">
        <div class="col-md-3 mb-4" v-for="food in latestFoods" :key="food.id">
          <div class="food-card card" @click="goToDetail(food.id)">
            <img :src="getImageUrl(food.imageUrl) || 'https://via.placeholder.com/300x200'" class="card-img-top" :alt="food.title">
            <div class="card-body">
              <h6 class="card-title">{{ food.title }}</h6>
              <p class="card-text text-muted">{{ food.location }}</p>
              <div class="d-flex justify-content-between align-items-center">
                <span class="text-warning">❤️ {{ food.likeCount }}</span>
                <small class="text-muted">{{ food.category }}</small>
              </div>
            </div>
          </div>
        </div>
      </div>

      <nav v-if="totalPages > 1">
        <ul class="pagination justify-content-center">
          <li class="page-item" :class="{ disabled: page === 0 }">
            <a class="page-link" href="#" @click.prevent="changePage(page - 1)">上一页</a>
          </li>
          <li class="page-item" v-for="i in totalPages" :key="i" :class="{ active: page === i - 1 }">
            <a class="page-link" href="#" @click.prevent="changePage(i - 1)">{{ i }}</a>
          </li>
          <li class="page-item" :class="{ disabled: page >= totalPages - 1 }">
            <a class="page-link" href="#" @click.prevent="changePage(page + 1)">下一页</a>
          </li>
        </ul>
      </nav>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { foodAPI } from '../api'
import { getImageUrl } from '../utils'

const router = useRouter()
const topFoods = ref([])
const latestFoods = ref([])
const page = ref(0)
const totalPages = ref(0)
const currentSlide = ref(0)

// 轮播图列表 - 把图片放到 frontend/public/images/ 目录
const heroSlides = [
  { image: '/images/bg2.jpg', title: '发现校园美食', subtitle: '分享美味，发现美食' },
  { image: '/images/cat-in-space-y5.jpg', title: '美食推荐', subtitle: '精选校园美食' }
]

// 轮播切换定时器
let slideTimer = null

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % heroSlides.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + heroSlides.length) % heroSlides.length
}

const goToSlide = (index) => {
  currentSlide.value = index
}

const startAutoPlay = () => {
  slideTimer = setInterval(nextSlide, 4000)
}

const stopAutoPlay = () => {
  if (slideTimer) {
    clearInterval(slideTimer)
    slideTimer = null
  }
}

const categories = [
  { name: '主食', icon: '🍚', color: 'linear-gradient(135deg, rgba(30,60,90,0.9), rgba(60,90,140,0.9))' },
  { name: '小吃', icon: '🍟', color: 'linear-gradient(135deg, rgba(40,60,100,0.9), rgba(70,100,150,0.9))' },
  { name: '饮品', icon: '🧋', color: 'linear-gradient(135deg, rgba(20,50,80,0.9), rgba(50,80,130,0.9))' },
  { name: '甜品', icon: '🍰', color: 'linear-gradient(135deg, rgba(35,55,95,0.9), rgba(65,95,145,0.9))' }
]

const loadFoods = async () => {
  try {
    const [topRes, latestRes] = await Promise.all([
      foodAPI.getTop(8),
      foodAPI.getAll(page.value, 12)
    ])
    topFoods.value = topRes.data
    latestFoods.value = latestRes.data.content
    totalPages.value = latestRes.data.totalPages
  } catch (error) {
    console.error('加载失败', error)
  }
}

const goToDetail = (id) => {
  router.push(`/food/${id}`)
}

const changePage = (newPage) => {
  page.value = newPage
  loadFoods()
}

onMounted(() => {
  loadFoods()
  startAutoPlay()
})

onUnmounted(() => {
  stopAutoPlay()
})
</script>

<style scoped>
.hero-carousel {
  position: relative;
  width: 100%;
  height: 350px;
  overflow: hidden;
  border-radius: 16px;
  margin: 20px;
}

.hero-slide {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity 0.8s ease;
}

.hero-content {
  text-align: center;
  color: white;
  z-index: 1;
}

.hero-content h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.hero-content .lead {
  font-size: 1.2rem;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

/* 轮播指示器 */
.hero-indicators {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  z-index: 2;
}

.hero-indicators span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
  cursor: pointer;
  transition: all 0.3s ease;
}

.hero-indicators span.active {
  background: white;
  transform: scale(1.2);
}

/* 左右箭头 */
.hero-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  color: white;
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 2;
}

.hero-arrow:hover {
  background: rgba(255, 255, 255, 0.5);
}

.hero-arrow-left {
  left: 20px;
}

.hero-arrow-right {
  right: 20px;
}

.category-card {
  border-radius: 12px;
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
.category-card:hover {
  transform: translateY(-4px) scale(1.02);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}
</style>
