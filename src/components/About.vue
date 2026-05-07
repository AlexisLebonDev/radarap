<script>
    import Bouton from '@/components/Bouton.vue'

    export default {
        name: 'About',
        props: ['title', 'description'],
        components: {
            Bouton,
        }
    }
</script>

<template>
    <div class="c-about">
        <div class="row gap-1">
            <div class="col-6-md">
                <div class="c-about__title__container">
                    <h2 class="c-about__title">{{ title }}</h2>
                </div>
            </div>

            <div class="col-6-md">
                <div class="c-about__content">
                    <p class="c-about__content__description">{{ description }}</p>
                    <Bouton class="c-about__content__btn" title="Découvre la sélection" :light='true'/>
                </div>
            </div>
        </div>  
    </div>

</template>