<script>
import Logo from '@/components/Logo.vue'

    export default {
        name: 'Nav',
        components : {
            Logo,

        },
        data() {
            return {
                isContainerOpen: false,
            };
        },
    };

</script>

<template>
    <div class="c-nav" :class="{ 'active': isContainerOpen }">
        <div class="c-nav__burger"  >
            <button class="c-nav__burger__btn" @click="isContainerOpen = !isContainerOpen">
                <span></span>
                <span></span>
                <span></span>
            </button>
        </div>
        <div class="c-nav__container">
            <div class="c-nav__container__links">
                <ul>
                    <li><router-link to="/">ACCUEIL</router-link></li>
                    <li><router-link to="/about">A PROPOS</router-link></li>
                    <li><router-link to="/artist">ARTISTES</router-link></li>
                    <li><router-link to="/news">ACTUS</router-link></li>
                    <li><router-link to="/contact">CONTACT</router-link></li>
                </ul>
            </div>
            <div class="c-nav__container__logo">
                <Logo />
            </div>
        </div>
    </div>
</template>