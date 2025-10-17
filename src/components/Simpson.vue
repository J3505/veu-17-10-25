<template>

  <Card class="w-[350px]" v-if="simpson && simpson.id > 0">
    <CardHeader>
      <CardTitle>Soy el simpson el #{{ simpson.id }}</CardTitle>
      <!-- <CardDescription>Deploy your new project in one-click.</CardDescription> -->
    </CardHeader>
    <CardContent>
      <form>
        <div class="grid items-center w-full gap-4">
          <div class="flex flex-col space-y-1.5">
            <img :src="`https://cdn.thesimpsonsapi.com/500${simpson.image}`" :alt="simpson.image">
          </div>
          <div class="flex flex-col space-y-1.5">
            <label for="name" class="text-2xl font-bold">{{ simpson.name }}</label>
            <ul>
              <li v-for="frases in simpson.frase">{{ frases }}</li>
            </ul>
          </div>
        </div>
      </form>
    </CardContent>
    <CardFooter class="flex justify-between px-6 pb-6">
      <Button @click="simpsonId--" :disabled="simpsonId === 1" variant="outline">Anterior</Button>
      <Button @click="simpsonId++">Siguiente</Button>
    </CardFooter>
  </Card>

</template>

<script lang="ts" setup>
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion"
import { Button } from '@/components/ui/button'
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"

import { useSimpson } from '@/composables/useSimpson';
import { SimpsonResponse } from '@/interfaces/simpsonResponse';
import { ref, watch } from 'vue';
const defaultValue = 1


interface Simpson {
  id: number,
  name: string,
  image: string,
  frase: string[]

}

const simpson = ref<Simpson | null>(null)
const simpsonId = ref(1)


const { data } = useSimpson<SimpsonResponse>(
  () => `https://thesimpsonsapi.com/api/characters/${simpsonId.value}`
)
watch(data, (newSimpson) => {
  if (!newSimpson) return

  simpson.value = {
    id: newSimpson.id,
    name: newSimpson.name,
    image: newSimpson.portrait_path,
    frase: newSimpson.phrases
  }
})
</script>

<style lang="scss" scoped></style>
