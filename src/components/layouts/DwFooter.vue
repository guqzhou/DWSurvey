<template>
  <div class="dw-footer-main">
    <div class="footer-content">
      <span class="footer-text" v-if="showBranding">
        Power by <a href="http://www.diaowen.net" target="_blank">diaowen.net</a>
      </span>
    </div>
  </div>
</template>
<script>

import {dwFooterUtils} from '../dw-survey-comp/dw-utils/dw-common/dw-footer-util'

export default {
  name: 'DwFooter',
  props: {
    showBranding: {
      type: Boolean,
      default: false
    }
  },
  data () {
    return {
      footerInfo: {
        siteName: '问卷调查管理系统',
        siteUrl: 'http://www.diaowen.net',
        siteIcp: '京ICP备13050030号-3',
        siteMail: 'service@diaowen.net',
        sitePhone: '18888888888',
        versionInfo: 'DWSurvey OSS V5.0 Vue',
        versionNumber: 'OSS V5.0',
        versionBuilt: '20211128',
        years: '2012-2021',
        layoutType: 'tb'
      }
    }
  },
  mounted () {
    this.queryDWSurveyFooter()
  },
  methods: {
    queryDWSurveyFooter () {
      dwFooterUtils.getDwFooterInfoAuto((footerInfo) => {
        this.footerInfo = footerInfo
      })
    }
  }
}
</script>

<style scoped>
.dw-footer-main{
  width: 100%;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
}

.footer-content {
  text-align: center;
}

.footer-text {
  font-size: 12px;
  color: #606266;
  line-height: 30px;
}

.dw-footer-main a{
  text-decoration: none;
  color: #606266;
  transition: color 0.3s ease;
}

.dw-footer-main a:hover {
  color: #409eff;
}
</style>
