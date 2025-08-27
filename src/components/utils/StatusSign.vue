<script setup>
    defineProps({
        active: {
            type: Boolean,
            default: true
        },
        text: {
            type: String,
            required: true
        }
    })
</script>

<template>
    <div class="info__text">
        <span class="info__status" :class="active === true ? 'info__status--active' : 'info__status--inactive'" />
        {{ text }}
        </div>
</template>

<style scoped>
.info__status {
    width: 9px;
    height: 9px;
    border-radius: 2px;
    
    display: inline-block;
}
.info__status--active {
    background: rgba(158, 203, 69, 1);
}
.info__status--inactive {
    background: rgba(254, 104, 69, 1);
}
</style>