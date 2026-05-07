<script>
    export default {
        props: ['title','light']
    }
</script>

<template>
    <button class="c-btn" :class="light ? 'c-btn--white' : 'c-btn--black'" >{{ title }}</button>
</template>
