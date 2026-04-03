<script setup lang="ts">
import githubDark from '@shikijs/themes/github-dark'
import { parse } from 'comark'
import highlight from 'comark/plugins/highlight'

const props = defineProps<{
  url: string
}>()

// TODO: Fetch external API for markdown using nuxt-open-fetch
//       const { data } = await useApi(props.url as any)
const data = computed(() => `
# Comark in a Server Component

~~~javascript
function greet(name) {
  return \`Hello, \${name}!\` + \`${props.url}\`
}
~~~
`)

const plugins = [
  highlight(),
]

const tree = await parse(data.value.toString(), { plugins })
</script>

<template>
  <div>
    Tree: {{ tree }}
    ----
    <ComarkRenderer nuxt-client v-if="tree" :tree="tree" />
  </div>
</template>
