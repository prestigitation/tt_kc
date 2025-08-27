<script setup>
import { onMounted, ref, reactive, computed } from 'vue';

const filters = ref([])
const documents = ref([])
const originalDocuments = ref([])

const dialogVisible = ref(false)
const newDocumentType = ref(null)
const newDocumentName = ref("")
const newDocumentNumber = ref("")
const newDocumentStartDate = ref(null)
const newDocumentEndDate = ref(null)
const newDocumentNotify = ref(false)
const newDocumentCreateTask = ref(false)
const newDocumentFile = ref(null)

const filtersData = reactive({
  document_type: '',
  document_status: '',
  sort_by: ''
})

function addDocument() {}

function parseDate(str) { // преобразовать дату из той что на карточке в дату понятную js
  if (!str) return null; // если дата null
  const [day, month, year] = str.split(".");
  return new Date(year, month - 1, day);
}

const filteredDocuments = computed(() => {
    console.log(filtersData)
  let result = [...documents.value]

  // фильтр по типу документа
  if (filtersData.document_type) {
    result = result.filter(doc => doc.document_type === filtersData.document_type)
  }

  // фильтр по статусу
  if (filtersData.document_status) {
    result = result.filter(doc => doc.document_status === filtersData.document_status)
  }

  // сортировка
  if (filtersData.sort_by === 'Дате') {
    result.sort((a, b) => parseDate(a.document_start_date) - parseDate(b.document_start_date))
  }
  return result
})

onMounted(async () => {
    await fetch("https://my-json-server.typicode.com/prestigitation/typicode_test_api/filters")
        .then(res => res.json())
        .then(data => filters.value = data)
    await fetch("https://my-json-server.typicode.com/prestigitation/typicode_test_api/documents")
        .then(res => res.json())
        .then(data => {originalDocuments.value = data; documents.value = data})
})
</script>

<template>
    <div class="documents__container">
        <div class="documents__header">
            <div class="documents__filters">
                <template v-if="filters.length">
                    <div v-for="filter in filters" :key="filter.id">
                        <div class="info__title">{{ filter.title }}</div>
                        <el-select v-model="filtersData[filter.key]" class="documents__select" placeholder="Не выбрано">
                            <el-option v-for="item in filter.variants" :key="item" :value="item" />
                        </el-select>
                    </div>
                </template>
            </div>
            <div>
                <ui-button @click="dialogVisible = true" id="add_document">Добавить документ</ui-button>
            </div>
        </div>
        
        <div class="documents__cards">
            <template v-if="documents.length">
                <document-card v-for="document in filteredDocuments" :key="document.id" :document="document" />
            </template>
        </div>
    </div>
    <el-dialog
        id="modal"
        v-model="dialogVisible"
        :show-close="false"
        title="Tips"
        width="650"
        height="907"
    >
        <template #header>
            <span class="info__large">Добавить документ</span>
            <div><img @click="dialogVisible = false" id="close__modal" src="../../public/modal_delete.png"></div>
        </template>
        <div class="document__type--container">
            <div>
                <div>Тип документа: <span class="required">*</span></div>
            </div>
            <div class="document__type--checkboxes">
                <el-radio-group class="document__type--radio" v-model="newDocumentType">
                    <el-radio value="Договор">Договор</el-radio>
                    <el-radio label="Справка">Справка</el-radio>
                    <el-radio label="Другое">Другое</el-radio>
                </el-radio-group>
            </div>
        </div>
        <div class="document__inputs">
            <ui-input v-model="newDocumentName" placeholder="Название документа" />
            <ui-input v-model="newDocumentNumber" placeholder="Номер" />
        </div>
        <div class="document__dates">
            Действует с:
            <el-date-picker v-model="newDocumentStartDate" placeholder="Не выбрано"></el-date-picker>
            по:
            <el-date-picker v-model="newDocumentEndDate" placeholder="Не выбрано"></el-date-picker>
        </div>
        <div class="document__agreements">
            <el-checkbox v-model="newDocumentNotify">Оповещать об окончании</el-checkbox>
            <el-checkbox v-model="newDocumentCreateTask">Создавать задачу при окончании</el-checkbox>
        </div>
        <label class="document__file">
            <input hidden type="file" id="file__input" @change="newDocumentFile = $event.target.files[0]">
            <div><img src="../../public/plus.png"></div>
            <div id="file__input--label" class="info__text">Загрузить файл</div>
            <div id="file__input--text"><u>Выберите файл</u> или перетащите его сюда</div>
        </label>
        <template #footer>
        <div class="document__footer">
            <ui-button id="document__add" @click="addDocument">Добавить документ</ui-button>
            <ui-button id="document__cancel" @click="dialogVisible = false">Отмена</ui-button>
        </div>
        </template>
    </el-dialog>
</template>

<style scoped>
::v-deep(.el-checkbox__label), ::v-deep(.el-radio__label) {
    font-size: 18px;
    font-family: Alegreya Sans;
    font-weight: 400;
    font-size: 18px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
    color: rgba(13, 40, 57, 1);
}
#modal div {
    font-size: 18px;
    border-radius: 10px;
    color: rgba(13, 40, 57, 1);
}
.documents__container {
    margin-top: 91px;
}
.documents__filters {
    display: flex;
    gap: 90px;
}
.documents__select {
    width: 240px;
    margin-top:5px;
}
.documents__cards {
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 28px;
}
.documents__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.document__type--checkboxes {
    display: flex;
    align-items: center;
    margin-left: 17px;
}
.document__type--radio {
    flex-direction: column;
    align-items: flex-start;
}
.document__type--container {
    display: flex;
}
.document__footer {
    margin-top: 50px;
    display: flex;
    justify-content: space-evenly;
}
.required {
    color: rgba(254, 104, 69, 1);
}
.el-radio {
    margin-right: 0px !important;
}
::v-deep(.el-dialog) {
    font-size: 18px !important;
}
.document__agreements {
    margin-top: 50px;
    display: flex;
    flex-direction: column;
}
.document__file {
    border: 1px solid rgba(185, 194, 201, 1);
    box-shadow: 0px 4px 4px 0px rgba(0, 0, 0, 0.25);
    background: rgba(242, 245, 248, 1);
    height: 157px;
    display:flex;
    justify-content: center;
    flex-direction: column;
    align-items: center;
    margin-top: 50px;
    border-radius: 10px;
}
.document__file:hover {
    cursor: pointer;
}
#document__add,
#document__cancel {
    width: 220px;
}
#document__cancel {
    background: rgba(213, 218, 223, 1) !important;
}
#add_document {
    width: 242px;
}
#file__input--text {
    color: rgba(134, 147, 156, 1) !important;
}
#file__input--label {
    margin-top: 20px;
    margin-bottom: 10px;
}
#close__modal:hover {
    cursor: pointer;
}
</style>