<template>
  <q-card
    class="my-card q-pa-sm"
    :class="$q.screen.lt.md ? 'mobile-width' : ''"
  >
    <q-img :ratio="5/4" class="radius-10" :src="cardData.img"/>

    <q-card-section>
      <q-btn
        class="absolute"
        color="grey-3"
        fab
        padding="8px"
        size="34px"
        style="top: -30px; right: 12px; transform: translateY(-50%);"
        @click="cardData.favorite = !cardData.favorite"
      >
        <q-icon
          :color="cardData.favorite ? 'red' : 'black'"
          :name="cardData.favorite ? 'favorite' : 'img:icons/favorite.svg'"
          size="20px"
        />
      </q-btn>

      <div class="row no-wrap items-center q-mt-sm">
        <div class="q-pt-sm col font-18 ellipsis">
          {{ cardData.title }}
        </div>
      </div>
    </q-card-section>

    <q-card-section class="q-my-sm">
      <div class="text-h5 font-weight-600">
        Rs {{cardData.price}}
      </div>
    </q-card-section>
    <q-card-section class="q-mb-sm" v-if="cardData.box">
      <div class="row q-col-gutter-md">
        <div class="col-3">
          <div class="flex q-py-xs justify-center items-center bg-grey-4 rounded-borders text-grey-7">
            <q-icon
              class="q-mr-sm"
              size="24px"
              color="grey-7"
              name="bed"
            />
            {{cardData.box.bed}}
          </div>
        </div>
          <div class="col-3">
            <div class="flex q-py-xs justify-center items-center bg-grey-4 rounded-borders text-grey-7">
              <q-icon
                class="q-mr-sm"
                size="24px"
                color="grey-7"
                name="bathtub"
              />
              {{cardData.box.bath}}
            </div>
          </div>
        <div class="col-5">
          <div class="flex q-py-xs justify-center items-center bg-grey-4 rounded-borders text-grey-7">
            <q-icon
              class="q-mr-sm"
              size="24px"
              color="grey-7"
              name="img:icons/background_dot_small.svg"
            />
            {{cardData.box.areas}}
          </div>
        </div>
        </div>
    </q-card-section>
    <q-card-section class="q-mb-sm">
      <div class="row text-grey-7 text-weight-medium">
        <div class="col-6 flex items-center">
          <q-icon name="schedule" size="20px"/>
          <span class="q-pl-sm text-subtitle2">{{ cardData.schedule }}</span>
        </div>
        <div class="col-6 items-center">
          <div class=" ellipsis">
            <q-icon name="img:icons/distance.svg" size="24px"/>
            <span class="text-subtitle2">{{ cardData.location }}</span>
          </div>
        </div>

      </div>
    </q-card-section>
  </q-card>
</template>

<script setup>
import {ref} from "vue";

defineProps(['cardData']);
</script>
<style scoped>
.mobile-width {
  width: 95% !important;
  height: auto;
}
.my-card {
  border-radius: 12px;
}

.radius-10 {
  border-radius: 10px !important;
}

.q-card__section--vert {
  padding: 0px !important;
}
</style>
