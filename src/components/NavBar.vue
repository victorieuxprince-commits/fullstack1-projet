<template>
    <header class="flex justify-between items-center p-7  bg opacity-200 relative -20">
        <div class=" text-white font-bold pt-3.5">LOGO</div>
        <!-- Mobile Toggle  button-->
        <div class="md:hidden z-3">
            <button type="button" class="block focus:outline-" @click="isMenuOpen = !isMenuOpen">
                <span v-if="isMenuOpen" class="text -5xl">
                    <img src="https://img.icons8.com/ios-filled/100/ffffff/delete-sign.png" alt="close" width="50"
                        height="50">
                </span>
                <span v-else class="text -5xl m">
                    <img src="https://img.icons8.com/ios-filled/100/ffffff/menu--v6.png" alt="menu" width="50"
                        height="50">
                </span>
            </button>
        </div>
        <!-- NavBar Link -->
        <nav
            :class="['fixed inset-0 z-20 flex flex-col items-center justify-center bg-[#e6a119] md:relative md:bg-transparent md:flex md:justify-between md:flex-row', isMenuOpen ? 'block' : 'hidden']">
            <ul class="flex flex-col items-center space-y-5 md:flex-row md:space-x-5 md:space-y-0 ">
                <li v-for="item in Menu" :key="item.name">
                    <a :href="item.href"
                        class="block text-white transition hover: text-primary ease-linear text-2xl md:text-lg"
                        @click.prevent="scrollToSection(item.href)">{{ item.name }}</a>

                </li>
            </ul>
        </nav>
    </header>

</template>

<script setup>
import { ref } from 'vue';
const Menu = ([
    { name: 'Services', href: '#services' },
    { name: 'A propos', href: '#about' },
    { name: 'Compétences', href: '#skills' },
    { name: 'Témoignages', href: '#testimonials' },
    { name: 'Contact', href: '#contact' },
])
const isMenuOpen = ref(false)
const scrollToSection = (href) => {
    isMenuOpen.value = false;
    const target = href && href.startsWith('#') ? href : `#${href}`;
    const section = document.querySelector(target);
    if (section) {
        section.scrollIntoView({ behavior: 'smooth' });

    }

}
</script>