<script setup>
</script>

<template>
    <div class="student__card">
        <div>
            <img src="../../public/user_avatar_card.png">
        </div>
        <div class="card__info">
            <div>
                <div class="info__socials">
                    <span class="info__large">Абрамова Екатерина</span>
                    <img id="info__socials--gender" src="../../public/female.png">
                </div>
                <div class="info__socials--apps">
                    <img class="info__socials--app" src="../../public/whatsapp.png" alt="WhatsApp">
                    <img class="info__socials--app" src="../../public/viber.png" alt="Viber">
                    <img class="info__socials--app" src="../../public/telegram.png" alt="Telegram">
                    <a id="info__socials--comments" href="#">Комментарии</a>
                </div>
            </div>
            <div class="info__status">
                <div class="info__title">Статус</div>
                <status-sign text="Активен"/>
            </div>
            <div class="info__numbers">
                <div>
                    <div class="info__title">Телефон</div>
                    <span class="info__text">+7 (999) 999-99-99</span>
                </div>
                <div>
                    <div class="info__title">Телефон родителей</div>
                    <span class="info__text">+7 (999) 999-99-99</span>
                </div>
            </div>
            <div class="info__data">
                <div>
                    <div class="info__title">Дата рождения</div>
                    <span class="info__text">25.04.2004 (17 лет)</span>
                </div>
                <div>
                    <div class="info__title">Адрес</div>
                    <span class="info__text">г. Краснодар, ул. Советская 24, кв. 208 </span>
                </div>
            </div>
            <div class="info__actions">
                <div><img class="info__action--image" src="../../public/edit.png"></div>
                <div><img class="info__action--image" src="../../public/delete.png"></div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.student__card {
    height: 152px;
    padding: 20px;
    background: white;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0px 4px 5px 0px rgba(0, 0, 0, 0.1);
    border-radius: 10px;
}
.card__info {
    padding-left: 38px;
    display: flex;
}
.info__socials {
    display: flex;
    align-items: center;
}
.info__socials--apps {
    display: flex;
    align-items: center;
    padding-top: 38px;
}
.info__socials--app {
    padding-right: 10px;
}
.info__status {
    padding-left: 152px;
    align-self: flex-end;
}
.info__numbers {
    padding-left: 52px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}
.info__data {
    padding-left: 147px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}
.info__actions {
    padding-left: 189px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}
.info__action--image:hover {
    cursor: pointer;
}
#info__status {
    margin-right: 9px;
}
#info__socials--gender {
    padding-left: 30px;
}
#info__socials--comments {
    color: rgba(69, 138, 251, 1);
    font-family: Alegreya Sans;
    font-weight: 400;
    font-size: 18px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
    text-decoration: underline;
    text-decoration-style: solid;
    text-decoration-offset: 0%;
    text-decoration-thickness: 0%;
}
</style>