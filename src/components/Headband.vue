<script>
    export default{
        props: ['items'],
    }
</script>

<template>
    <div class="c-headband">
        <div class="c-headband__track">
            <span class="c-headband__track__content"  >&nbsp;
                <template v-for="(item, index) in items" :key="index">
                    {{ item }}
                    <template v-if="(items.length -1) !== index">- </template>
                </template>
            </span>
            <span class="c-headband__track__content"  >
                <template v-for="(item, index) in items" :key="index">
                    {{ item }}
                    <template v-if="(items.length -1) !== index">- </template>
                </template>
            </span>
        </div>
    </div>

</template>
