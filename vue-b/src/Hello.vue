<script setup>
import HelloWorld from './components/HelloWorld.vue';
</script>

<template>
    <h1>Hello Word!</h1>
    <h4>ini proyek vue pertama</h4>
    <h4>nama saya {{nama}}</h4>
    <h4>umur saya {{umur}} tahun</h4>
<HelloWorld />
</template>

<script>
export default {
    data() {
        return {
            nama: "bikis",
            umur: 16
        }
    },
    mounted() {
        this.umur = this.umur +1
    },
}
</script>

<style scoped>
</style>