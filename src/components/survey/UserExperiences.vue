<template>
  <section>
    <base-card>
      <h2>Submitted Experiences</h2>
      <div>
        <base-button @click="loadSubmittedExperiences"
          >Load Submitted Experiences</base-button
        >
      </div>
      <p v-if="isLoading">Loading...</p>
      <ul v-else>
        <survey-result
          v-for="result in results"
          :key="result.id"
          :name="result.name"
          :rating="result.rating"
        ></survey-result>
      </ul>
    </base-card>
  </section>
</template>

<script>
import SurveyResult from './SurveyResult.vue';

export default {
  components: {
    SurveyResult,
  },
  data() {
    return {
      results: [],
      isLoading: false
    };
  },
  methods: {
    loadSubmittedExperiences() {
      fetch('/mock-data.json')
        .then((res) => res.json())
        .then((data) => {
          this.results = data;
          this.isLoading = false;
        })
        .catch((err) => {
          console.error('Fetch error:', err);
          this.isLoading = false;
        });
    },
  },

  mounted() {
     this.isLoading = true;
    setTimeout(() => {
      this.loadSubmittedExperiences();
    }, 3000);
  },
};
</script>

<style scoped>
ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
</style>
