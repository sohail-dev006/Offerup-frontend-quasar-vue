<template>
  <q-page>
    <Banner/>
    <div class="bg-sponsored q-py-xl gt-sm">
      <div
        class="container q-px-lg"
      >
        <div :class="$q.screen.lt.md ? 'q-col-gutter-md justify-center' : 'q-col-gutter-md'"
             class="row"
        >
          <div class="col-11 col-sm-6 col-md-4  col-lg-3">
            <q-card class="my-card text-white bg-sponsored-card">
              <q-card-section>
                <div class="text-h4 font-weight-600 text-black">Sponsored Ads</div>
                <div class="text-subtitle1 line-height-1-2">Buy from the verified sellers to get best quality assured
                </div>
              </q-card-section>

              <q-card-section class="q-pt-none">
                <q-btn
                  class="bg-white text-black"
                  label="View More"
                  no-caps
                  padding="6px 24px"
                  rounded
                  size="20px"
                />
              </q-card-section>
              <div class=" q-mt-xs q-pb-sm text-right">
                <q-img class="" src="images/shopping-icon.svg" width="80%"/>
              </div>

            </q-card>
          </div>
          <div v-for="card in featureCard" :key="card" class="col-11 col-sm-6 col-md-4  col-lg-3">
            <Card :card-data="card"/>
          </div>
        </div>
      </div>
    </div>


    <div class="q-py-xl gt-sm">
      <div
        :class="$q.screen.lt.xl ? 'q-px-lg' : ''"
        class="container bg-like q-pa-lg my-card"

      >
        <div class="row">
          <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md">
            You May Like
          </div>
          <div class="col-4 col-sm-6 text-right">
            <q-btn
              :label="$q.screen.gt.sm ? 'See All' : ''"
              class="text-white"
              color="primary"
              icon-right="arrow_forward_ios"
              no-caps
              padding="6px 12px"
              push
              size="16px"
            />
          </div>
        </div>
        <div :class="$q.screen.lt.md ? 'q-col-gutter-md justify-center' : 'q-col-gutter-md'"
             class="row"
        >
          <div v-for="card in mayLikeCard" :key="card" class="col-11 col-sm-6 col-md-4  col-lg-3">
            <Card :card-data="card"/>
          </div>
        </div>
      </div>
    </div>

    <div class="q-py-xl gt-sm">
      <div
        :class="$q.screen.lt.xl ? 'q-px-lg' : ''"
        class="container bg-like q-pa-lg my-card"

      >
        <div class="row">
          <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md">
            Mobile Phones
          </div>
          <div class="col-4 col-sm-6 text-right">
            <q-btn
              :label="$q.screen.gt.sm ? 'See All' : ''"
              class="text-white"
              color="primary"
              icon-right="arrow_forward_ios"
              no-caps
              padding="6px 12px"
              push
              size="16px"
            />
          </div>
        </div>
        <div :class="$q.screen.lt.md ? 'q-col-gutter-md justify-center' : 'q-col-gutter-md'"
             class="row"
        >
          <div v-for="card in mobileCard" :key="card" class="col-11 col-sm-6 col-md-4  col-lg-3">
            <Card :card-data="card"/>
          </div>
        </div>
      </div>
    </div>

    <div class="q-py-xl gt-sm">
      <div
        :class="$q.screen.lt.xl ? 'q-px-lg' : ''"
        class="container bg-like q-pa-lg my-card"

      >
        <div class="row">
          <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md">
            Houses
          </div>
          <div class="col-4 col-sm-6 text-right">
            <q-btn
              :label="$q.screen.gt.sm ? 'See All' : ''"
              class="text-white"
              color="primary"
              icon-right="arrow_forward_ios"
              no-caps
              padding="6px 12px"
              push
              size="16px"
            />
          </div>
        </div>
        <div :class="$q.screen.lt.md ? 'q-col-gutter-md justify-center' : 'q-col-gutter-md'"
             class="row"
        >
          <div v-for="card in housesCard" :key="card" class="col-11 col-sm-6 col-md-4  col-lg-3">
            <Card :card-data="card"/>
          </div>
        </div>
      </div>
    </div>

    <!--Mobile View Start-->

    <div class="row justify-center q-py-lg bg-sponsored lt-md">
      <div class="col-12">
        <Carousel
          v-bind="featureCarouselConfig"
        >
          <Slide
            class="text-black"
          >
            <div class="row q-ml-md q-px-sm">
              <div class="col-12">
                <q-card class="my-card text-white bg-sponsored-card">
                  <q-card-section>
                    <div class="text-h5 font-weight-600 text-black">Sponsored Ads</div>
                    <div class="text-caption line-height-1-2">Buy from the verified sellers to get best quality
                      assured
                    </div>
                  </q-card-section>

                  <q-card-section class="q-pt-none">
                    <q-btn
                      class="bg-white text-black"
                      label="View More"
                      no-caps
                      padding="6px 24px"
                      rounded
                      size="14px"
                    />
                  </q-card-section>
                  <div class=" q-mt-xs q-pb-sm text-right">
                    <q-img class="" src="images/shopping-icon.svg" width="95%"/>
                  </div>

                </q-card>
              </div>
            </div>

          </Slide>
          <Slide
            v-for="card in featureCard"
            :key="card"
            class="text-black"
          >
            <Card :card-data="card"/>
          </Slide>
        </Carousel>
      </div>
    </div>


    <div class="row justify-center q-py-lg lt-md">
      <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md q-pl-lg">
        You May Like
      </div>
      <div class="col-4 col-sm-6 text-right q-pr-lg">
        <q-btn
          class="text-primary"
          color="primary"
          flat
          label="See All"
          no-caps
          padding="6px 12px"
          size="16px"
        />
      </div>
      <div class="col-12 q-pl-lg">
        <Carousel
          v-bind="featureCarouselConfig"
        >
          <Slide
            v-for="card in mayLikeCard"
            :key="card"
            class="text-black"
          >
            <Card :card-data="card"/>
          </Slide>
        </Carousel>
      </div>
    </div>


    <div class="row justify-center q-py-lg lt-md">
      <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md q-pl-lg">
        Mobile Phones
      </div>
      <div class="col-4 col-sm-6 text-right q-pr-lg">
        <q-btn
          class="text-primary"
          color="primary"
          flat
          label="See All"
          no-caps
          padding="6px 12px"
          size="16px"
        />
      </div>
      <div class="col-12 q-pl-lg">
        <Carousel
          v-bind="featureCarouselConfig"
        >
          <Slide
            v-for="card in mobileCard"
            :key="card"
            class="text-black"
          >
            <Card :card-data="card"/>
          </Slide>
        </Carousel>
      </div>
    </div>


    <div class="row justify-center q-py-lg lt-md">
      <div class="col-8 col-sm-6 text-h5 font-weight-600 q-mb-md q-pl-lg">
        Houses
      </div>
      <div class="col-4 col-sm-6 text-right q-pr-lg">
        <q-btn
          class="text-primary"
          color="primary"
          flat
          label="See All"
          no-caps
          padding="6px 12px"
          size="16px"
        />
      </div>
      <div class="col-12 q-pl-lg">
        <Carousel
          v-bind="featureCarouselConfig"
        >
          <Slide
            v-for="card in housesCard"
            :key="card"
            class="text-black"
          >
            <Card :card-data="card"/>
          </Slide>
        </Carousel>
      </div>
    </div>

  </q-page>
