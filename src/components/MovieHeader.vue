<template>
  <header>
    <h1>🎬 Movie Library - {{ subtitle }}</h1>
  </header>
</template>

<script>
export default {
  name: "MovieHeader",
  props: {
    subtitle: {
      type: String,
      required: true
    }
  }
};
</script>

<style scoped>
header {
  text-align: center;
  margin-bottom: 20px;
}
h1 {
  font-size: 24px;
  color: #333;
}
</style>
