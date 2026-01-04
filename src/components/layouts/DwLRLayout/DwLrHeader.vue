<template>
  <div>
    <div>
      <el-row class="dw-lr-header">
        <el-col :span="24">
          <div class="dw-header-main">
            <el-row type="flex" justify="space-between" align="middle">
              <el-col :span="18">
                <div class="header-content-left">
                  <div class="logo">
                    <router-link :to="`${prevPath}/dw/survey`">
                      <h1>问卷调查管理系统</h1>
                    </router-link>
                  </div>
                  <!--                  <div><dw-lr-nav-menu></dw-lr-nav-menu></div>-->
                </div>
              </el-col>
              <el-col :span="6" style="text-align: right;padding-right: 10px;">
                <div class="dw-display-flex-right" style="gap: 20px;">
                  <div style="color: #c2a20c;padding-right: 20px;font-size: 14px;cursor: pointer;" @click="openSwitchLayoutDialog">
                    <i class="fa-solid fa-toggle-on"></i> 切换布局
                  </div>
                  <el-dropdown @command="handleCommand">
                    <span class="el-dropdown-link">
                      {{ userName }} <i class="el-icon-arrow-down el-icon--right"></i>
                    </span>
                    <el-dropdown-menu slot="dropdown">
                      <el-dropdown-item command="myAccount">我的账号</el-dropdown-item>
                      <el-dropdown-item command="updatePwd">修改密码</el-dropdown-item>
                      <el-dropdown-item command="logout">退出登录</el-dropdown-item>
                    </el-dropdown-menu>
                  </el-dropdown>

                </div>
              </el-col>
            </el-row>
          </div>
        </el-col>
      </el-row>
      <switch-layout-dialog ref="switchLayoutDialog"></switch-layout-dialog>
    </div>
  </div>
</template>

<script>
import DwAuthorized from '@/utils/dw-authorized'
import {logout} from '@/api/dw-login'
import SwitchLayoutDialog from '../components/SwitchLayoutDialog.vue'

export default {
  name: 'DwLrHeader',
  components: {
    SwitchLayoutDialog
  },
  data () {
    return {
      userName: 'dwsurvey',
      prevPath: '/v6/lr'
    }
  },
  mounted () {
    this.userName = DwAuthorized.getUserName()
    const routePath = this.$route.path
    if (routePath.indexOf('/v6/lr') >= 0) {
      this.prevPath = '/v6/lr'
    }
  },
  methods: {
    handleCommand: function (command) {
      if (command === 'logout') {
        logout().then(() => {
          this.$router.push('/login')
        })
      } else if (command === 'myAccount') {
        this.$router.push(`${this.prevPath}/dw/user`)
      } else if (command === 'updatePwd') {
        this.$router.push(`${this.prevPath}/dw/user/pwd`)
      } else if (command === 'Gitee') {
        window.open('https://gitee.com/wkeyuan/DWSurvey?o=o1', '_blank')
      } else if (command === 'Github') {
        window.open('https://github.com/wkeyuan/DWSurvey?o=o1', '_blank')
      } else if (command === 'DWSurvey') {
        window.open('https://www.diaowen.net?s0=oss&v1=2501&e5=m01', '_blank')
      }
    },
    openSwitchLayoutDialog () {
      this.$refs.switchLayoutDialog.openDialog()
    }
  }
}
</script>

<style>
@font-face {
  font-family: 'AlimamaShuHeiTi-Bold';
  src: url('/static/fonts/AlimamaShuHeiTi-Bold.ttf');
  font-weight: normal;
  font-style: normal;
}
</style>
<style scoped>
.dw-lr-header{
  background-color: var(--dw-primary-bg-color);
}
.dw-header-main{
  padding: 0px;
}
.el-dropdown-link{
  color: white;
}
.m-logbg {
  position: absolute;
  z-index: 0;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.dw-header-main .header-content-left{
  display: flex;
  line-height: 60px;
}
.dw-header-main .header-content-left .logo{
  width: 210px;
  /*text-align: center;*/
  padding-left: 10px;
}
.dw-header-main .header-content-left .logo img{
  vertical-align: middle;
}
.dw-header-main .header-content-left .logo h1{
  display: inline-block;
  margin: 0 0 0 12px;
  color: #fff;
  font-weight: 400;
  font-size: 24px;
  vertical-align: top;
  font-family: 'AlimamaShuHeiTi-Bold', sans-serif;
}
.gitbtn{
  border-radius: 5px;
  font-size: 19px;
  padding: 5px 10px;
  cursor: pointer;
  color: white;
}
.gitbtn:hover{
  background: var(--dw-primary-bg-color-active);
}
</style>