</template>

<script setup>
//
import Banner from "components/Banner.vue";
import Card from "components/Card.vue";
import {ref} from "vue";

const navigate = [
  {
    image: '/images/mobile.svg',
    label: 'Mobiles',
    to: '/'
  },
  {
    image: '/images/car.svg',
    label: 'Vehicles',
    to: ''
  },
  {
    image: '/images/property.svg',
    label: 'Property For Sale',
    to: ''
  },
  {
    image: '/images/rent-property.svg',
    label: 'Property For Rent',
    to: ''
  },
  {
    image: '/images/electronics.svg',
    label: 'Electronics',
    to: ''
  },
  {
    image: '/images/bikes.svg',
    label: 'Bikes',
    to: ''
  },
  {
    image: '/images/rent-property.svg',
    label: 'Property For Rent',
    to: ''
  },
  {
    image: '/images/property.svg',
    label: 'Property For Sale',
    to: ''
  },
]


const featureCard = ref(
  [
    {
      img: 'images/adds-images/mobile-img.svg',
      title: 'Samsung S24  Ultra 5G 16gb 256gb',
      price: '240,000',
      schedule: '2 days ago',
      location: 'Mumtazabad, Multan',
      favorite: true,
      badge: 'home'
    },
    {
      img: 'images/adds-images/bike-1.svg',
      title: 'Suzuki GSX 125R Cocktail Red Mo',
      price: '450,000',
      schedule: '12 hours ago',
      location: 'Dehli Gate, Multan',
      favorite: false,
    },
    {
      img: 'images/adds-images/bike-2.svg',
      title: 'Honda CG 125 2024 Urgent For Sale',
      price: '310,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
    },
  ]
)
const mayLikeCard = ref(
  [
    {
      img: 'images/adds-images/mobile-img.svg',
      title: 'Samsung S24  Ultra 5G 16gb 256gb',
      price: '240,000',
      schedule: '2 days ago',
      location: 'Mumtazabad, Multan',
      favorite: true,
      badge: 'home'
    },
    {
      img: 'images/adds-images/bike-1.svg',
      title: 'Suzuki GSX 125R Cocktail Red Mo',
      price: '450,000',
      schedule: '12 hours ago',
      location: 'Dehli Gate, Multan',
      favorite: false,
    },
    {
      img: 'images/adds-images/bike-2.svg',
      title: 'Honda CG 125 2024 Urgent For Sale',
      price: '310,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
    },
    {
      img: 'images/adds-images/bike-2.svg',
      title: 'Honda CG 125 2024 Urgent For Sale',
      price: '310,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
    },
  ]
)

