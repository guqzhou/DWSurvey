<template>
  <dw-qu-orderby-options v-model="survey" :index="index"></dw-qu-orderby-options>
</template>

<script>

import DwQuOrderbyOptions from './components/DwQuOrderbyOptions'

export default {
  name: 'DwDesignQuOderby',
  components: {DwQuOrderbyOptions},
  model: {
    prop: 'survey',
    event: 'update-survey'
  },
  props: {
    index: {type: Number, default: 0},
    survey: {type: Object, default: () => {}}
  }
}
</script>
