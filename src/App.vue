<script setup>
import { ref } from 'vue'
import LandingPage from './components/LandingPage.vue'
import AuthPage from './components/AuthPage.vue'
import CatalogPage from './components/CatalogPage.vue'
import BookingPage from './components/BookingPage.vue'
import AccountPage from './components/AccountPage.vue'
import FavoritesPage from './components/FavoritesPage.vue'
import SettingsPage from './components/SettingsPage.vue'
import NotificationsPage from './components/NotificationsPage.vue'
import EditProfilePage from './components/EditProfilePage.vue'
import ChangePasswordPage from './components/ChangePasswordPage.vue'
import DeleteAccountPage from './components/DeleteAccountPage.vue'

const currentPage = ref('landing')

const pages = {
  landing: LandingPage,
  auth: AuthPage,
  catalog: CatalogPage,
  booking: BookingPage,
  account: AccountPage,
  favorites: FavoritesPage,
  settings: SettingsPage,
  notifications: NotificationsPage,
  editProfile: EditProfilePage,
  changePassword: ChangePasswordPage,
  deleteAccount: DeleteAccountPage
}

function navigate(name) {
  currentPage.value = name
  window.scrollTo(0, 0)
}
</script>

<template>
  <component :is="pages[currentPage]" @navigate="navigate" />
</template>