<script>
    import Logo from '@/components/logo.vue';
    
    export default {
        name: 'Footer',
        components: {
            Logo,
        }
    }
</script>

<template>
    <div class="c-footer">
        <div class="row">
            <div class="col-6-sm">
                <div class="c-footer__logo">
                    <Logo />
                </div>
            </div>

            <div class="col-6-sm">
                <div class="c-footer__link">
                    <div class="row gap-3">

                        <div class="col-6 col-4-xs">
                            <div class="c-footer__link__container--map c-footer__link__container">
                                <h4>EXPLORE</h4>
                                <ul>
                                    <li>Accueil</li>
                                    <li>A Propos</li>
                                    <li>Artistes</li>
                                    <li>Actualités</li>
                                    <li>Playlist</li>
                                    <li>Mentions Légales</li>
                                </ul>
                            </div>
                        </div>

                        <div class="col-6 col-4-xs">
                            <div class="c-footer__link__container--media c-footer__link__container">
                                <h4>RESEAUX</h4>
                                <ul>
                                    <li>Instagram</li>
                                    <li>Facebook</li>
                                    <li>X / Twitter</li>
                                </ul>
                            </div>
                        </div>

                        <div class="col-6 col-4-xs">
                            <div class="c-footer__link__container--contact c-footer__link__container">
                                <h4>CONTACT</h4>
                                <span>Envoyez-nous un message</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>