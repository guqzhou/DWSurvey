<template>
  <div id="dw-layout" style="height: 100vh; overflow: hidden;" class="dw-layout-body">
    <el-container style="height: 100vh; overflow: hidden;">
      <el-header height="60" style="padding: 0px; background: transparent;">
        <dw-header-login></dw-header-login>
      </el-header>
      <el-container style="height: calc(100vh - 90px); overflow: hidden;">
        <el-main style="padding: 0; overflow: hidden;">
          <router-view></router-view>
        </el-main>
      </el-container>
      <el-footer height="30" class="dw-footer-container"><dw-footer :show-branding="true"></dw-footer></el-footer>
    </el-container>
  </div>
</template>
<script>

import DwHeaderLogin from '@/components/layouts/DwHeaderLogin.vue'
import DwFooter from '@/components/layouts/DwFooter.vue'

export default {
  name: 'LoginLayout',
  components: {
    'dw-header-login': DwHeaderLogin,
    'dw-footer': DwFooter
  },
  data () {
    return {
      currentHeader: 'dw-header',
      pageH: '600px'
    }
  },
  mounted () {
    this.loginStatus()
    this.pageH = `${window.innerHeight}px`
  },
  methods: {
    loginStatus () {
      const fullPath = this.$route.fullPath
      if (fullPath.indexOf('login') >= 0) {
        this.currentHeader = 'dw-header-login'
      } else {
        this.currentHeader = 'dw-header'
      }
    }
  }
}
</script>
<style scoped>
.dw-footer-container{
  bottom: 0px;
  width: 100%;
  text-align: center;
  background: transparent;
  padding-top: 5px;
  padding-bottom: 5px;
}
.dw-layout-body{
  background-image: url("/static/diaowen/images/style-model/login_bg/1.jpg");
  -moz-background-size: cover;
  background-size: cover;
  background-repeat: no-repeat;
}
</style>
