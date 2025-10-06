<script lang="ts" setup>
import { usePortfolioStore } from '@/Stores/index';
import BaseBookmark from '@/Components/Base/BaseBookmark.vue';

const portfolioStore = usePortfolioStore();
</script>

<template>
    <section>
        <BaseBookmark
            id="about"
            class="jd-bookmark"
        />
        <h2
            class="varela mb-16 text-center text-4xl text-gray-400"
            :class="`text-${portfolioStore.primaryThemeTextColour}`"
        >
            About Me
        </h2>
       <p
    class="mb-8 text-center text-xl"
    :class="`text-${portfolioStore.primaryThemeTextColour}`"
>
    Hi, I'm Avinash Kumar, a dedicated Web Developer based in Bokaro Steel City. With over 3 years of professional experience and a 6-month internship, I specialize in Laravel, JavaScript, jQuery, MySQL, and front-end technologies like HTML, CSS, and Bootstrap. I’m passionate about building scalable and maintainable web applications, and I have strong skills in OOP, problem-solving, and using Git for version control. I'm always eager to learn and stay current with industry trends, and I thrive in both individual and team environments.
</p>

        <br />
       <p
    class="mb-8 text-center text-xl"
    :class="`text-${portfolioStore.primaryThemeTextColour}`"
>
    Over the past 3+ years, I have been working primarily with Laravel for back-end development, along with strong experience in JavaScript, jQuery, MySQL, HTML, CSS, and Bootstrap for the front end. I have a solid understanding of object-oriented programming and data structures, and I’m comfortable writing clean, maintainable, and scalable code. I'm also experienced in using Git for version control and enjoy exploring new technologies and best practices to continuously improve my skill set. Recently, I’ve been focused on building efficient web applications, managing API integrations, and mentoring junior developers.
</p>

       <div class="mb-8 flex items-center justify-center">
  
</div>
<p
    class="text-center text-xl"
    :class="`text-${portfolioStore.primaryThemeTextColour}`"
>
    Outside of web development, I enjoy exploring new technologies, watching tech tutorials, and staying updated with the latest trends in software and innovation. I'm also passionate about problem-solving, learning new programming concepts, and continuously improving my skills. In my free time, I like to read about productivity, tech gadgets, and occasionally play strategy or puzzle-based games to sharpen my thinking.
</p>

    </section>
</template>
