<script>
import MarkdownIt from 'markdown-it'

const markdown = new MarkdownIt({ html: false, breaks: true }).disable('image')
const validateLink = markdown.validateLink.bind(markdown)
markdown.validateLink = url => /^https?:\/\//i.test(url) && validateLink(url)
</script>

<script setup>
import { computed } from 'vue'

const props = defineProps({ text: { type: String, required: true } })
const html = computed(() => markdown.render(props.text))
</script>

<template>
  <div class="agent-markdown" v-html="html"></div>
</template>

<style scoped>
.agent-markdown {
  white-space: normal;
  line-height: 1.5;
}

.agent-markdown :deep(p),
.agent-markdown :deep(ul),
.agent-markdown :deep(ol),
.agent-markdown :deep(blockquote),
.agent-markdown :deep(pre),
.agent-markdown :deep(table),
.agent-markdown :deep(hr),
.agent-markdown :deep(:is(h1, h2, h3, h4, h5, h6)) {
  margin: 0 0 0.65em;
}

.agent-markdown :deep(> :last-child) { margin-bottom: 0; }
.agent-markdown :deep(:is(h1, h2, h3, h4, h5, h6)) { font-size: 1em; }
.agent-markdown :deep(:is(h1, h2)) { font-size: 1.15em; }
.agent-markdown :deep(:is(ul, ol)) { padding-inline-start: 1.5em; }
.agent-markdown :deep(blockquote) {
  padding-inline-start: 0.75em;
  border-inline-start: 3px solid var(--line);
}
.agent-markdown :deep(blockquote > :last-child) { margin-bottom: 0; }
.agent-markdown :deep(a) {
  color: var(--theme-dark);
  text-decoration: underline;
}
.agent-markdown :deep(pre),
.agent-markdown :deep(:not(pre) > code) {
  border-radius: 4px;
  background: var(--bubble);
}
.agent-markdown :deep(:not(pre) > code) { padding: 0.1em 0.25em; }
.agent-markdown :deep(pre) {
  padding: 0.65em;
  overflow-x: auto;
  white-space: pre;
  overflow-wrap: normal;
}
.agent-markdown :deep(table) {
  display: block;
  width: max-content;
  max-width: 100%;
  overflow-x: auto;
  border-collapse: collapse;
  overflow-wrap: normal;
}
.agent-markdown :deep(:is(th, td)) {
  padding: 0.25em 0.5em;
  border: 1px solid var(--line);
}
</style>
