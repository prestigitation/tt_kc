<script setup>
defineProps({
    background: {
        type: String,
        default: 'rgba(255, 189, 39, 1)'
    }
})
</script>

<template>
    <button class="button" :style="`background:${background}`"><slot name="default"></slot></button>
</template>

<style scoped>
.button {
    text-transform: uppercase;
    border: none;
    height: 50px;
    border-radius: 10px;
    font-family: Alegreya Sans;
    font-weight: 800;
    font-size: 16px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
    text-align: center;
    text-transform: uppercase;
    color: white;
    padding-top: 17px;
    padding-bottom: 17px;
    padding-left: 9px;
    padding-right: 9px;
}
.button:hover {
    cursor: pointer;
}
</style>