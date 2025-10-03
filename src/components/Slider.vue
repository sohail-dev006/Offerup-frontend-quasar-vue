<template>
  <div class="q-py-md">
    <div
        class="font-weight-600"
        :class="$q.screen.gt.sm ? 'font-28' : 'text-h5'"
    >
      Categories
    </div>
    <Carousel v-bind="$q.screen.gt.sm ? config : config2">
      <Slide
          v-for="items in navigate"
          :key="items"
      >
        <RouterLink :to="items.to">
          <div class="text-center">
            <q-avatar
                :size="$q.screen.gt.sm ?  '148px' : '70px'"
            >
              <img
                  :src="items.image"
              >
            </q-avatar>
            <p
                class=" text-center text-black q-mb-none text-weight-medium "
                :class="$q.screen.gt.sm ? 'text-h6 q-mt-md' : 'text-subtitle2 q-mt-sm'"
            >
                {{items.label}}
            </p>
          </div>
        </RouterLink>
      </Slide>

      <template #addons>
        <Navigation class="gt-sm" />
      </template>
    </Carousel>
  </div>

</template>

<script setup>
import 'vue3-carousel/carousel.css'
import { Carousel, Slide, Navigation } from 'vue3-carousel'
import {useRouter} from "vue-router";
const router = useRouter();

const images = Array.from({ length: 10 }, (_, index) => ({
  id: index + 1,
  url: `https://picsum.photos/seed/${Math.random()}/800/600`,
}))
const navigate = [
  {
    image : '/images/mobile.svg',
    label : 'Mobiles',
    to : '/'
  },
  {
    image : '/images/car.svg',
    label : 'Vehicles',
    to : ''
  },
  {
    image : '/images/property.svg',
    label : 'Property For Sale',
    to : ''
  },
  {
    image : '/images/rent-property.svg',
    label : 'Property For Rent',
    to : ''
  },
  {
    image : '/images/electronics.svg',
    label : 'Electronics',
    to : ''
  },
  {
    image : '/images/bikes.svg',
    label : 'Bikes',
    to : ''
  },
  {
    image : '/images/rent-property.svg',
    label : 'Property For Rent',
    to : ''
  },
  {
    image : '/images/property.svg',
    label : 'Property For Sale',
    to : ''
  },
]
const breakpoint = {
  breakpoints: {
    // 300px and up
    320: {
      itemsToShow: 4.5,
      snapAlign: 'start',
    },
    // 400px and up
    400: {
      itemsToShow: 4.5,
      snapAlign: 'start',
    },
    // 500px and up
    500: {
      itemsToShow: 5.5,
      snapAlign: 'start',
    },
    900: {
      itemsToShow: 5,
      snapAlign: 'start',
    },
    1100: {
      itemsToShow: 6,
      snapAlign: 'start',
    },
  },
}
// Carousel configuration
const config2 = {
  height: 125,
  itemsToShow: 3.5,
  gap: 1,
  snapAlign: 'start',
  breakpointMode: 'carousel',
  ...breakpoint
}
const config = {
  height: 200,
  itemsToShow: 1,
  gap: 1,
  snapAlign: 'center',

  // 'breakpointMode' determines how the carousel breakpoints are calculated
  // Acceptable values: 'viewport' (default) | 'carousel'
  // 'viewport' - breakpoints are based on the viewport width
  // 'carousel' - breakpoints are based on the carousel width
  breakpointMode: 'carousel',

  // Breakpoints are mobile-first
  // Any settings not specified will fall back to the carousel's default settings
  ...breakpoint
}
defineOptions({
  name: "Slider"
})
</script>

<style scoped>
:deep(a:-webkit-any-link ){
  text-decoration: none !important;
}
.word-break {
  word-wrap: break-word;
}
.carousel__slide {
  align-items: normal;
}
:deep(.carousel__prev) {
  height: 68px;
  border-radius: 12px;
  background-color: #F4F4F4;
  border: 2px solid #C2D4AB;
  color: #1C1B1F;
}
:deep(.carousel__next) {
  height: 68px;
  border-radius: 12px;
  background-color: #F4F4F4;
  border: 2px solid #C2D4AB;
  color: #1C1B1F;
}

</style>
