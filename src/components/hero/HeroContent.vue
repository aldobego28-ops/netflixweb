<template>
  <div class="netflix-hero-section">
    <header class="header">
      <img src="@/assets/images/logo.png" alt="Netflix Logo" class="netflix-logo" />
      <button class="sign-in-button">Sign In</button>
    </header>

    <div class="content-wrapper">
      <h1>Unlimited movies, TV shows, and more</h1>
      <h3>Starts at EUR 4.99. Cancel anytime.</h3>
      <p>Ready to watch? Enter your email to create or restart your membership.</p>

      <div class="input-group">
        <input type="email" placeholder="Email address" class="email-input" />
        <button class="get-started-button">Get Started ></button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "HeroSection",
};
</script>

<style lang="scss" scoped>
@import "./hero.scss";
</style>
