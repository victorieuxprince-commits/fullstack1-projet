<template>
    <div class="bg-[#10151f] min-h-screen flex justify-center items-center p-15">
    <suspense>
       <template #default>
          <div>
    <NavBar/>
    <HeroSection/>
    <AboutSection/>
    <ServicesSection/>
    <ExperienceAndSkills/>
    <ContactSection/>
    <TestimonialsSection/>
    <Footer/>
    <BackToTop/>
 </div>
 </template >
 <template #fallback>
 <div class="flex justify-center items-center min-h-screen">
 <!-- <Loadingspinner/> -->
 </div>
 </template>
 </suspense>
 </div>
 </template>
 
 <script setup>
 import { defineAsyncComponent } from 'vue';
 const NavBar = defineAsyncComponent(() => import('@/components/NavBar.vue'));
 const ExperienceAndSkills =defineAsyncComponent(()=>import('@/components/ExperienceAndSkills.vue'));
 const HeroSection = defineAsyncComponent(() => import('@/components/HeroSection.vue'));
 const AboutSection = defineAsyncComponent(() => import('@/components/AboutSection.vue'));
 const ServicesSection = defineAsyncComponent(() => import('@/components/ServicesSection.vue'));
 const ContactSection = defineAsyncComponent(() => import('@/components/ContactSection.vue'));
 const TestimonialsSection = defineAsyncComponent(() => import('@/components/TestimonialsSection.vue'));
 const Footer = defineAsyncComponent(() => import('@/components/Footer.vue'));
 const BackToTop = defineAsyncComponent(() => import('@/components/BackToTop.vue'));
// const Loadingspinner = defineAsyncComponent(() => import('@/components/LoadingSpinner.vue'));
</script>
 <style scoped>
 *{
    scrollbar-width: thin;
    scrollbar-color:#111827 #f1f1f1 ;
 }
 </style>