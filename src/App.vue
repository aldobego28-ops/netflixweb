<template>
  <div>
    <HeroSection />
    <ReasonsToJoin />
    <FAccordion />
    <FooterNetflix />
  </div>
</template>

<script>
import HeroSection from "./components/hero/HeroContent.vue";
import ReasonsToJoin from "./components/reaction/ReasonsToJoin.vue";
import FAccordion from "./components/ui/accordion/BaseAccordion.vue";
import FooterNetflix from "./components/Footer/Footer.vue";

export default {
  components: {
    HeroSection,
    ReasonsToJoin,
    FAccordion,
    FooterNetflix,
  },
};
</script>

<style>
*,
body,
html {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>
