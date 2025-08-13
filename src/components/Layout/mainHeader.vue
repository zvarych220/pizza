<template>
    <div class="header">
        <div class="header-components mr-32 ml-32">
            <div class="header-logo">
                <h1 class="header-title">pizzashop</h1>
            </div>
            <div class="header-menu">
                <p v-for="(item, index) in menuItems" :key="index" class="header-menu-item"
                    :class="{ active: activeIndex === index }" @click="activeIndex = index">
                    {{ item }}
                </p>
            </div>
            <div class="header-button">
                <v-btn class="btn-login">Log in</v-btn>
                <v-btn icon class="btn-busket">
                    <img :src="basketIcon" alt="basket" class="header-busket" />
                </v-btn>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue";
import basketIcon from "@/assets/basket.svg";


const menuItems = ["Home", "Menu", "Events", "About us"];
const activeIndex = ref(0); // за замовчуванням активний перший елемент
</script>

<style scoped>
.header{
    background: linear-gradient(223deg, #1e0c00 0%, #1f0700 31.43%, #170a00 69.37%, #1e0d00 100%);
    height: 90px;
}
.header-logo {
    max-width: 165px;
}

.header-title {
    font-family: var(--font-family) !important;
    font-weight: 800;
    font-size: 34px;
    line-height: 110%;
    background: linear-gradient(215deg, #ff6432 0%, #ffa228 100%);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.header-components {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.header-menu {
    display: flex;
    gap: 80px;
}

.header-menu-item {
    position: relative;
    font-family: var(--font-family);
    font-weight: 400;
    font-size: 17px;
    line-height: 110%;
    color: #a3a3a3;
    cursor: pointer;
}

.header-menu-item:hover {
    background: linear-gradient(215deg, #ff6432 0%, #ffa228 100%);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.header-menu-item.active {
    background: linear-gradient(215deg, #ff6432 0%, #ffa228 100%);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.header-menu-item.active::after {
    content: "";
    position: absolute;
    bottom: -10px;
    left: 50%;
    transform: translateX(-50%);
    width: 6px;
    height: 6px;
    background: linear-gradient(215deg, #ff6432 0%, #ffa228 100%);
    border-radius: 50%;
}

.btn-login {
    all: unset;
    background: linear-gradient(215deg, #ff5d29 0%, #fe9c1c 100%);
    color: white;
    font-family: var(--font-family);
    padding: 10px 20px;
    border-radius: 700px 675px 700px 700px;
    cursor: pointer;
    width: 120px !important;
    display: inline-block;
    text-align: center;
font-weight: 500;
font-size: 17px;
line-height: 110%;
color: #fff;
}

.btn-busket{
    all: unset;
    background: linear-gradient(215deg, #ff5d29 0%, #fe9c1c 100%);
    border-radius: 50%;
    width: 40px;
    height: 40px;
    display: flex;
    justify-content: center;
    align-items: center;
    cursor: pointer;
}
.header-button{
    display: flex;
    align-items: center;
    gap: 20px;
}
</style>
