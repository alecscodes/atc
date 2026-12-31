<script lang="ts" setup>
import { ref } from "vue";
import TermsComponent from "./components/common/TermsComponent.vue";

const accepted = ref(localStorage.getItem("terms-accepted") === "yes");

const accept = () => {
  localStorage.setItem("terms-accepted", "yes");
  accepted.value = true;
};
</script>

<template>
  <NuxtPage v-if="accepted" />
  <TermsComponent v-else @accept="accept" />
</template>

<style lang="scss" scoped></style>
