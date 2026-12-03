<script setup lang="ts">
// The newest news post, as one quiet line under the home page's headline: the release it is about
// and its headline, linked to the post. A post is about a minor release, and patch releases get no
// post, so the line names the release without its patch number: "Ant 0.5" stays true after 0.5.1.
import { withBase } from "vitepress";
import { data as posts } from "./news.data";

const [latest] = posts;
const release = latest?.version?.split(".").slice(0, 2).join(".");
</script>

<template>
  <p v-if="latest" class="latest">
    <a :href="withBase(latest.url)"
      ><template v-if="release">Ant {{ release }} · </template>{{ latest.title }}</a
    >
  </p>
</template>
