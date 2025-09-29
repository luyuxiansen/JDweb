<script setup>
import { ref, onMounted } from 'vue'
import img1 from '@/assets/Crl_img/img1.png'
import img2 from '@/assets/Crl_img/img2.png'
import img3 from '@/assets/Crl_img/img3.png'
import img4 from '@/assets/Crl_img/img4.png'
import img5 from '@/assets/Crl_img/img5.png'
import img6 from '@/assets/Crl_img/img6.png'


const images = [
  img1,
  img2,
  img3,
  img4,
  img5,
  img6
]
const current = ref(0)
let timer = null

function next() {
  current.value = (current.value + 1) % images.length
}
function prev() {
  current.value = (current.value - 1 + images.length) % images.length
}

onMounted(() => {
  timer = setInterval(next, 2500)
})
</script>

<template>
  <div class="carousel">
    <img :src="images[current]" class="carousel-img" alt="轮播图" />
    <div class="carousel-controls">
      <button @click="prev">‹</button>
      <button @click="next">›</button>
    </div>
    <div class="carousel-dots">
      <span
        v-for="(img, idx) in images"
        :key="idx"
        :class="{ active: idx === current }"
        @click="current = idx"
      ></span>
    </div>
  </div>
</template>

<style scoped>
.carousel {
  position: relative;
  height: 95%;
  margin: 0;
  overflow: hidden;
  background: #eee;
  border-radius: 18px;
  border: 0;
  flex: 3;
  align-self: center;
}
.carousel-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.carousel-controls {
  position: absolute;
  top: 50%;
  width: 100%;
  display: flex;
  justify-content: space-between;
  transform: translateY(-50%);
  pointer-events: none;
}
.carousel-controls button {
  pointer-events: auto;
  background: rgba(0,0,0,0.4);
  color: #fff;
  border: none;
  font-size: 28px;
  padding: 4px 16px;
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s;
}
.carousel-controls button:hover {
  background: rgba(0,0,0,0.7);
}
.carousel-dots {
  position: absolute;
  bottom: 14px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
}
.carousel-dots span {
  display: block;
  width: 10px;
  height: 10px;
  background: #fff;
  border-radius: 50%;
  opacity: 0.5;
  cursor: pointer;
  transition: opacity 0.2s;
}
.carousel-dots .active {
  opacity: 1;
  background: #e4393c;
}
</style>