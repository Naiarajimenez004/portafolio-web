
<script setup lang="ts">

import Navigation from '@/components/ui/Navegador/Navigation/Navigation.vue';
import { Home } from '@lucide/vue';
import Footer from '@/components/ui/footer/footer.vue';
import { Button } from '@/components/ui/button'
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from '@/components/ui/card'
import { toast } from 'vue-sonner'


const mostrarNotificacion = () => {
  toast('Mensaje enviado', {
    description: 'Hemos recibido tus datos.',
  });
};

 const menuItems = [
  { label: 'Proyecto', href: '/Proyecto'},
  { label: 'Nosotras', href: '/Nosotras'},
  { label: 'Contacto', href: '/Contacto'}
]

</script>

<template >
    <div class="min-h-screen flex flex-col fondo">
    <nav class="flex items-center gap-6 p-6 bg-blue-950 justify-between">
        <router-link class="flex items-center justify-between text-2xl"
        to="/"
        >       
            <Home class="h-8 w-8 text-white hover:text-gray-500" /> 
        </router-link> 

        <Navigation :items="menuItems"/>
    </nav>


    <div class="flex flex-col lg:flex-row items-center justify-center gap-8 mt-8 mb-40">

    <div class="block w-11/12 max-w-xs sm:max-w-sm lg:max-w-md rounded-lg overflow-hidden shadow-lg mt-8 lg:mt-40 mb-40">
        <div class="aspect-square">
          <iframe
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d7443.153350007668!2d-0.3846400023953677!3d39.47101118642866!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0xd604f1cd49e59d1%3A0xd55b69f6fc2f1c6a!2sEspacio%20RARO%20Hairlab!5e1!3m2!1ses!2ses!4v1795681405637!5m2!1ses!2ses"
            class="w-full h-full rounded-lg"
            :style="{ border: 0 }"
            allowFullScreen
            referrerPolicy="no-referrer-when-downgrade"
          ></iframe> 
        </div>
    </div> 

    <Card class="w-full max-w-sm bg-blue-900/50">
        <CardHeader>
        <CardTitle class="text-indigo-300 text-2xl">¡Participa con nosotras!</CardTitle>
        <CardDescription class="text-gray-300">
            introduce tu gmail para recibir información
        </CardDescription>
        </CardHeader>
        <CardContent>
        <form>
            <div class="grid w-full items-center gap-4">
            
            <div class="flex flex-col space-y-1.5">
                <Label class="self-start bg-blue-800/50 rounded text-indigo-300" for="email" >Email</Label>
                <Input class="bg-blue-700/40 rounded" id="email" type="email" placeholder="m@example.com" />
            </div>
            <div class="flex flex-col space-y-1.5">
                <div class="flex items-center">
                <Label class="bg-blue-800/50 rounded text-indigo-300" for="password">Password</Label>

                </div>
                <Input class="bg-blue-700/40 rounded" id="password" type="password" />
            </div>

            <div class="flex flex-col space-y-1.5">
                <Label class="self-start bg-blue-800/50 rounded text-indigo-300" for="Escribe tu mensaje" >Escribe tu mensaje</Label>
                <Input class="bg-blue-700/40 rounded" id="email" type="email" placeholder="" />
            </div>

            </div>


        </form>
        </CardContent>
        <CardFooter class="flex flex-col gap-2">
        
              <Button class="w-full text-1xl text-indigo-200 bg-blue-800 hover:bg-blue-950 transition-colors"
                variant="outline"
                type="button"
               
                @click="() =>
                toast('Mensaje enviado', {
                    description: '¡Gracias por tu mensaje!, nos pondremos en contacto contigo lo antes posible',
                    action: {
                    label: 'Deshacer',
                    onClick: () => console.log('Deshacer acción'),
                    },
                })              
              "
              >

                
                
                Enviar
              </Button>
        </CardFooter>
    </Card>
       
    </div>
   
    <Footer class="mt-auto"/>

    </div>

</template>

<style scoped>

.fondo {
  background-image: url('/imagenes/fondocontacto.jpg');
  background-size: cover;
  background-position: center;
  background-position: bottom;
  background-repeat: no-repeat;

}

</style>