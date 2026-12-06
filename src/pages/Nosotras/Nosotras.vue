<script setup lang="ts">

import Navigation from '@/components/ui/Navegador/Navigation/Navigation.vue';
import { Home, } from '@lucide/vue';
import Footer from '@/components/ui/footer/footer.vue';

 const menuItems = [
  { label: 'Proyecto', href: '/Proyecto'},
  { label: 'Nosotras', href: '/Nosotras'},
  { label: 'Contacto', href: '/Contacto'}
]

</script>

<template>
    <div class="min-h-screen flex flex-col fondo">
    <nav class="flex items-center gap-6 p-6 bg-blue-950 justify-between">
        <router-link class="flex items-center justify-between text-2xl"
        to="/"
        >       
            <Home class="h-8 w-8 text-white hover:text-gray-500" /> 
        </router-link> 

        <Navigation :items="menuItems"/> 

    </nav>   

    <div class="mt-20 mx-auto flex aspect-square w-11/12 max-w-lg items-center justify-center bg-blue-950/40 p-8 shadow-md">

            <p class="times-new-roman text-justify mt-5 text-indigo-100">
                "Somos un grupo de estudiantes apasionadas por el cine y la animacion que nos hemos unido para crear un cortometraje que refleje nuestras experiencias y perpectivas como jovenes. a traves de la técnica de stop-motion, pretendemos dar vida a "Noname", una adolescente ambiciosa que quiere tener un futuro como diseñadora. todas estamos muy involucradas en este proyecto y estamos emocionadas de compartirlo con el mundo. esperamos que disfruten de nuestra historia y se sientan inspirados por ella."
            </p>
           
           
        </div>
    </div>
  
  <Footer class="mt-auto"/>

</template>

<style scoped>

.fondo {
  background-image: url('/imagenes/fondoproyecto.jpg');
  background-size: cover;
  background-position: center;
  background-position: bottom;
  background-repeat: no-repeat;

}

</style>