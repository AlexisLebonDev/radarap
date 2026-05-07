<script>
export default{
    props: ['address','mail', 'phone']
}
</script>

<template>
    <div class="c-info">
        <div class="row gap-3">
            <div class="col-4-sm">
                <div class="c-info__container c-info_container--adress">
                            <svg width="50" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" x="0px" y="0px" viewBox="0 0 100 125" enable-background="new 0 0 100 100" xml:space="preserve"><g><path fill="#ffffff" d="M50.2,19.5c-16,0-21.3,14.5-21.3,21.1c0,6.7,3.4,15.9,6.5,21.6c5,9.1,13.4,17.7,13.7,18.1l1.1,1.1l1.1-1.1   c0.4-0.4,8.7-9,13.7-18.1c3.1-5.7,6.5-14.9,6.5-21.6C71.6,34,66.2,19.5,50.2,19.5z M62.4,60.8c-3.8,6.9-9.7,13.6-12.2,16.3   c-2.4-2.6-8.4-9.4-12.2-16.3c-3.1-5.6-6.1-14.3-6.1-20.1c0-5.7,4.6-18.1,18.3-18.1c13.7,0,18.3,12.4,18.3,18.1   C68.6,46.5,65.5,55.2,62.4,60.8z"/><path fill="#ffffff" d="M49.9,27.2c-7.6,0-13.8,6.2-13.8,13.8s6.2,13.8,13.8,13.8s13.8-6.2,13.8-13.8S57.5,27.2,49.9,27.2z    M49.9,51.7c-5.9,0-10.8-4.8-10.8-10.8c0-5.9,4.8-10.8,10.8-10.8c5.9,0,10.8,4.8,10.8,10.8C60.7,46.9,55.9,51.7,49.9,51.7z"/></g></svg>
                            <a href="www.google.fr">{{ address }}</a>
                </div>
            </div>
            <div class="col-4-sm">
                <div class="c-info__container c-info__container--mail">
                            <svg width="50" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:cc="http://creativecommons.org/ns#" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg" xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd" xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape" version="1.1" x="0px" y="0px" viewBox="0 0 100 125"><g transform="translate(0,-952.36218)"><path style="text-indent:0;text-transform:none;direction:ltr;block-progression:tb;baseline-shift:baseline;color:#000000;enable-background:accumulate;" d="m 15.03125,978.36218 70.0625,0 c 1.5645,0 2.65033,0.3172 3.40625,0.9062 -12.1556,9.5087 -23.77151,19.83661 -36,29.18752 -1.71721,0.8409 -3.28279,0.8409 -5,0 -12.01716,-9.64761 -24.01341,-19.43152 -36,-29.15632 0.76878,-0.61 1.88582,-0.9374 3.53125,-0.9374 z m 74.625,2.5312 c 0.23017,0.6354 0.34375,1.4206 0.34375,2.375 l 0,38.00002 c 0,1.8771 -0.45817,3.1029 -1.21875,3.875 -0.76058,0.7721 -1.93801,1.2188 -3.75,1.2188 l -69.9375,0 c -1.8766,0 -3.10303,-0.4552 -3.875,-1.2188 C 10.44678,1024.3798 10,1023.1914 10,1021.3622 l 0,-38.00002 c 0,-0.984 0.13599,-1.784 0.375,-2.4376 12.13488,9.6692 24.01591,19.71942 36.1875,29.31262 2.23851,1.1192 4.63649,1.1192 6.875,0 12.078,-9.7377 24.15427,-19.56042 36.21875,-29.34382 z" fill="#ffffff" fill-opacity="1" stroke="none" marker="none" visibility="visible" display="inline" overflow="visible"/></g></svg>
                            <a href="mailto:{{ mail }}">{{ mail }}</a>
                </div>
            </div>
                <div class="col-4-sm">
                        <div class="c-info__container c-info__container--phone">
                                    <svg width="30" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 30" version="1.1" x="0px" y="0px"><title>action_027-phone-device-call-contact</title><desc>Created with Sketch.</desc><g stroke="none" stroke-width="1" fill="none" fill-rule="evenodd"><g transform="translate(-312.000000, -168.000000)" fill-rule="nonzero" fill="#ffffff"><g transform="translate(312.000000, 168.000000)"><path d="M16.7830454,14.6992962 C17.3370136,14.1336488 18.2374697,14.1253571 18.802576,14.6850791 L23.5820872,19.4163438 C24.1341956,19.966603 24.1546696,20.8625698 23.5512476,21.4827503 L21.7609108,22.9287396 C20.794246,23.7289381 18.8618985,24.0864484 16.6045417,23.5951884 C13.5553106,22.9315958 10.1145007,20.8448494 6.38502611,17.0671691 C-0.0244289982,10.5752508 -1.11123655,5.1136309 0.940040404,2.27703128 L2.05951387,0.87885402 L2.44873988,0.42613514 C3.00847083,-0.1367098 3.90987115,-0.14537295 4.46804733,0.41710791 L9.24025765,5.1435072 C9.80109234,5.68990234 9.8240355,6.59516558 9.21451467,7.21163319 L8.72372695,7.60312908 L7.50199009,8.65422447 C7.14476758,9.07985865 7.43247982,9.77307824 8.42259417,10.9904614 L12.4574989,14.9803121 C14.3341204,16.4929921 15.0134407,16.8435971 15.4196678,16.5764063 L16.7830454,14.6992962 Z"/></g></g></g></svg>
                                    <a href="tel:{{ phone }}">{{ phone }}</a>
                        </div>
                </div>
        </div>
    </div>
</template>