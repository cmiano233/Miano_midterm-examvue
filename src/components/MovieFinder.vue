<template>
  <div class="container mt-4">
    <h2 class="mb-3">🎬 Movie Finder</h2>

    <form @submit.prevent="searchMovies" class="mb-4">
      <div class="mb-3">
        <label class="form-label">Movie Title</label>
        <input
          v-model="query"
          type="text"
          class="form-control"
          placeholder="Enter movie title"
        />
        <small v-if="!query" class="text-danger">Movie title is required</small>
      </div>
      <button class="btn btn-primary" :disabled="!query">Search</button>
    </form>

    <div v-if="error" class="alert alert-danger">{{ error }}</div>

 
    <div v-if="movies.length" class="row">
      <div v-for="movie in movies" :key="movie.imdbID" class="col-md-4 mb-3">
        <div class="card h-100 shadow-sm">
          <img
            :src="movie.Poster"
            class="card-img-top"
            alt="Poster"
            v-if="movie.Poster !== 'N/A'"
          />
          <div class="card-body">
            <h5 class="card-title">{{ movie.Title }}</h5>
            <p class="card-text">Year: {{ movie.Year }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- No Results -->
    <div v-else-if="searched && !movies.length" class="alert alert-warning">
      No movies found. Try another title.
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const query = ref("");
const movies = ref([]);
const error = ref("");
const searched = ref(false);

const searchMovies = async () => {
  try {
    error.value = "";
    movies.value = [];
    searched.value = true;

    const res = await fetch(
      https://www.omdbapi.com/?apikey=YOUR_API_KEY&s=${query.value}
    );
    const data = await res.json();

    if (data.Response === "False") {
      throw new Error(data.Error);
    }

    movies.value = data.Search;
  } catch (e) {
    error.value = e.message;
  }
};
</script>