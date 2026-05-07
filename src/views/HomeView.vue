<script>
import Banner from '@/components/banner.vue'
import About from '@/components/About.vue'


export default {
        name: 'HomeView',
        components: {
          Banner,
          About,
        },
    }
</script>

<template>
  <Banner />
  <About title="C'est quoi RADARAP ?" description="Passioné de rap et toujours à la recherche d'artistes talentueux ? RADARap est fait pour toi ! Explore des talents méconnus à travers une playlist aléatoire immersive. Plongez dans un monde musical diversifié, découvrez de nouveaux artistes et soutenez la scène émergente. Rejoignez-nous pour une expérience de découverte unique."/>

</template>
