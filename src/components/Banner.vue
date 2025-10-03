<template>
  <div
    :class="$q.screen.gt.sm ? 'flex q-py-lg' : ''"
  >
    <div
      :class="$q.screen.gt.sm ? 'order-last full-width' : ''"
      >
      <div :class="$q.screen.gt.sm ? 'container q-px-lg' : 'q-pl-md'">
        <Slider/>
      </div>
    </div>
    <div
         :class="$q.screen.gt.sm ? 'order-first full-width' : ''"

    >
      <div
        class="container "
        :class="$q.screen.gt.sm ? 'q-px-lg' : ''"
      >

        <div
          class="row justify-center items-center border-radius bg-primary"
          :class="$q.screen.gt.sm ? 'q-mt-xl' : ''"
        >
          <div class="col-md-3 gt-sm">
            <q-img src="images/banner-1.svg" />
          </div>
          <div class="col-12 col-md-6 text-center" :class="$q.screen.lt.md ? 'bg-arrow q-py-sm' : 'bg-arrow-2 q-py-md'">
            <h1 class="q-my-none text-white text-weight-bold" :class="$q.screen.lt.lg ? 'text-h5' : 'text-h4'">Grow your
              <br>Business with<br>
              <span class="text-positive text-weight-regular">OfferUp Advertising</span>
            </h1>
            <div class="q-mt-md">
              <q-btn
                class="text-weight-medium q-px-lg bg-btn q-ml-md font-20"
                :size="$q.screen.lt.md ? 'md' : 'lg'"
                rounded
                no-caps
                text-color="black"
              >
                Sell Faster
              </q-btn>
            </div>
          </div>
          <div class="col-md-3 gt-sm">
            <q-img src="images/banner-2.svg" />
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
//
import Slider from "components/Slider.vue";
</script>
<style scoped>
.bg-arrow {
  position: relative;
}
.bg-arrow:before {
  position: absolute;
  content: '';
  background-image: url("/bg-images/arrow_back_ios-left.svg");
  background-repeat: no-repeat;
  background-position: left;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}
.bg-arrow:after {
  position: absolute;
  content: '';
  background-image: url("/bg-images/arrow_back_ios-right.svg");
  background-repeat: no-repeat;
  background-position: right;
  width: 100%;
  height: 100%;
  top: 0;
  right: 0;
}
.bg-arrow-2 {
  position: relative;
}
.bg-arrow-2:before {
  position: absolute;
  content: '';
  background-image: url("/bg-images/arrow_back_left.svg");
  background-repeat: no-repeat;
  background-position: left;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}
.bg-arrow-2:after {
  position: absolute;
  content: '';
  background-image: url("/bg-images/arrow_back_right.svg");
  background-repeat: no-repeat;
  background-position: right;
  width: 100%;
  height: 100%;
  top: 0;
  right: 0;
}
.border-radius {
  border-radius: 10px;
}
</style>
