<template>
    <the-header></the-header>
    <the-resource></the-resource>
</template>
<script>
import TheHeader from './components/layouts/TheHeader.vue';
import TheResource from './components/resources/TheResource.vue';
export default{
    components:{
        TheHeader,
        TheResource
    }
}
</script>
<style>
*{
    box-sizing: border-box;
}
html{
    font-family:'Roboto',sans-serif;
}
body{
    margin:0;
}
</style>