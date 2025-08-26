<template>
  <div>
    <h2>Movies</h2>
    <ul>
      <li v-for="movie in movies" :key="movie.title"
          :class="movie.rating >= 8 ? 'top-rated' : 'average-rated'">
        {{ movie.title }} -
        <span v-if="showRatings">{{ toStars(movie.rating) }}</span>
      </li>
    </ul>

    <p>Average Rating: {{ averageRating }}</p>
  </div>
</template>

<script>
import { toStars } from "../utils.js";

export default {
  name: "Movies",
  data() {
    return {
      showRatings: true,
      movies: [
        { title: "Inception", rating: 9 },
        { title: "Interstellar", rating: 8 },
        { title: "The Matrix", rating: 9 },
        { title: "Avatar", rating: 7 }
      ]
    };
  },
  computed: {
    averageRating() {
      const total = this.movies.reduce((sum, m) => sum + m.rating, 0);
      return (total / this.movies.length).toFixed(1);
    }
  },
  methods: {
    toStars
  }
};
</script>

<style scoped>
.top-rated {
  color: gold;
  font-weight: bold;
}
.average-rated {
  color: gray;
}
</style>
