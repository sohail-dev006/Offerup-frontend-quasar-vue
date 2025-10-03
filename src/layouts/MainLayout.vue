<template>
  <q-layout view="lHh Lpr fFf">
    <q-header
      :class="$q.screen.gt.sm ? 'q-py-lg' : 'q-py-md'"
      class="bg-primary"
      elevated
      reveal
    >
      <div
        :class="$q.screen.gt.sm ? 'q-px-lg' : 'q-px-md'"
        class="container"
      >
        <div
          :class="$q.screen.gt.sm ? 'justify-center items-center' : ''"
          class="row"
        >
          <div class="col-12">
            <div class="row">
              <div class="col-12 col-sm-8 col-md-12">
                <q-toolbar class="q-pa-none">
                  <q-btn
                    v-if="$q.screen.xs"
                    aria-label="Menu"
                    color="white"
                    dense
                    flat
                    icon="menu"
                    padding="0px"
                    round
                    size="22px"
                    @click="toggleLeftDrawer"
                  />
                  <q-toolbar-title
                    :class="$q.screen.gt.sm ? 'text-h4' : 'text-h5 q-pa-xs'"
                    class="text-white font-weight-600"
                  >
                    <a class="text-white" href="http://" target="_blank">
                      <q-img
                        :width="$q.screen.gt.sm ? '53px' : '40px'"
                        src="offer_up_logo.svg"
                      />
                      Offer Up
                      <span class="text-caption text-weight-regular text-accent gt-sm">
                  Find Mobiles Phones, Cars and much more...
                </span>
                    </a>
                  </q-toolbar-title>
                </q-toolbar>
              </div>
              <div class="col-8 col-sm-4 lt-md select">
                <div class="">
                  <q-select
                    v-model="model"
                    :options="options"
                    bg-color="grey-9"
                    dense
                    hide-dropdown-icon
                    outlined
                    rounded
                  >
                    <template v-slot:prepend>
                      <q-icon color="white" name="location_on"/>
                    </template>
                  </q-select>
                </div>
              </div>
            </div>

            <div
              :class="$q.screen.gt.sm ? 'q-mt-md  q-col-gutter-x-md justify-center' : 'q-mt-sm'"
              class="row"
            >
              <div class="col-md-4 col-lg-3 gt-sm">
                <q-input v-model="text" bg-color="white" outlined placeholder="Location" rounded/>
              </div>
              <div class="col-10 col-md-4 col-lg-6">
                <q-input
                  v-model="text"
                  bg-color="white"
                  bottom-slots
                  class="q-pa-none"
                  outlined
                  placeholder="Search"
                  rounded
                >
                  <template v-slot:append>
                    <q-icon
                      class="bg-black q-px-md radius-22"
                      color="white"
                      name="search"
                      size="38px"
                    />
                  </template>
                </q-input>
              </div>
              <div class="col-2 col-md-4 col-lg-3 text-right ">
                <div class="lt-md">
                  <q-btn color="white" icon="notifications" push round text-color="primary"/>
                </div>
                <div class="gt-sm">
                  <q-btn
                    class="text-weight-medium q-px-lg font-20"
                    color="white"
                    label="Login"
                    no-caps
                    padding="6px 28px"
                    rounded
                    text-color="black"
                  />
                  <q-btn
                    class="text-weight-medium q-px-lg bg-btn q-ml-md  font-20"
                    no-caps
                    rounded
                    size="lg"
                    text-color="black"
                  >
                    <q-icon
                      class="q-pr-sm"
                      name="add"
                      size="20px"
                    />
                    Sell
                  </q-btn>

                </div>
              </div>
            </div>
            <div class="row q-mt-md gt-sm">
              <div class="col-md-4 col-lg-2">
                <q-btn-dropdown
                  class="text-subtitle1"
                  color="grey-9"
                  icon="menu"
                  label="All Categories"
                  no-caps
                  push
                  rounded
                  @click="onMainClick"
                >
                  <q-list>
                    <q-item v-close-popup clickable @click="onItemClick">
                      <q-item-section avatar>
                        <q-avatar color="primary" icon="folder" text-color="white"/>
                      </q-item-section>
                      <q-item-section>
                        <q-item-label>Photos</q-item-label>
                        <q-item-label caption>February 22, 2016</q-item-label>
                      </q-item-section>
                      <q-item-section side>
                        <q-icon color="amber" name="info"/>
                      </q-item-section>
                    </q-item>

                    <q-item v-close-popup clickable @click="onItemClick">
                      <q-item-section avatar>
                        <q-avatar color="secondary" icon="assignment" text-color="white"/>
                      </q-item-section>
                      <q-item-section>
                        <q-item-label>Vacation</q-item-label>
                        <q-item-label caption>February 22, 2016</q-item-label>
                      </q-item-section>
                      <q-item-section side>
                        <q-icon color="amber" name="info"/>
                      </q-item-section>
                    </q-item>
                  </q-list>
                </q-btn-dropdown>
              </div>
              <div class="col-md-8 col-lg-9">
                <q-tabs
                  v-model="tab"
                  active-color="positive"
                  align="left"
                  class="text-white"
                  dense
                  indicator-color="transparent"
                  no-caps
                >
                  <q-route-tab
                    v-for="item in tabs"
                    :key="item"
                    :label="item.label"
                    :ripple="false"
                    :to="item.to"
                  />
                </q-tabs>
              </div>
            </div>
          </div>
        </div>

      </div>
    </q-header>
    <q-drawer
      v-model="leftDrawerOpen"
      :show-if-above="$q.screen.xs"
      bordered
    >
      <q-list>
        <q-item-label
          header
        >
          Essential Links
        </q-item-label>

        <EssentialLink
          v-for="link in linksList"
          :key="link.title"
          v-bind="link"
        />
      </q-list>
    </q-drawer>

    <!--Desktop View Footer Start-->
    <q-footer class="gt-sm absolute-bottom" elevated reveal>
      <div class="bg-primary q-pt-xl gt-sm">
        <div class="container q-px-lg">
          <div :class="$q.screen.lt.lg ? 'q-col-gutter-y-md' : ''"
               class="row link-hover"
          >
            <div class="col-md-4 col-lg-2">
              <q-toolbar-title class="text-h4 text-white font-weight-600">
                <q-img
                  src="offer_up_logo.svg"
                  width="53px"
                />
                Offer Up
              </q-toolbar-title>
            </div>
            <div class="col-md-4 col-lg-2">
              <p class="text-white font-18 q-mb-none">POPULAR CATEGORIES</p>
              <ul class="text-subtitle2">
                <a href="http://" target="_blank">
                  <li>Cars</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Flats for rent</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Mobile Phones</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Jobs</li>
                </a>
              </ul>
            </div>
            <div class="col-md-4 col-lg-2">
              <p class="text-white font-18 q-mb-none">TRENDING SEARCHES</p>
              <ul class="text-subtitle2">
                <a href="http://" target="_blank">
                  <li>Bikes</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Watches</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Books</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Dogs</li>
                </a>

              </ul>
            </div>
            <div class="col-md-4 col-lg-1">
              <p class="text-white font-18 q-mb-none">ABOUT US</p>
              <ul class="text-subtitle2">
                <a href="http://" target="_blank">
                  <li>Our Blog</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Contact Us</li>
                </a>
              </ul>
            </div>
            <div class="col-md-4 col-lg-2">
              <p class="text-white font-18 q-mb-none">OFFER UP</p>
              <ul class="text-subtitle2">
                <a href="http://" target="_blank">
                  <li>Help</li>
                </a>
                <a href="http://" target="_blank">
                  <li>Terms & Condition</li>
                </a>
              </ul>
            </div>
            <div class="col-md-4 col-lg-3">
              <p class="text-white font-18 q-mb-none">FOLLOW US</p>
              <div class="row q-mt-sm">
                <div
                  v-for="item in socailIcon"
                  :key="item"
                  class="col-2"
                >
                  <q-avatar rounded size="30px">
                    <a :href="item.link" target="_blank">
                      <img :src="item.img">
                    </a>
                  </q-avatar>
                </div>
              </div>
              <div class="row q-col-gutter-x-md q-mt-md">
                <div class="col-6">
                  <q-img src="icons/applestore.svg"/>
                </div>
                <div class="col-6">
                  <q-img src="icons/playstore.svg"/>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="bg-positive flex flex-center q-mt-xl  q-py-md">
          <p class="text-center text-black q-mb-none text-weight-medium">Copyrights © 2024 Offer UP. All rights reserved
            by 
            <a href="http://"><span class="text-black">Nodesol.</span></a>
          </p>
        </div>
      </div>

    </q-footer>

    <!--Desktop View Footer End-->

    <!--Mobile View Footer Start-->

    <q-footer bordered class="bg-primary text-white footer lt-md footer-2">
      <q-tabs
        v-model="tab"
        active-color="positive"
        class="text-white text-caption"
        indicator-color="transparent"
        no-caps
      >
        <q-route-tab
          v-for="items in mobileTabs"
          :key="items"
          :class="items.name === 'shop' ? 'rounded-borders bg-positive ' : $q.screen.xs ? 'q-pa-none' : ''"
          :icon="items.icon"
          :label="items.label"
          :name="items.name"
          :ripple="false"
          :to="items.to"
        />

      </q-tabs>

    </q-footer>

    <!--Mobile View Footer End-->


    <q-page-container>
      <router-view/>
    </q-page-container>
  </q-layout>
