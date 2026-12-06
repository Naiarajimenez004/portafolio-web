<script setup lang="ts">
import Footer from '@/components/ui/footer/footer.vue';
import { Carousel, CarouselContent, CarouselItem, CarouselNext, CarouselPrevious } from '@/components/ui/carousel'

const fotos = [
  { src: '/imagenes/1.png', alt: 'Referente 1', artista: 'Gregory Crewdson' },
  { src: '/imagenes/2.png', alt: 'Referente 2', artista: 'Petra Collins' },
  { src: '/imagenes/3.png', alt: 'Referente 3', artista: 'Brooke Shaden' },
  { src: '/imagenes/4.png', alt: 'Referente 4', artista: 'Francesca Woodman' },
  { src: '/imagenes/5.png', alt: 'Referente 5', artista: 'Miles Aldridge' },
]

</script>

<template>

    <div class="min-h-screen bg-blue-900/70 flex flex-col">
    <nav class="flex w-full items-center justify-between bg-black/50 px-8 py-6">
      <RouterLink
        to="/Proyecto"
        class="rounded-md bg-blue-850 px-7 py-4 font-semibold text-white transition-colors hover:bg-blue-700/45"
      >
        Atrás
      </RouterLink>
      <RouterLink
        to="/Personajes"
        class="rounded-md bg-blue-850 px-7 py-4 font-semibold text-white transition-colors hover:bg-blue-700/45"
      >
        Personajes
      </RouterLink>
    </nav>

    <main class="flex flex-1 flex-col items-center justify-center gap-12 py-10">
      <header class="w-full">
        <h1 class="text-center text-6xl font-bold text-white">Referentes</h1>
      </header>

      <Carousel class="w-full max-w-xl">
        <CarouselContent>
          <CarouselItem v-for="foto in fotos" :key="foto.src">
            <img
              :src="foto.src"
              :alt="foto.alt"
              class="aspect-square w-full rounded-lg object-cover"
            />
            <p class="mt-2 text-center text-white">{{ foto.artista }}</p>
          </CarouselItem>
        </CarouselContent>
        <CarouselPrevious />
        <CarouselNext />
      </Carousel>
    </main>

    </div>

    <Footer class="mt-auto"/>

</template>

<style scoped>

</style>