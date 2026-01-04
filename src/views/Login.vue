<template>
  <div id="loginPage" :style="{height: pageH, backgroundImage: pageBackgroundImage}">
    <div class="loginFormContent" :class="{'shake': isShake}">
      <div class="login-title-section">
        <div v-if="surveyStyle.anLoginTitle === null">
          <h2 class="login-title">欢迎登录</h2>
        </div>
        <div v-else>
          <h2 class="login-title">{{ surveyStyle.anLoginTitle }}</h2>
          <div class="login-subtitle">
            <span v-if="surveyStyle.anLoginTitleNote === null">请登录再作答此问卷</span>
            <span v-else>{{ surveyStyle.anLoginTitleNote }}</span>
          </div>
        </div>
      </div>
      <div class="dw-tabs-login">
        <dw-login-pwd @login="login" @error="handleLoginError"></dw-login-pwd>
      </div>
    </div>
  </div>
</template>
<script>

import DwAuthorized from '../utils/dw-authorized'
import {msgError} from '../utils/dw-msg'
import {answerLoginSurveyInfo, dwLogin} from '../api/dw-login'
import DwLoginPwd from '../components/common/dw-login/dwLoginPwd'
import {getBrowser} from '../utils/dw-common'

export default {
  name: 'Login',
  components: {DwLoginPwd},
  data () {
    return {
      tabType: 'pwd',
      loading: false,
      surveyName: '',
      pageH: '100%',
      pageBackgroundImage: '',
      surveyStyle: {
        surveyId: null,
        anLoginTitle: null,
        anLoginTitleNote: null,
        anLoginBgImg: null
      },
      // surveyName: '',
      // tabType: 'wx',
      loginProp: {
        loginWx: true,
        loginPhone: true,
        loginPwd: true,
        register: true
      },
      isShake: false
    }
  },
  mounted () {
    this.load()
  },
  methods: {
    handleLoginError () {
      this.isShake = true
      setTimeout(() => {
        this.isShake = false
      }, 820)
    },
    load () {
      const query = this.$route.query
      if (query.hasOwnProperty('sid')) {
        answerLoginSurveyInfo(query.sid).then((response) => {
          console.debug('answerLoginSurveyInfo', response)
          const httpResult = response.data
          if (httpResult.resultCode === 200) {
            const resultData = httpResult.data
            if (resultData.hasOwnProperty('surveyStyle')) {
              const surveyStyle = httpResult.data.surveyStyle
              if (surveyStyle!==null) {
                this.surveyStyle = surveyStyle
                const anLoginBgImg = this.surveyStyle.anLoginBgImg
                if (anLoginBgImg !== null && anLoginBgImg !== '') {
                  this.pageBackgroundImage = `url(${process.env.DW_RESOURCE_URL}${anLoginBgImg})`
                }
              }
            } else {
              this.surveyStyle.anLoginTitle = httpResult.data.surveyNameText
            }
          }
        })
      }
      const browser = getBrowser()
      console.debug('browser', browser)
    },
    handleClick (tab, event) {
    },
    login (params) {
      const query = this.$route.query
      const {type} = params
      dwLogin(params).then((response) => {
        const resultData = response.data
        console.log('resultData', resultData)
        if (resultData.status === 'ok') {
          DwAuthorized.setAuthority(resultData.currentAuthority)
          DwAuthorized.setToken(resultData.token)
          if (resultData !== null && resultData.hasOwnProperty('httpResult')) {
            const httpResult = resultData.httpResult
            if (httpResult !== null && httpResult.hasOwnProperty('data')) {
              if (httpResult.data !== null) {
                DwAuthorized.setUserName(httpResult.data.loginName)
                DwAuthorized.setLoginCount(httpResult.data.loginCount)
              }
            }
          }
          if (query.hasOwnProperty('sid')) {
            this.$router.push(`/diaowen/${query.sid}`)
          } else {
            this.$router.push('/')
          }
        } else {
          this.handleLoginError()
          if (type !== 'weixin') {
            if (resultData.hasOwnProperty('httpResult') && resultData.httpResult!=null && resultData.httpResult.hasOwnProperty('resultMsg')) {
              const resultMsg = resultData.httpResult.resultMsg
              if (resultMsg === 'ExcessiveAttemptsException') {
                msgError('密码错误超过限定次数，请联系管理员')
              } else if (resultMsg === 'IncorrectCredentialsException' || resultMsg === 'AuthenticationException' || resultMsg==='') {
                msgError('用户名或密码错误或被禁用，请确认')
              } else {
                msgError(resultMsg)
              }
            } else {
              msgError('登录失败，请确认！')
            }
          }
        }
      }).catch(() => {
        this.handleLoginError()
      })
    }
  }
}
</script>

<style scoped>
#loginPage{
  /*background-image: url("/survey/images/style-model/login_bg/1.jpg");*/
  -moz-background-size: cover;
  background-size: cover;
  background-repeat: no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
}

.loginFormContent {
  width: 280px;
  padding: 40px;
  background: rgba(255, 255, 255, 0);
  backdrop-filter: blur(3px);
  -webkit-backdrop-filter: blur(3px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.05);
  animation: fadeInUp 0.6s ease-out;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.loginFormContent.shake {
  animation: shake 0.82s cubic-bezier(.36,.07,.19,.97) both;
}

.loginFormContent:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes shake {
  10%, 90% {
    transform: translate3d(-1px, 0, 0);
  }
  20%, 80% {
    transform: translate3d(2px, 0, 0);
  }
  30%, 50%, 70% {
    transform: translate3d(-4px, 0, 0);
  }
  40%, 60% {
    transform: translate3d(4px, 0, 0);
  }
}

.login-title-section {
  text-align: center;
  margin-bottom: 30px;
}

.login-title {
  font-size: 28px;
  font-weight: 600;
  background: linear-gradient(135deg, #ffffff 0%, #f0f0f0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin: 0 0 10px 0;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.login-subtitle {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.9);
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
}

.dw-tabs-login {
  padding: 0;
}

.dw-tabs-login /deep/ .el-tabs__header {
  margin: 0 0 20px 0;
}

.dw-tabs-login /deep/ .el-tabs__nav-wrap .el-tabs__nav-scroll{
  width: 100%;
  display: flex;
  justify-content: space-around;
}

.dw-tabs-login /deep/ .el-tabs__item {
  color: rgba(255, 255, 255, 0.7);
  font-weight: 500;
}

.dw-tabs-login /deep/ .el-tabs__item.is-active {
  color: #ffffff;
}

.dw-tabs-login /deep/ .el-tabs__active-bar {
  background-color: #ffffff;
}

/* Responsive design */
@media (max-width: 576px) {
  .loginFormContent {
    width: 90%;
    padding: 30px 20px;
  }

  .login-title {
    font-size: 24px;
  }
}
</style>
