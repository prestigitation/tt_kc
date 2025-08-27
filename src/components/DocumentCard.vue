<script setup>
defineProps({
    document: {
        type: Object,
        required: true
    }
})
</script>

<template>
    <div class="document__card">
        <div class="document__card--info">
            <div>
                <div class="info__header document__card--textgap">{{ document.name }}</div>
                <status-sign :style="`margin-top:3px; margin-bottom:3px;${!document.document_status ? 'visibility:hidden' : ''}`" :text="document.document_status" :active="document.document_status == 'Заключен'"/>
                <div class="document__card--dates">
                    {{ document.document_start_date }} <template v-if="document.document_end_date"> - {{ document.document_end_date }}</template>
                </div>
            </div>
            <div class="document__card--actions">
                <img src="../../public/print.png">
                <img src="../../public/edit.png">
                <img src="../../public/delete.png">
            </div>
        </div>
        <div class="document__card--image">
            <img :src="document.image_link">
        </div>
    </div>
</template>

<style scoped>
.document__card {
    width: 338px;
    height: 117px;
    border-radius: 10px;
    background: white;
    padding: 20px;
    display: flex;
    justify-content: space-between;
}
.document__card--info {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}
.document__card--actions {
    gap: 30px;
    display: flex;
}
.document__card--dates {
    font-family: Alegreya Sans;
    font-weight: 400;
    font-size: 18px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
}
.document__card--textgap {
    margin-top: 2px;
    margin-bottom: 2px;
}
.document__card--image {
    align-self: center;
}
.document__card--actions:hover {
    cursor: pointer;
}
</style>