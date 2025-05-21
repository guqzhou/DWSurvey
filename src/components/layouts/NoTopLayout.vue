<template>
  <!--    <img src="./assets/logo.png">-->
  <!--    <router-view/>-->
  <div id="dw-no-top-layout">
    <el-container style="padding: 0px;">
      <el-container style="z-index: 1;">
        <el-container>
          <el-main style="padding:0px;">
            <router-view></router-view>
          </el-main>
          <!--          <el-footer><dw-footer></dw-footer></el-footer>-->
        </el-container>
      </el-container>
    </el-container>
  </div>
</template>

<script>

export default {
  name: 'NoTopLayout',
  components: {},
  data () {
    return {
      currentHeader: 'dw-header'
    }
  },
  mounted () {

  },
  methods: {

  }
}
</script>