</template>

<script setup>
import {ref} from 'vue'
import EssentialLink from 'components/EssentialLink.vue'

const linksList = [
  {
    title: 'Docs',
    caption: 'quasar.dev',
    icon: 'school',
    link: 'https://quasar.dev'
  },
  {
    title: 'Github',
    caption: 'github.com/quasarframework',
    icon: 'code',
    link: 'https://github.com/quasarframework'
  },
  {
    title: 'Discord Chat Channel',
    caption: 'chat.quasar.dev',
    icon: 'chat',
    link: 'https://chat.quasar.dev'
  },
  {
    title: 'Forum',
    caption: 'forum.quasar.dev',
    icon: 'record_voice_over',
    link: 'https://forum.quasar.dev'
  },
  {
    title: 'Twitter',
    caption: '@quasarframework',
    icon: 'rss_feed',
    link: 'https://twitter.quasar.dev'
  },
  {
    title: 'Facebook',
    caption: '@QuasarFramework',
    icon: 'public',
    link: 'https://facebook.quasar.dev'
  },
  {
    title: 'Quasar Awesome',
    caption: 'Community Quasar projects',
    icon: 'favorite',
    link: 'https://awesome.quasar.dev'
  }
]

const leftDrawerOpen = ref(false)
const socailIcon = [
  {
    img: 'icons/facebook.svg',
    link: '/'
  },
  {
    img: 'icons/instagram.svg',
    link: '/'

  },
  {
    img: 'icons/linkedIn.svg',
    link: '/'

  },
]
const mobileTabs = [
  {
    label: 'Home',
    name: 'home',
    icon: 'img:icons/home.svg',
    to: '/'
  },
  {
    label: 'Search',
    name: 'search',
    icon: 'img:icons/search.svg',
    to: ''
  },
  {

    name: 'shop',
    icon: 'img:icons/shop.svg',
    to: ''
  },
  {
    label: 'Cart',
    name: 'cart',
    icon: 'img:icons/cart.svg',
    to: ''
  },
  {
    label: 'Profile',
    name: 'profile',
    icon: 'img:icons/user.svg',
    to: ''
  }
]
const tabs = [
  {
    label: 'Mobile Phones',
    to: '/'
  },
  {
    label: 'Cars',
    to: ''
  },
  {
    label: 'Motorcycles',
    to: ''
  },
  {
    label: 'Homes',
    to: ''
  },
  {
    label: 'Electronics',
    to: ''
  },
  {
    label: 'Tablets',
    to: ''
  },
  {
    label: 'Land & Plots',
    to: ''
  },
]
const stringOptions = [
  'Mingora, Swat KPK', 'Google', 'Facebook', 'Twitter', 'Apple', 'Oracle'
]
const options = ref(stringOptions)
const model = ref('Mingora, Swat KPK')
const filterFn = (val, update) => {
  if (val === '') {
    update(() => {
      options.value = stringOptions

      // here you have access to "ref" which
      // is the Vue reference of the QSelect
    })
    return
  }

  update(() => {
    const needle = val.toLowerCase()
    options.value = stringOptions.filter(v => v.toLowerCase().indexOf(needle) > -1)
  })
}

const toggleLeftDrawer = () => {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
<style scoped>
.radius-22 {
  border-radius: 22.5px 22.5px;
}

:deep(.q-field__control) {
  height: 46px !important;
  display: flex !important;
  align-items: center !important;
}

:deep(.q-field--outlined .q-field__control) {
  padding-right: 5px;
  padding-left: 18px;
}

a {
  text-decoration: dashed;
}

.link-hover a :hover {
  color: #9DE725;
}

:deep(.q-tab__label) {
  font-size: 20px;
  font-weight: 500;
}

:deep(.select .ellipsis) {
  color: white;
}

:deep(.footer .q-tab__label) {
  font-size: 14px;
  font-weight: 400;
  font-family: "Mona sans" !important;
}
.btn-shadow {
  box-shadow: 0px 4px 12px 0px #9DE7254D;
}
</style>
