<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
import wabbitVideo from '../../wabbit.mp4'
const timer = new Date();
const hours = timer.getHours()
const minutes = timer.getMinutes()

function pad(num: number): string{
  return `${num < 10 ? '0' : ''} ${num}`
}

</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld
        :msg='`Es ist
      ${pad(hours)}:${pad(minutes)}`' />
    </div>
  </header>

  <main>
    <div>
      Wallahi das wird noch
      <video autoplay controls>
        <source :src="wabbitVideo" type="video/mp4">
      </video>
    </div>
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
