<template>
  <div>
    <el-form ref="ruleForm" :model="ruleForm" :rules="rules" status-icon label-position="top" label-width="100px" class="demo-ruleForm" @submit.native.prevent>
      <el-form-item label="用户名" prop="email">
        <el-input v-model="ruleForm.email" autocomplete="on" placeholder="请输入用户名"></el-input>
      </el-form-item>
      <el-form-item label="密码" prop="pass">
        <el-input v-model="ruleForm.pass" type="password" autocomplete="off" show-password placeholder="请输入密码"></el-input>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" native-type="submit" style="width: 100%;" @click="submitForm">登录</el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script>

import DwJsencrypt from '../../../utils/dw-jsencrypt'

export default {
  name: 'DwLoginPwd',
  data () {
    return {
      ruleForm: {
        email: '',
        pass: ''
      },
      rules: {
        email: [
          {required: true, message: '请输入登录账号', trigger: 'blur'}
          // {type: 'email', message: '请输入正确的邮箱地址', trigger: ['blur', 'change']}
        ],
        pass: [
          {required: true, message: '请输入账号密码', trigger: 'blur'},
          {min: 6, max: 18, message: '长度在 6 到 18 个字符', trigger: 'blur'}
        ]
      }
    }
  },
  mounted () {

  },
  methods: {
    handleSubmit () {
      const passcode = DwJsencrypt.dwGetCode(this.ruleForm.pass+'')
      this.$emit('login', {type: 'account', userName: this.ruleForm.email, password: passcode})
    },
    submitForm () {
      // 进行登录验证
      this.$refs.ruleForm.validate((valid) => {
        if (valid) {
          this.handleSubmit()
        } else {
          console.log('error submit!!')
          this.$emit('error')
          return false
        }
      })
    },
    resetForm (formName) {
      this.$refs[formName].resetFields()
    }

  }
}
</script>

<style scoped>
/* Glassmorphism Input Styles */
::v-deep .el-form-item {
  margin-bottom: 25px; /* Increased spacing between form items */
}

::v-deep .el-form-item__label {
  color: #ffffff;
  padding-bottom: 8px; /* Slightly more space between label and input */
  font-weight: 500;
  line-height: 1.5;
}

::v-deep .el-input__inner {
  background: rgba(0, 0, 0, 0.6) !important;
  border: 1px solid rgba(255, 255, 255, 0.15) !important;
  color: #fff !important;
  border-radius: 4px;
  height: 42px;
}

::v-deep .el-input__inner:focus {
  border-color: rgba(255, 255, 255, 0.5) !important;
  background: rgba(255, 255, 255, 0.1) !important;
  box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.05);
}

::v-deep .el-input__inner::placeholder {
  color: rgba(255, 255, 255, 0.4);
}

/* Button Styling */
::v-deep .el-button--primary {
  width: 100%;
  height: 42px;
  background: linear-gradient(135deg, #409EFF 0%, #096dd9 100%);
  border: none;
  font-size: 16px;
  font-weight: 500;
  letter-spacing: 2px;
  border-radius: 4px;
  margin-top: 30px; /* More space above button */
  transition: all 0.3s ease;
}

::v-deep .el-button--primary:hover {
  background: linear-gradient(135deg, #66b1ff 0%, #409EFF 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 15px rgba(64, 158, 255, 0.4);
}

::v-deep .el-button--primary:active {
  transform: translateY(1px);
  box-shadow: none;
}
</style>

<style>
/* Non-scoped styles to override Element UI defaults */
.demo-ruleForm .el-form-item__label {
  color: #fff !important;
}

.demo-ruleForm .el-input__inner,
.demo-ruleForm input.el-input__inner {
  background: rgba(0, 0, 0, 0.6) !important;
  border: 1px solid rgba(255, 255, 255, 0.15) !important;
  color: #ffffff !important;
  -webkit-text-fill-color: #ffffff !important;
}

.demo-ruleForm .el-input__inner:focus,
.demo-ruleForm input.el-input__inner:focus {
  background: rgba(0, 0, 0, 0.8) !important;
  border-color: rgba(255, 255, 255, 0.5) !important;
}

/* Override autocomplete/autofill styles */
.demo-ruleForm .el-input__inner:-webkit-autofill,
.demo-ruleForm .el-input__inner:-webkit-autofill:hover,
.demo-ruleForm .el-input__inner:-webkit-autofill:focus,
.demo-ruleForm .el-input__inner:-webkit-autofill:active,
.demo-ruleForm input:-webkit-autofill,
.demo-ruleForm input:-webkit-autofill:hover,
.demo-ruleForm input:-webkit-autofill:focus,
.demo-ruleForm input:-webkit-autofill:active {
  -webkit-text-fill-color: #ffffff !important;
  -webkit-box-shadow: 0 0 0 1000px rgba(0, 0, 0, 0.6) inset !important;
  transition: background-color 5000s ease-in-out 0s;
  color: #ffffff !important;
}

.demo-ruleForm .el-button--primary {
  margin-top: 30px !important;
}
</style>
