<script setup lang="ts">
import Footer from '@/components/ui/footer/footer.vue';
import { ref } from 'vue'
import {
  Pagination,
  PaginationContent,
  PaginationItem,
  PaginationNext,
  PaginationPrevious,
} from '@/components/ui/pagination'

const paginaActual = ref(1)


</script>


<template>
    <div>
    <nav class="flex w-full items-center justify-between bg-blue-900/90 px-8 py-6">
      <RouterLink
        to="/Referentes"
        class="rounded-md bg-blue-850 px-7 py-4 font-semibold text-white transition-colors hover:bg-blue-700/45"
      >
        Atrás
      </RouterLink>
      <RouterLink
        to="/Home"
        class="rounded-md bg-blue-850 px-7 py-4 font-semibold text-white transition-colors hover:bg-blue-700/45"
      >
        Inicio
      </RouterLink>
    </nav>



 <main class="min-h-screen bg-blue-900/70 px-6 py-12">
    <div class="mx-auto flex max-w-5xl flex-col gap-10 bg-blue-900/70">
      <article  v-if="paginaActual === 1" class="flex flex-col items-center gap-6 rounded-xl bg-purple-900/40 p-6 shadow-md md:flex-row">
        <h2 class="mb-3 text-center text-2xl font-medium text-indigo-100">Noname</h2>
        <img
            src="/public/imagenes/noname.jpg"
            alt="Noname"
            class="aspect-square w-full shrink-0 rounded-lg object-cover md:w-80"
        />
        <div class="min-h-40 w-full flex-1 rounded-lg bg-purple-950/30 p-6">
          <div class="space-y-4 text-indigo-100 leading-relaxed">
            <p class="times-new-roman">
              Es una estudiante de último grado de instituto de 17 años. “NONAME” viene a partir de no querer ponerle un nombre, al igual que no hay un contexto geográfico claro (aunque se sobreentiende que es España). A lo largo de todo el cortometraje no se menciona su nombre. Con esto mi intención es que sirva de espejo para que el espectador se pueda sentir identificado y se proyecte en ella. Está inspirada en mi misma (la directora:) a su edad.
            </p>
            <p class="times-new-roman">
              Al mismo tiempo que estudia, trabaja en una cafetería a medio tiempo y práctica de manera obsesiva la confección de prendas, ya que su sueño es ser diseñadora. Su agenda está constantemente apretada y sus niveles de ansiedad por los aires. Llega a tal punto que permanece varios días sin dormir, ahí es cuando sucede lo paranormal; ¿es una pesadilla?, ¿es real?, ¿solo ella pasa por esto?
            </p>
            <p class="times-new-roman">
              NONAME representa un problema generacional, con el que muchos jóvenes pueden sentirse identificados. Hacer todo lo posible para aspirar a una vida mejor de la que tuvieron sus padres, sentir que el futuro es incierto y que hay que esforzarse para poder subsistir cómodamente.
            </p>
            <p class="times-new-roman">
              A la vez que está contenida por la presión, se pueden ver pequeños reflejos de que es simplemente una adolescente (como en su habitación) pero que está dando el paso a ser adulta y el panorama es muy incierto.
            </p>
          </div>
        </div>
      </article>

      <article v-else class="flex flex-col items-center gap-6 rounded-xl bg-purple-900/40 p-6 shadow-md md:flex-row">
      <h2 class="mb-3 text-center text-2xl font-medium text-indigo-100">Greta</h2>
        <img
            src="/public/imagenes/greta.jpg"
            alt="Greta"
            class="aspect-square w-full shrink-0 rounded-lg object-cover md:w-80"
        />
        <div class="min-h-40 w-full flex-1 rounded-lg bg-purple-950/30 p-6">
          <div class="space-y-4 text-indigo-100 leading-relaxed">
            <p class="times-new-roman">
              Es compañera de clase de NONAME. También tiene 17 años. Funciona como “la otra cara de la misma moneda” respecto a la protagonista.
            </p>
            <p class="times-new-roman">
              Aunque en el guión no se menciona explícitamente, Greta viene de una familia acomodada con la que es cercana y está bastante bien integrada en clase. Va al mismo colegio católico que NONAME, lleva toda la vida estudiando ahí, sin embargo no cree en Dios, y es burlona respecto a ese tema. Tanto ella como su familia son locales, es decir, viven en el mismo lugar del que provienen (al contrario del contexto migrante que rodea a NONAME).
            </p>
            <p class="times-new-roman">
              Es una persona vibrante, despreocupada, optimista, rebelde y segura de sí misma. No destaca mucho en clase y por lo general parece estar bastante tranquila. Es demasiado positiva, tanto que a veces está desconectada de la realidad, pero no lo hace a propósito. Tiende a huir de los problemas, evita el conflicto y se hace un poco la tonta. Tiene un humor un poco absurdo. Siente celos de NONAME, porque no tiene claro que quiere hacer con su vida y siente que no es tan inteligente como ella. Ve a su amiga como una persona extraordinaria y le gustaría ser así, la admira y por eso está ahí para ella. Su vida es tan estable que le parece aburrida, el caos que rodea a NONAME le divierte.
            </p>
          </div>
        </div>
      </article>

        <Pagination 
        v-model:page="paginaActual"
        :total="2"
        :items-per-page="1"        
        class="mt-8 flex justify-center"
        >
            <PaginationContent>
            <PaginationPrevious>Anterior</PaginationPrevious>
            <PaginationItem :value="1" :is-active="paginaActual === 1">1</PaginationItem>
            <PaginationItem :value="2" :is-active="paginaActual === 2">2</PaginationItem>
            <PaginationNext>Siguiente</PaginationNext>
            </PaginationContent>
        </Pagination>

    </div>
  </main>
    </div>

<Footer class="mt-auto"/>

</template>

<style scoped>

.times-new-roman {
  font-family: 'Times New Roman', serif;
}
</style>
