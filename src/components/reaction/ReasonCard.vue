<template>
  <div class="reason-card">
    <div class="reason-content">
      <h3 class="reason-title">{{ item.title }}</h3>
      <p class="reason-text">{{ item.text }}</p>
    </div>
    <img v-if="item.icon" :src="item.icon" :alt="item.title" class="reason-icon" />
  </div>
</template>

<script>
export default {
  name: "ReasonCard",
  props: {
    item: {
      type: Object,
      required: true,
      validator(value) {
        return (
          typeof value.title === "string" &&
          typeof value.text === "string" &&
          typeof value.icon === "string"
        );
      },
    },
  },
};
</script>

<style lang="scss" scoped>
.reason-card {
  background: linear-gradient(135deg, #1a1a2e, #18122b);
  border-radius: 1rem;
  padding: 2rem;
  min-height: 200px;
  position: relative;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  color: #fff;
  display: flex;
  flex-direction: column;
  justify-content: space-between;

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.6);
  }

  .reason-content {
    // nuk vendos ikonën këtu — ikonën e kemi në fund djathtas
  }

  .reason-title {
    font-size: 1.3rem;
    font-weight: 600;
    margin-bottom: 1rem;
  }

  .reason-text {
    color: #d1d1d1;
    font-size: 0.95rem;
    line-height: 1.4;
  }

  .reason-icon {
    width: 50px;
    height: auto;
    position: absolute;
    right: 1rem;
    bottom: 1rem;
    pointer-events: none;
  }
}
</style>
