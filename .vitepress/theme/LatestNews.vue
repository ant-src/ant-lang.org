<script setup lang="ts">
// The newest news post, as one quiet line under the home page's headline: the release it is about
// and its headline, linked to the post.
import { withBase } from "vitepress";
import { data as posts } from "./news.data";

const [latest] = posts;
</script>

<template>
  <p v-if="latest" class="latest">
    <a :href="withBase(latest.url)"
      ><template v-if="latest.version">Ant {{ latest.version }} · </template>{{ latest.title }}</a
    >
  </p>
</template>
