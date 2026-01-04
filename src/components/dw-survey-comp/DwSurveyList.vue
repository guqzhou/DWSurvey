<template>
  <div>
    <el-row>
      <el-col :span="24">
        <div class="dw-table-form">
          <el-form :inline="true" :model="formInline" class="dw-form-inline" size="medium">
            <el-form-item label="问卷标题">
              <el-input v-model="formInline.surveyName" placeholder="请输入查询的问卷标题" clearable></el-input>
            </el-form-item>
            <el-form-item label="问卷状态" style="margin-left: 40px;">
              <el-select v-model="formInline.surveyState" placeholder="请选择问卷状态" clearable>
                <el-option label="设计中" value="0"></el-option>
                <el-option label="收集中" value="1"></el-option>
                <el-option label="收集结束" value="2"></el-option>
              </el-select>
            </el-form-item>
            <el-form-item style="margin-left: 40px;">
              <el-button @click="onReset">重置</el-button>
              <el-button type="primary" @click="onSubmit">查询</el-button>
            </el-form-item>
          </el-form>
        </div>
        <div class="dw-table">
          <div class="dw-table-title">
            <el-row :span="24" type="flex" justify="space-between" align="middle">
              <el-col :span="4"><h3>我的问卷</h3></el-col>
              <el-col :span="20" style="text-align: right;">
                <el-button type="primary" size="medium" @click="createSurveyBtn">新建问卷</el-button>
              </el-col>
            </el-row>
          </div>
          <div v-loading="loading">
            <el-row v-if="tableData.length > 0" :gutter="20">
              <el-col v-for="(item, index) in tableData" :key="index" :xs="24" :sm="12" :md="8" :lg="6" :xl="4" style="margin-bottom: 20px;">
                <el-card class="box-card survey-card" shadow="hover" :body-style="{ padding: '0px' }">
                  <div class="survey-card-header">
                    <div style="font-size: 14px;">
                      状态：
                      <el-tag v-if="item.surveyState === 0" size="mini">设计中</el-tag>
                      <el-tag v-else-if="item.surveyState === 1" size="mini" type="success">收集中</el-tag>
                      <el-tag v-else-if="item.surveyState === 2" size="mini" type="info">收集结束</el-tag>
                      <el-tag v-else size="mini" disable-transitions style="margin-left: 10px">未知</el-tag>
                    </div>
                    <div class="survey-opt">
                      <el-dropdown trigger="click" @command="handleCommandOpt($event, item, index)">
                        <span class="el-dropdown-link">
                          <i class="el-icon-more"></i>
                        </span>
                        <el-dropdown-menu slot="dropdown">
                          <el-dropdown-item command="edit" icon="el-icon-edit">设计问卷</el-dropdown-item>
                          <el-dropdown-item command="publish" icon="el-icon-video-play">发布/停止</el-dropdown-item>
                          <el-dropdown-item command="preview" icon="el-icon-view">预览问卷</el-dropdown-item>
                          <el-dropdown-item command="copy" icon="el-icon-document-copy">复制问卷</el-dropdown-item>
                          <el-dropdown-item command="delete" icon="el-icon-delete" divided style="color: #F56C6C;">删除问卷</el-dropdown-item>
                        </el-dropdown-menu>
                      </el-dropdown>
                    </div>
                  </div>
                  <div class="survey-content">
                    <h3 class="survey-title" @click="handlePush(`/v6/diaowen/dw-design/survey/${item.id}`)">{{ item.surveyName }}</h3>
                    <div class="survey-meta">
                      <div class="meta-item">
                        <span class="label">答卷数</span>
                        <span class="value">{{ item.answerNum!=null ? item.answerNum:0 }}</span>
                      </div>
                      <div class="meta-item">
                        <span class="label">创建时间</span>
                        <span class="value">{{ item.createDate ? item.createDate.split(' ')[0] : '' }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="survey-footer">
                    <el-button-group class="survey-btn-group">
                      <el-button size="small" icon="el-icon-edit" @click="handlePush(`/v6/diaowen/dw-design/survey/${item.id}`)">设计</el-button>
                      <el-button size="small" icon="el-icon-s-data" @click="handlePush(`${prevPath}/survey/d/data/${item.id}`)">数据</el-button>
                      <el-button size="small" icon="el-icon-share" @click="handlePush(`${prevPath}/survey/c/url/${item.id}`)">分享</el-button>
                    </el-button-group>
                  </div>
                </el-card>
              </el-col>
            </el-row>
            <el-empty v-else description="暂无问卷数据"></el-empty>
          </div>
          <div class="dw-pagination">
            <el-pagination
              :page-size="pageSize"
              :current-page="currentPage"
              :total="total"
              background
              layout="prev, pager, next"
              @current-change="handleCurrentChange"
            >
            </el-pagination>
          </div>
        </div>
      </el-col>
    </el-row>

    <div>
      <el-dialog :title="dialogTitle" :visible.sync="dialogFormVisible" append-to-body width="40%">
        <el-form :model="form" label-position="top">
          <el-form-item :label-width="formLabelWidth" label="问卷标题">
            <el-input v-model="form.name" autocomplete="off" placeholder="请输入问卷标题"></el-input>
          </el-form-item>
        </el-form>
        <div slot="footer" class="dialog-footer">
          <el-button @click="dialogFormVisible = false">取 消</el-button>
          <el-button type="primary" @click="handleDialogConfirm">确 定</el-button>
        </div>
      </el-dialog>
      <DwSurveyDialog ref="dwSurveyDialog"></DwSurveyDialog>
    </div>

  </div>
</template>

<script>

import {dwSurveyCreate, dwSurveyList} from '@/api/dw-survey'
import {dwSurveyCopy, dwSurveyDelete} from '../../api/dw-survey'
import DwSurveyDialog from './dw-data-comp/dw-answer-data-comp/components/DwSurveyDialog.vue'
import DwAuthorized from '../../utils/dw-authorized'

export default {
  name: 'DwSurveyList',
  components: {DwSurveyDialog},
  data () {
    return {
      tableData: [],
      pageSize: 10,
      currentPage: 1,
      total: 0,
      dialogTitle: '创建问卷',
      formInline: {
        surveyName: null,
        surveyState: null
      },
      dialogFormVisible: false,
      form: {
        name: '',
        id: null,
        surveyType: 'survey'
      },
      formLabelWidth: '120px',
      prevPath: '/v6/dw',
      loading: false
    }
  },
  mounted () {
    this.queryList(1)
    const routePath = this.$route.path
    if (routePath.indexOf('/v6/lr') >= 0) {
      this.prevPath = '/v6/lr/dw'
    }
    const loginCount = DwAuthorized.getLoginCount()
    if (loginCount!==undefined && loginCount<=1) {
      this.$refs.dwSurveyDialog.openDialog()
      DwAuthorized.setLoginCount(2)
    }
  },
  methods: {
    handleCommand (command) {
      this.form.id=null
      this.form.name=null
      this.form.surveyType = command
      this.dialogTitle = '创建问卷'
      this.dialogFormVisible = true
    },
    buttonClickA (href) {
      window.location.href = href
    },
    handlePush: function (to) {
      this.$router.push(to)
    },
    handleCopy (index, row) {
      console.log(index, row)
      this.form.id = row.id
      if (row.surveyNameText !== undefined && row.surveyNameText !== null) {
        this.form.name = `${row.surveyNameText}`
      } else {
        this.form.name = `复制问卷标题`
      }
      this.dialogFormVisible = true
      this.dialogTitle = '复制问卷'
    },
    handleDelete (index, row) {
      this.$msgbox.confirm('确认删除此问卷吗？', '删除警告', {type: 'warning', confirmButtonText: '确认删除'}).then(() => {
        const data = {id: [row.id]}
        dwSurveyDelete(data).then((response) => {
          console.log(response)
          const httpResult = response.data
          if (httpResult.resultCode === 200) {
            this.$message.success('删除成功，即将刷新数据。')
            this.queryList(1)
          } else {
            this.$message.error('删除问卷失败')
          }
        })
      }).catch(() => {})
    },
    onReset () {
      this.formInline = {surveyName: null, surveyState: null}
      this.queryList(1)
    },
    onSubmit () {
      console.log('submit!')
      this.queryList(1)
    },
    handleCommandOpt (command, row, index) {
      if (command === 'edit') {
        this.handlePush(`/v6/diaowen/dw-design/survey/${row.id}`)
      } else if (command === 'preview') {
        this.handlePush(`/v6/diaowen/dw-preview-style/survey/${row.id}`)
      } else if (command === 'copy') {
        this.handleCopy(index, row)
      } else if (command === 'delete') {
        this.handleDelete(index, row)
      } else if (command === 'publish') {
        this.handlePush(`${this.prevPath}/survey/c/url/${row.id}`)
      }
    },
    handleCurrentChange (val) {
      this.queryList(val)
    },
    queryList (pageNo) {
      const {surveyName, surveyState} = this.formInline
      this.loading = true
      dwSurveyList(this.pageSize, pageNo, surveyName, surveyState).then((response) => {
        const resultData = response.data.data
        this.tableData = resultData
        this.total = response.data.total
        this.currentPage = response.data.current
        this.pageSize = response.data.pageSize
        this.loading = false
      }).catch(() => {
        this.loading = false
      })
    },
    handleDialogConfirm () {
      if (!this.form.name || this.form.name.trim() === '') {
        this.$message.warning('请输入问卷标题')
        return
      }
      if (this.form.id === null) {
        this.createSurvey()
      } else {
        this.copySurvey(this.form.id)
      }
    },
    createSurvey () {
      const data = {surveyName: this.form.name, surveyType: this.form.surveyType}
      dwSurveyCreate(data).then((response) => {
        const httpResult = response.data
        const resultData = httpResult.data
        if (httpResult.resultCode === 200) {
          this.dialogFormVisible = false
          this.$confirm('问卷创建成功，点击“继续编辑问卷”进入问卷编辑。', '系统提示', {confirmButtonText: '继续编辑问卷'}).then(({value}) => {
            // window.location.href=`/static/diaowen/design.html?surveyId=${resultData.id}`
            this.$router.push(`/v6/diaowen/dw-design/survey/${resultData.id}`)
          }).catch(() => {
            this.queryList(1)
          })
        } else {
          this.$message.error('创建问卷失败')
        }
      })
    },
    copySurvey (surveyId) {
      dwSurveyCopy(surveyId, this.form.name).then((response) => {
        const httpResult = response.data
        const resultData = httpResult.data
        if (httpResult.resultCode === 200) {
          this.dialogFormVisible = false
          this.$confirm('问卷复制成功，点击“继续编辑问卷”进入问卷编辑。', '系统提示', {confirmButtonText: '继续编辑问卷'}).then(({value}) => {
            // window.location.href=`/static/diaowen/design.html?surveyId=${resultData.id}`
            this.$router.push(`/v6/diaowen/dw-design/survey/${resultData.id}`)
          }).catch(() => {
            this.queryList(1)
          })
        } else {
          this.$message.error('问卷复制失败')
        }
      })
    },
    createSurveyBtn () {
      this.form.id=null
      this.form.name=null
      this.dialogTitle = '创建问卷'
      this.dialogFormVisible = true
    }
  }
}
</script>
<style scoped>
.dw-table-form{
  background-color: white;
  padding: 20px 20px 0 20px;
}
.dw-table{
  background: white;
  padding: 20px;
}
.dw-table .dw-table-title{
  padding-bottom: 20px;
  /*border-bottom: 1px solid #f3f3f3;*/
}
.dw-table .dw-table-title h3{
  padding: 0px;
  margin: 0px;
}
.el-form-item{
  margin-bottom: 0px;
}
.dw-pagination{
  padding-top: 20px;
  text-align: right;
}

.survey-card {
  transition: all 0.3s;
  border: 1px solid #e8e8e8;
}
.survey-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 2px 12px 0 rgba(0,0,0,.1);
}
.survey-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 15px 0 15px;
}
.survey-status .el-tag {
  border-radius: 2px;
}
.survey-opt .el-dropdown-link {
  cursor: pointer;
  color: #909399;
  font-size: 16px;
}
.survey-opt .el-dropdown-link:hover {
  color: var(--dw-primary-theme-color);
}
.survey-content {
  padding: 10px 15px 15px 15px;
  cursor: pointer;
}
.survey-title {
  margin: 10px 0;
  font-size: 16px;
  color: #303133;
  font-weight: 500;
  line-height: 1.4;
  height: 44px;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}
.survey-title:hover {
  color: var(--dw-primary-theme-color);
}
.survey-meta {
  display: flex;
  justify-content: space-between;
  color: #909399;
  font-size: 12px;
  margin-top: 15px;
}
.meta-item {
  display: flex;
  flex-direction: column;
}
.meta-item .label {
  margin-bottom: 4px;
}
.meta-item .value {
  color: #606266;
  font-weight: 500;
}
.survey-footer {
  border-top: 1px solid #f2f6fc;
  background-color: #f9fafc;
}
.survey-btn-group {
  width: 100%;
  display: flex;
}
.survey-btn-group .el-button {
  flex: 1;
  border: none;
  background: transparent;
  border-radius: 0;
  color: #606266;
  padding: 12px 0;
}
.survey-btn-group .el-button:not(:last-child) {
  border-right: 1px solid #ebeef5;
}
.survey-btn-group .el-button:hover {
  color: var(--dw-primary-theme-color);
  background-color: #ecf5ff;
}

</style>
