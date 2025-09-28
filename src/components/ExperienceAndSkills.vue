<template>
    <section class="text-white mt-18" id="skills">
        <div class="md:grid md:grid-cols-2 gap-8 items-start py-8 px-4 xl:gap-16 xl:px-16">
            <div class="mt-4 text-left flex flex-col gap-6 w-full">
                <h2 class="text-4xl font-bold text-white text-left mb-4">
                   <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">Skills</span>
                </h2>
                <div class="mt-8" v-for="skill in skills" :key="skill.id">
                    <div class="flex items-end justify-between" data-aos="fade-right">
                        <h4 class="font-semibold uppercase text-white">{{ skill.name }}</h4>
                        <h3 class="text-2xl font-bold text-white">{{ skill.current }}%</h3>
                    </div>
                    <div class="mt-2 h-1 w-full bg-[#131d30] rounded-full">
                        <div class="h-1 rounded-full bg-primary transition-all duration-[1200ms] ease-out" :style="{ width: skill.current + '%' }"></div>
                    </div>
                </div>
            </div>
            <div data-aos="flip-left">
                <h2 class="text-4xl font-bold text-white text-left mb-8 md:text-center md:mt-0">Mes Compétences</h2>
                <div class="space-y-8 py-8" data-aos="fade-left">
                    <div v-for="element in experiences" :key="element.id" class="flex items-center rounded-xl p-4 bg-[#111a3e] shadow-lg border border-[#1f1641]">
                        <div class="w-1/4">
                            <img src="https://img.icons8.com/ios-filled/100/ffffff/lawyer.png" alt="lawyer">
                        </div>
                        <div class="w-3/4 pl-4">
                            <h3 class="text-2xl font-semibold uppercase text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">{{ element.role }}</h3>
                            <p class="text-white">{{ element.company }}</p>
                            <p class="text-white">{{ element.date }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const skills = ref([
   { id: 1, name: 'HTML & CSS', value: 85, current: 0 },
   { id: 2, name: 'Python', value: 70, current: 0 },
   { id: 3, name: 'JavaScript', value: 98, current: 0 },
   { id: 4, name: 'Vue.js', value: 90, current: 0 },
   { id: 5, name: 'Tailwind CSS', value: 88, current: 0 },
   { id: 6, name: 'Node.js', value: 80, current: 0 },
   { id: 7, name: 'MongoDB', value: 75, current: 0 },
   { id: 8, name: 'Marketing Digital & SEO', value: 85, current: 0 },
   { id: 9, name: 'Monétisation TikTok & YouTube', value: 95, current: 0 },
])

let observer 
const startAnimation = () => {
  skills.value.forEach((s) => { s.current = s.value })
}

onMounted(() => {
  const section = document.getElementById('skills')
  if (!section) {
    startAnimation()
    return
  }
  observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        startAnimation()
        if (observer) observer.disconnect()
      }
    })
  }, { threshold: 0.3 })
  observer.observe(section)
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})

const experiences = ref([
    { id: 1, role: 'Software Engineer', company: 'Microsoft', date: 'Mar 2023 - Sept 2024' },
    { id: 2, role: 'Frontend Developer', company: 'Spotify', date: 'Mar 2023 - Sept 2024' },
])
</script>