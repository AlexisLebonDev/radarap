<script>
import ImageBgGradient from '@/components/ImageBgGradient.vue';
import Follow from '@/components/Follow.vue';

export default {
  name: 'AboutView',
  components: { 
    ImageBgGradient,
    Follow,
  }
}
</script>

<template>
  <div>
    <h1>This is an about page</h1>
    <ImageBgGradient>
      <div class="container">
        <div class="row gap-3">
          <div class="col-6-md">
            <h2>C'est quoi ?</h2>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Eveniet autem obcaecati repellendus nobis. Odio veritatis, dignissimos beatae provident sapiente vitae.</p>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Eveniet autem obcaecati repellendus nobis. Odio veritatis, dignissimos beatae provident sapiente vitae.</p>
          </div>
          <div class="col-6-md">
            <h2>C'est qui ?</h2>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Eveniet autem obcaecati repellendus nobis. Odio veritatis, dignissimos beatae provident sapiente vitae.</p>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Eveniet autem obcaecati repellendus nobis. Odio veritatis, dignissimos beatae provident sapiente vitae.</p>
          </div>
        </div>
        <Follow />
      </div>
    </ImageBgGradient>
  </div>
</template>