const mobileCard = ref(
  [
    {
      img: 'images/adds-images/mobile-1.svg',
      title: 'Samsung A71 5G 8gb 128gb condition 10/10',
      price: '48,000',
      schedule: '2 days ago',
      location: 'Mumtazabad, Multan',
      favorite: true,
    },
    {
      img: 'images/adds-images/mobile-2.svg',
      title: 'Samsung S24 Ultra 5G 16gb 128gb',
      price: '230,000',
      schedule: '12 hours ago',
      location: 'Dehli Gate, Multan',
      favorite: false,
    },
    {
      img: 'images/adds-images/mobile-3.svg',
      title: 'iPhone 15 Pro Max 1TB',
      price: '530,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
    },
    {
      img: 'images/adds-images/mobile-4.svg',
      title: 'iPhone X 256gb Just Like New',
      price: '92,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
    },
  ]
)

const housesCard = ref(
  [
    {
      img: 'images/adds-images/house-1.svg',
      title: 'Modern Architecture Grand Villa With',
      price: '9,700,000',
      schedule: '2 days ago',
      location: 'Mumtazabad, Multan',
      box: {
        bed: '4',
        bath: '4',
        areas: '2 kanal'
      },
      favorite: true,
    },
    {
      img: 'images/adds-images/house-2.svg',
      title: 'Mansion Palace Unique Architecture',
      price: '8,950,000,0',
      schedule: '12 hours ago',
      location: 'Dehli Gate, Multan',
      favorite: false,
      box: {
        bed: '4',
        bath: '4',
        areas: '2 kanal'
      },
    },
    {
      img: 'images/adds-images/house-3.svg',
      title: '10 Marla Splendind House For Sale',
      price: '49,000,000',
      schedule: '2 days ago',
      location: 'Dolat Gate, Multan',
      favorite: false,
      box: {
        bed: '4',
        bath: '4',
        areas: '2 kanal'
      },
    },
    {
      img: 'images/adds-images/house-4.svg',
      title: 'Grand Villa Brutalist Architecture',
      price: '9,700,000',
      schedule: '2 days ago',
      location: 'Model Town Phase I, Multan',
      favorite: false,
      box: {
        bed: '4',
        bath: '4',
        areas: '2 kanal'
      },
    },
  ]
)

// test test test
import 'vue3-carousel/carousel.css'
import {Carousel, Slide, Navigation} from 'vue3-carousel'
// Carousel configuration
const featureCarouselConfig = {
  height: 400,
  itemsToShow: 1,
  gap: 1,
  snapAlign: 'left',

  // 'breakpointMode' determines how the carousel breakpoints are calculated
  // Acceptable values: 'viewport' (default) | 'carousel'
  // 'viewport' - breakpoints are based on the viewport width
  // 'carousel' - breakpoints are based on the carousel width
  breakpointMode: 'carousel',

  breakpoints: {
    // 300px and up
    320: {
      itemsToShow: 1.25,
      snapAlign: 'start',
    },
    // 400px and up
    400: {
      itemsToShow: 1.25,
      snapAlign: 'start',
    },
    // 500px and up
    500: {
      itemsToShow: 2.25,
      snapAlign: 'start',
    },
    900: {
      itemsToShow: 3.25,
      snapAlign: 'start',
    },
    1100: {
      itemsToShow: 4,
      snapAlign: 'start',
    },
  },
}
defineOptions({
  name: "Slider"
})
</script>

<style scoped>
.my-card {
  border-radius: 12px;
}

.bg-like {
  background-color: #F1F5ED;
}
</style>
