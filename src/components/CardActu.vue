<script>
    export default {
        props: ['title']
    }
</script>

<template>
    <div class="c-card-actu">
        <div class="c-card-actu__img">
            <img src="@/assets/img/fondcardactu1.jpg" alt="imgconcert" class="c-card-actu__img__visual"/>
        </div>

        <div class="c-card-actu__content">
            <a href="#" class="c-card-actu__content__title">{{ title }}</a>
            <span class="c-card-actu__content__btn">Lire la suite</span>
        </div>
    </div>
</template>