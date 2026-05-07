<script>
    import Informations from '@/components/Informations.vue'
    import Follow from '@/components/Follow.vue'

        export default {
            name: "ContactView",
            components: {
                Informations,
                Follow,
            }
        }
</script>

<template>
    <h1>CONTACT</h1>
    <div>
        <Informations address="16 rue des Archers 69002 LYON" mail="noreply@radarap.com" phone="07.51.66.52.66" />
        <div class="follow">
            <Follow />
        </div>
    </div>
</template>
