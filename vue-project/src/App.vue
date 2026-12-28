<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
import wabbitVideo from '../../wabbit.mp4'
const timer = new Date();

function formatTimeHM(milis: number): string {
  const pad = (num: number): string => num < 10 ? `0${num}` : String(num)

  const H = pad(Math.floor(milis/(3600*1000)))
  const M = pad((milis/1000) % 60)

  return `${H}:${M}`
}

</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld :msg='`Es ist ${timer.getHours().toString()}:${timer.getMinutes().toString()}`' />
    </div>
  </header>

  <main>
    <TheWelcome />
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
