<template>
  <section class="reasons-section">
    <h2 class="reasons-title">More Reasons to Join</h2>
    <div class="reasons-grid">
      <ReasonCard v-for="(reason, index) in reasons" :key="index" :item="reason" />
    </div>
  </section>
</template>

<script>
import ReasonCard from "./ReasonCard.vue";
import { reasons } from "./reasons.js";

export default {
  name: "ReasonsToJoin",
  components: { ReasonCard },
  data() {
    return {
      reasons,
    };
  },
};
</script>

<style lang="scss" scoped>
.reasons-section {
  background: #000;
  padding: 3rem 1.5rem;
  text-align: center;
}

.reasons-title {
  font-size: 1.8rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 2rem;
}

.reasons-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  max-width: 1200px;
  margin: 0 auto;
}
</style>
