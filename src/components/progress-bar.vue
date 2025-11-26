<template>
  <div class="progressBar">
    <div class="bar" :style="{ width: calcWidth() + '%' }"></div>
    <span class="label">{{ a }} / {{ b }}</span>
  </div>
</template>

<script>
export default {
  name: 'progress-bar',
  props: ['a', 'b'],
  methods: {
    calcWidth() {
      if (this.b == 0) return 0
      var w = (this.a / this.b) * 100
      if (w > 100) {
        w = 100
      }
      return w
    }
  }
}
</script>

<style scoped>
.progressBar {
  height: 24px;
  background: #e0e0e0;
  border-radius: 12px;
  position: relative;
  overflow: hidden;
}

.bar {
  height: 100%;
  background: #42b883;
  transition: width 0.3s;
}

.label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 12px;
  font-weight: bold;
}
</style>
