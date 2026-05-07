<script>
    export default {
        props: ['name']
    }
</script>

<template>
    <div class="c-card-artist">
        <img src="./../assets/img/fixpensill.jpg" alt="Photo de {{ name }}" class="c-card-artist__img" />
        <span class="c-card-artist__title">{{ name }}</span>
    </div>
</template>