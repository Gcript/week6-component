<script setup>
import { ref } from 'vue';
import MovieCard from './components/MovieCard.vue';
import PageHeader from './components/PageHeader.vue';

const movies = ref([
  {
    title: '인셉션',
    rating: 9.5,
    id: 1,
    poster: 'https://picsum.photos/seed/inception/300/450',
    tags: ['SF', '명작', '크리스토퍼 놀란'],
    isMot: true,
    isNew: false
  },
  {
    title: '어바웃 타임',
    rating: 9.2,
    id: 3,
    poster: 'https://picsum.photos/seed/abouttime/300/450',
    tags: ['로맨스', '인생영화'],
    isMot: false,
    isNew: false
  },
  {
    title: '다크 나이트',
    rating: 9.8,
    id: 4,
    poster: 'https://picsum.photos/seed/darkknight/300/450',
    tags: ['조커', '히어로', '액션'],
    isMot: true,
    isNew: true
  },
  {
    title: '기생충',
    rating: 8.9,
    id: 5,
    poster: 'https://picsum.photos/seed/parasite/300/450',
    tags: ['스릴러', '봉준호', '오스카'],
    isMot: false,
    isNew: true
  }
]);
</script>

<template>
  <div class="container">
    <PageHeader title="6주차 영화 추천 시스템" :count="movies.length" />
    <main class="movie-grid">
      <MovieCard v-for="m in movies" :key="m.id" :movie="m" />
    </main>
  </div>
</template>

<style scoped>
.container {
  padding: 50px;
  max-width: 1100px;
  margin: 0 auto;
  background-color: #f1f2f6;
  min-height: 100vh;
}

.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 35px;
}
</style>
