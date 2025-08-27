<script setup>
import { ElContainer, ElAside, ElMain, ElHeader } from 'element-plus';
const sidebarLinks = [
  {
    title: 'Главная',
    image_link: '../public/main.png'
  },
  {
    title: 'Расписание',
    image_link: '../public/schedule.png'
  },
  {
    title: 'Ученики',
    image_link: '../public/students.png'
  },
  {
    title: 'Преподаватели',
    image_link: '../public/teachers.png'
  },
  {
    title: 'Занятия',
    image_link: '../public/lessons.png'
  },
  {
    title: 'Группы',
    image_link: '../public/groups.png'
  }
]
</script>

<template>
  <div class="common-layout">
    <el-container>
      <el-aside>
        <div><img src="../public/logo.png"></div>
        <div class="menu">
          <div class="menu__item" v-for="link in sidebarLinks" :key="link.title">
            <img :src="link.image_link">
            <div>{{ link.title }}</div>
          </div>
        </div>
      </el-aside>
      <el-container>
        <el-header>
          <div>
            <el-breadcrumb separator="/">
              <el-breadcrumb-item>
                <a href="/">Главная</a>
              </el-breadcrumb-item>
              <el-breadcrumb-item>
                <a href="/">Ученики</a>
              </el-breadcrumb-item>
              <el-breadcrumb-item>Документы</el-breadcrumb-item>
            </el-breadcrumb>
            </div>
          <div class="menu__actions">
            <div class="menu__avatar menu__item--clickable">
              <img id="avatar" src="../public/avatar.png">
              Name_user
            </div>
            <img class="menu__item--clickable" id="settings" src="../public/settings.png">
            <img class="menu__item--clickable" src="../public/logout.png">
          </div>
        </el-header>
        <el-main>
          <student-card />
          <student-documents />
        </el-main>
      </el-container>
    </el-container>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Alegreya Sans, sans-serif ;
}
aside {
  min-height: 956px;
  width: 138px !important;
  background: rgba(69, 138, 251, 1);
  padding-top: 15px;
  padding-bottom: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

header {
  padding-top: 16px !important;
  padding-bottom: 16px !important;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 72px !important;
}

header:not(.el-dialog__header),main {
  padding-left: 90px !important;
  padding-right: 90px !important;
}
header:is(.el-dialog__header) {
  padding-top: 0px !important;
}
main {
  background: rgba(242, 245, 248, 1);
  padding-top: 26px;
}

.info__title {
    font-family: Alegreya Sans;
    font-weight: 400;
    font-size: 14px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
    color: rgba(134, 147, 156, 1);
}
.info__text {
    font-family: Alegreya Sans;
    font-weight: 400;
    font-size: 18px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0%;
    color: rgba(13, 40, 57, 1);
}
.info__header {
  font-family: Alegreya Sans;
  font-weight: 700;
  font-size: 24px;
  leading-trim: NONE;
  line-height: 100%;
  letter-spacing: 0%;
  color: rgba(13, 40, 57, 1);
}
.info__large {
  color: rgba(69, 138, 251, 1);
  font-family: Alegreya Sans;
  font-weight: 700;
  font-size: 36px;
  leading-trim: NONE;
  line-height: 100%;
  letter-spacing: 0%;
}
</style>

<style scoped>
::v-deep(.el-breadcrumb__inner) {
  font-weight: 300 !important;
}
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
.main {
  display: flex;
}
.container {
  display: flex;
}
.menu {
  display: flex;
  flex-direction: column;
  margin-top: 26px;
  width: 100%;
}
.menu__item {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: white;
  padding-top: 20px;
  padding-bottom: 20px;
}
.menu__item:hover {
  cursor: pointer;
  background: rgba(86, 150, 255, 1);
}
.menu__avatar {
  display: flex;
  align-items: center;
}
.menu__actions {
  display: flex;
  align-items: center;
}
#avatar {
  padding-right: 10px;
}
#settings {
  padding-left: 53px;
  padding-right: 33px;
}
.menu__item--clickable:hover {
  cursor: pointer;
}
</style>
