<script>
    export default {
        name: 'ImageBgGradient',
    }
</script>

<template>
    <div class="c-image-bg-gradient">
        <div class="c-image-bg-gradient__content">
            <slot />
        </div>
        <div class="c-image-bg-gradient__img">
            <img src="@/assets/img/img-public.jpg"/>
        </div>
    </div>
</template>