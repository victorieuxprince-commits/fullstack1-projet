<template>
    <section class="text-white mt-20" id="services">
        <div class="px-4 xl:pl-16">
            <h2 class="text-4xl font-bold text-white mb-4">Mes Services</h2>
        </div>
        <div class="py-8 px-4 sm:py-16 grid grid-cols-1 gap-6 pt-10 sm:grid-cols-2 md:gap-10 md:pt-12 lg:grid-cols-3">
            <div v-for="service in services" :key="service.id" data-aos="fade-up" class="px-8 py-12 rounded-xl bg-[#111a3e] shadow-lg border border-[#1f1461]">
                <div class="mx-auto h-24 w-24 text-center xl:w-28">
                    <img :src="service.icon" alt="service icon">
                </div>
                <div class="text-center">
                    <h3 class="pt-8 lg:font-semibold uppercase text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary lg:text-xl">
                        {{ service.name }}
                    </h3>
                    <p class="text-grey pt-4 text-sm group-hover:text-white md:text-base">
                        <img :src="service.inlineIcon" alt="icon" class="inline-block w-5 h-5 mr-2 align-text-top">{{ service.description }}
                    </p>
                </div>
            </div>
        </div>                              
    </section>
</template>

<script setup>
import { ref } from 'vue';

const services = ref([
    {
        id: 1,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/source-code.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/source-code.png',
        name: ' Création de sites web professionnels & boutiques en ligne',
        description: 'Développement de sites vitrines, blogs et plateformes e-commerce avec design moderne, responsive et optimisé pour le SEO.'

    },
    {
        id: 2,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/developer.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/developer.png',
        name: 'Applications web interactives & outils personnalisés',
        description: 'Conception d’applications web sur mesure pour automatiser des processus ou créer des plateformes dynamiques (ex. : espace membre, gestion de contenu, dashboards). Compétences utilisées : Vue.js, APIs, développement fullstack.',
    },
    {
        id: 3,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/youtube-play.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/youtube-play.png',
        name: 'Monétisation et croissance sur TikTok & YouTube',
        description: 'Mise en place de stratégies pour monétiser des comptes TikTok/YouTube, augmenter les vues et les abonnés grâce à des techniques de contenu viral et à l’IA. Compétences utilisées : marketing digital.',
    },
    {
        id: 4,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/megaphone.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/megaphone.png',
        name: 'Marketing digital & stratégies de visibilité en ligne',
        description: 'Création de campagnes marketing efficaces sur les réseaux sociaux et Google, optimisation de la visibilité d’entreprises ou de marques personnelles. Compétences utilisées : publicité en ligne, SEO, copywriting, social media marketing.',
    },
    {
        id: 5,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/windows10-personalization.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/windows10-personalization.png',
        name: 'Refonte et optimisation de sites web existants',
        description: 'Amélioration du design, de la performance et de la conversion des sites déjà en ligne pour les rendre plus rapides, modernes et rentables. Compétences utilisées : analyse UX/UI, optimisation SEO, intégration de nouvelles fonctionnalités.',
    },
    {
        id: 6,
        icon: 'https://img.icons8.com/ios-filled/100/ffffff/classroom.png',
        inlineIcon: 'https://img.icons8.com/ios-filled/50/ffffff/classroom.png',
        name: 'Formations & accompagnement digital',
        description: 'Organisation de mini-formations sur la création de sites web, le marketing digital, la monétisation TikTok/YouTube et la gestion de business en ligne pour étudiants et entrepreneurs. Compétences utilisées : pédagogie, expérience pratique en entrepreneuriat digital.',
    },
]);
</script>