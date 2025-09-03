<template>
  <section class="container mx-auto px-2 py-4">
    <h2 class="text-lg font-bold mb-4 text-gray-800 dark:text-white">My Profile</h2>
    <div v-if="user">
      <div class="mb-2">
        <span class="font-semibold">User ID:</span> {{ user._id }}
      </div>
      <div class="mb-2">
        <span class="font-semibold">Email:</span> {{ user.emails[0]?.address }}
      </div>
    </div>
    <div v-else class="text-gray-500">Not logged in.</div>
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { Meteor } from 'meteor/meteor';

const user = ref(Meteor.user());
let tracker = null;

onMounted(() => {
  if (typeof Tracker !== 'undefined' && Tracker && Tracker.autorun) {
    tracker = Tracker.autorun(() => {
      user.value = Meteor.user();
    });
  }
});

onBeforeUnmount(() => {
  if (tracker) tracker.stop();
});
</script>

<style scoped>
/* ...existing code or add your styles here... */
</style>
