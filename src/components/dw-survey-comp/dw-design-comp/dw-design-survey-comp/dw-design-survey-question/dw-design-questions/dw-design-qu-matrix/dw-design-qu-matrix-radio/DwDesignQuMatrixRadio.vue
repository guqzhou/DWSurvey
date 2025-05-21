<template>
  <div>
    <dw-qu-matrix-radio-options v-model="survey" :index="index"></dw-qu-matrix-radio-options>
  </div>
</template>

<script>
import DwQuMatrixRadioOptions from './components/DwQuMatrixRadioOptions.vue'

export default {
  name: 'DwDesignQuMatrixRadio',
  components: {DwQuMatrixRadioOptions},
  model: {
    prop: 'survey',
    event: 'update-survey'
  },
  props: {
    index: {type: Number, default: 0},
    survey: {type: Object, default: () => {}}
  },
  data () {
    return {
    }
  },
  methods: {
  }
}
</script>
