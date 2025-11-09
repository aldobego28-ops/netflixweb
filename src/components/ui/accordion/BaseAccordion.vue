<template>
  <div class="faq-section">
    <h2>Frequently Asked Questions</h2>

    <div v-for="(item, index) in faqItems" :key="index" class="faq-item">
      <button class="faq-question" @click="toggleAnswer(index)">
        <span>{{ item.question }}</span>
        <span class="icon" :class="{ 'is-open': openIndex === index }">
          <svg viewBox="0 0 26 26" fill="currentColor">
            <path d="M14 12v-6h-2v6h-6v2h6v6h2v-6h6v-2z"></path>
          </svg>
        </span>
      </button>

      <div
        class="faq-answer-wrapper"
        :class="{ 'is-open': openIndex === index }"
        ref="answerWrapper"
        :style="getAnswerStyle(index)"
      >
        <div class="faq-answer-content">
          <p>{{ item.answer }}</p>
          <p v-if="item.answerDetail">{{ item.answerDetail }}</p>
        </div>
      </div>
    </div>

    <div class="faq-cta">
      <h3>Ready to watch? Enter your email to create or restart your membership.</h3>
      <div class="input-group">
        <input type="email" placeholder="Email address" class="email-input" />
        <button class="get-started-button">Get Started ></button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "FAQSection",
  data() {
    return {
      openIndex: null,

      faqItems: [
        {
          question: "What is Netflix?",
          answer:
            "Netflix is a streaming service that offers a wide variety of award-winning TV shows, movies, anime, documentaries, and more on thousands of internet-connected devices.",
          answerDetail:
            "You can watch as much as you want, whenever you want without a single commercial – all for one low monthly price. There's always something new to discover and new TV shows and movies are added every week!",
        },
        {
          question: "How much does Netflix cost?",
          answer:
            "Watch Netflix on your smartphone, tablet, Smart TV, laptop, or streaming device, all for one fixed monthly fee. Plans range from EUR 4.99 to EUR 11.99 a month. No extra costs, no contracts.",
        },
        {
          question: "Where can I watch?",
          answer:
            "Watch anywhere, anytime. Sign in with your Netflix account to watch instantly on the web at netflix.com from your personal computer or on any internet-connected device that offers the Netflix app, including smart TVs, smartphones, tablets, streaming media players and game consoles.",
        },
        {
          question: "How do I cancel?",
          answer:
            "Netflix is flexible. There are no pesky contracts and no commitments. You can easily cancel your account online in two clicks. There are no cancellation fees – start or stop your account anytime.",
        },
        {
          question: "What can I watch on Netflix?",
          answer:
            "Netflix has an extensive library of feature films, documentaries, TV shows, anime, award-winning Netflix originals, and more. Watch as much as you want, anytime you want.",
        },
      ],
    };
  },
  methods: {
    toggleAnswer(index) {
      this.openIndex = this.openIndex === index ? null : index;
    },

    getAnswerStyle(index) {
      if (this.openIndex !== index) {
        return { maxHeight: "0" };
      }

      return { maxHeight: "1200px" };
    },
  },
};
</script>

<style lang="scss" scoped>
$netflix-red: #e50914;
$bg-dark: #303030;
$text-light: #ffffff;
$text-faq-hover: #b3b3b3;

.faq-section {
  background-color: #000;
  padding: 70px 45px;
  color: $text-light;
  text-align: center;

  h2 {
    font-size: 3rem;
    margin-bottom: 30px;
    font-weight: 700;
  }
}

.faq-item {
  max-width: 1200px;
  margin: 0 auto;
  background: #000;
  border-bottom: 8px solid #000;
  transition: background 0.3s ease;
}
.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  background-color: $bg-dark;
  color: $text-light;
  border: none;
  padding: 20px 30px;
  font-size: 1.625rem;
  font-weight: 400;
  cursor: pointer;
  text-align: left;
  transition: background-color 0.1s ease;

  &:hover {
    background-color: #414141;
  }

  span:first-child {
    line-height: 1.3;
  }
}

.icon {
  width: 26px;
  height: 26px;
  transform: rotate(45deg);
  transition: transform 0.2s ease;

  svg {
    width: 100%;
    height: 100%;
    display: block;
  }

  &.is-open {
    transform: rotate(0deg);
  }
}

.faq-answer-wrapper {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease-out;

  &.is-open {
    max-height: 1200px;
  }
}

.faq-answer-content {
  background-color: $bg-dark;
  padding: 30px;
  border-top: 1px solid #000;
  text-align: left;

  p {
    margin: 0 0 1em 0;
    font-size: 1.625rem;
    line-height: 1.5;
  }

  p:last-child {
    margin-bottom: 0;
  }
}

.faq-cta {
  margin-top: 40px;
  padding: 0 5%;

  h3 {
    font-size: 1.2rem;
    font-weight: 400;
    margin-bottom: 20px;
  }
}

.input-group {
  display: flex;
  justify-content: center;
  max-width: 800px;
  margin: 0 auto;

  .email-input {
    flex-grow: 1;
    padding: 15px 10px;
    font-size: 1rem;
    border: 1px solid #8c8c8c;
    border-radius: 2px 0 0 2px;
    background-color: $text-light;
    color: #000;
    max-width: 450px;
  }

  .get-started-button {
    background-color: $netflix-red;
    color: $text-light;
    padding: 0 30px;
    font-size: 1.6rem;
    font-weight: 400;
    border: none;
    cursor: pointer;
    border-radius: 0 2px 2px 0;

    &:hover {
      background-color: darken($netflix-red, 5%);
    }
  }
}
</style>
