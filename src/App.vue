<script>
import Bouton from '@/components/Bouton.vue'
import CardActu from '@/components/CardActu.vue'
import Banner from '@/components/banner.vue'
import Logo from '@/components/Logo.vue'
import CardArtist from '@/components/CardArtist.vue'
import Follow from '@/components/Follow.vue'
import About from '@/components/About.vue'
import Informations from '@/components/Informations.vue'
import Footer from '@/components/footer.vue'
import Nav from '@/components/Nav.vue'
import Headband from '@/components/Headband.vue'

    export default {
        name: 'App',
        components: {
            Bouton,
            CardActu,
            Banner,
            Logo,
            CardArtist,
            Follow,
            About,
            Informations,
            Footer,
            Nav,
            Headband,
        },
        data() {
            return {
                artist: ['Artist1', 'Artist2', 'Artist3', 'Artist4', 'Artist5', 'Artist6', 'Artist7', 'Artist8', 'Artist9', 'Artist10', 'Artist11 -']
            }
        } 
    }
</script>

<template>
    <div>
        <!-- <Bouton title="Découvre la sélection" :light='true'/>
        <Bouton title="Voir plus d'actualités" :light="false"/>
        <CardActu title='Ouverture du festival "Hip Hop en Scène !" le 30 juin 2024 !' /> -->
        <!-- <Banner />  -->
        <!-- <About title="C'est quoi RADARAP ?" description="Passioné de rap et toujours à la recherche d'artistes talentueux ? RADARap est fait pour toi ! Explore des talents méconnus à travers une playlist aléatoire immersive. Plongez dans un monde musical diversifié, découvrez de nouveaux artistes et soutenez la scène émergente. Rejoignez-nous pour une expérience de découverte unique."/> -->

        <!-- <CardArtist name="Fixpensill"/> -->
        <!-- <Follow /> -->
        <!-- <CardActu title="Nouveau festival dans le Rhône !" /> -->

        <!-- <div>
            EXEMPLE GRILLE

            <div class="container">
                <div class="row">
                    <div class="col-6-lg">
                        Je prends 6 colonne sur écran standard ! Et 12 en plus petit ecran
                    </div>
                    <div class="col-6-lg col-8-md col-10">
                        Je prends 6 colonne sur écran standard ! Et 8 en plus petit ecran, et 10 en mobile
                    </div>
                </div>
            </div>

        </div> -->
        <!-- <Informations address="16 rue des Archers 69002 LYON" mail="noreply@radarap.com" phone="07.51.66.52.66" /> -->

        <Nav />
        <router-view />
        <Footer />
    </div>


</template>
