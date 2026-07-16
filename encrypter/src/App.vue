<script setup>
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld msg="You did it!" />
    </div>
  </header>

  <main>
    <TheWelcome />
  </main>
</template>
<script>
import CryptoJS from 'crypto-js';
export default {
  name: "Home",
  mounted() {
    let key = 'base64:VSOD9YF3MsYL/SYJx3Igg/qJzgeW1AqcMuOlq9t6tT4=';

    let ciphertext = CryptoJS.DES.encrypt('nagata12', key).toString();
    console.log(ciphertext);

    let bytes  = CryptoJS.DES.decrypt(ciphertext, key);
    let originalText = bytes.toString(CryptoJS.enc.Utf8);

    console.log(originalText); // 'my message'
  }
}
</script>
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
