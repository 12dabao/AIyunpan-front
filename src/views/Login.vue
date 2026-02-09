<template>
  <div class="login-body">
        <!-- 添加装饰元素 -->
    <div class="decoration"></div>
    <div class="decoration"></div>
    <div class="decoration"></div>
    
    <div class="login-container">
      <div class="left-panel">
        <img src="../assets/bg02.png" alt="login background" />
      </div>
      <div class="login-panel">
        <el-form class="login-register" :model="formData" :rules="rules" ref="formDataRef">
           <h2 class="welcome-text" v-if="opType == 1">欢迎使用</h2>
          <div class="login-title">飞云网盘</div>
          <p class="login-subtitle" v-if="opType == 1">登录您的账号</p>
          <p class="login-subtitle" v-if="opType == 0">创建您的账号</p>
          <p class="login-subtitle" v-if="opType == 2">重置您的密码</p>

          <!-- 输入框部分进行分组和间距优化 -->
          <div class="form-group">
            <el-form-item prop="email">
              <el-input
                size="large"
                clearable
                placeholder="请输入邮箱"
                v-model.trim="formData.email"
                maxLength="150"
              >
                <template #prefix>
                  <span class="iconfont icon-account"></span>
                </template>
              </el-input>
            </el-form-item>
            <!--登录密码-->
            <el-form-item prop="password" v-if="opType == 1">
              <el-input
                type="password"
                size="large"
                placeholder="请输入密码"
                v-model.trim="formData.password"
                show-password
              >
                <template #prefix>
                  <span class="iconfont icon-password"></span>
                </template>
              </el-input>
            </el-form-item>
            <!--注册-->
            <div v-if="opType == 0 || opType == 2">
              <el-form-item prop="emailCode">
                <div class="send-emali-panel">
                  <el-input
                    size="large"
                    placeholder="请输入邮箱验证码"
                    v-model.trim="formData.emailCode"
                  >
                    <template #prefix>
                      <span class="iconfont icon-checkcode"></span>
                    </template>
                  </el-input>
                  <el-button
                    class="send-mail-btn"
                    type="primary"
                    size="large"
                    @click="getEmailCode"
                    >获取验证码</el-button
                  >
                </div>
                <el-popover placement="left" :width="500" trigger="click">
                  <div>
                    <p>1、在垃圾箱中查找邮箱验证码</p>
                    <p>2、在邮箱中头像->设置->反垃圾->白名单->设置邮件地址白名单</p>
                    <p>
                      3、将邮箱【laoluo@wuhancoder.com】添加到白名单不知道怎么设置？
                    </p>
                  </div>
                  <template #reference>
                    <span class="a-link" :style="{ 'font-size': '14px' }"
                      >未收到邮箱验证码？</span
                    >
                  </template>
                </el-popover>
              </el-form-item>
              <el-form-item prop="nickName" v-if="opType == 0">
                <el-input
                  size="large"
                  clearable
                  placeholder="请输入昵称"
                  v-model.trim="formData.nickName"
                  maxLength="20"
                >
                  <template #prefix>
                    <span class="iconfont icon-account"></span>
                  </template>
                </el-input>
              </el-form-item>
              <el-form-item prop="registerPassword">
                <el-input
                  type="password"
                  size="large"
                  placeholder="请输入密码"
                  v-model.trim="formData.registerPassword"
                  show-password
                >
                  <template #prefix>
                    <span class="iconfont icon-password"></span>
                  </template>
                </el-input>
              </el-form-item>
              <el-form-item prop="reRegisterPassword">
                <el-input
                  type="password"
                  size="large"
                  placeholder="请再次输入密码"
                  v-model.trim="formData.reRegisterPassword"
                  show-password
                >
                  <template #prefix>
                    <span class="iconfont icon-password"></span>
                  </template>
                </el-input>
              </el-form-item>
            </div>
            <el-form-item prop="checkCode">
              <div class="check-code-panel">
                <el-input
                  size="large"
                  placeholder="请输入验证码"
                  v-model.trim="formData.checkCode"
                  @keyup.enter="doSubmit"
                >
                  <template #prefix>
                    <span class="iconfont icon-checkcode"></span>
                  </template>
                </el-input>
                <img
                  :src="checkCodeUrl"
                  class="check-code"
                  @click="changeCheckCode(0)"
                />
              </div>
            </el-form-item>
          </div>

          <!-- 底部操作区优化 -->
          <div class="bottom-actions">
            <div class="divider">
              <span>或</span>
            </div>
            
            <div class="social-login" v-if="opType == 1">
              <p class="social-title">使用第三方账号登录</p>
              <div class="social-icons">
                <img src="@/assets/qq.png" @click="qqLogin" class="social-icon" />
                <!-- 可以添加更多社交登录图标 -->
              </div>
            </div>

            <div class="additional-links">
              <template v-if="opType == 1">
                <a href="javascript:void(0)" class="a-link" @click="showPanel(2)">忘记密码</a>
                <span class="separator">|</span>
                <a href="javascript:void(0)" class="a-link" @click="showPanel(0)">注册账号</a>
              </template>
              <template v-if="opType == 0">
                <a href="javascript:void(0)" class="a-link" @click="showPanel(1)">已有账号？立即登录</a>
              </template>
              <template v-if="opType == 2">
                <a href="javascript:void(0)" class="a-link" @click="showPanel(1)">返回登录</a>
              </template>
            </div>
          </div>

          <el-form-item>
            <el-button type="primary" class="op-btn" @click="doSubmit" size="large">
              <span v-if="opType == 0">注册账号</span>
              <span v-if="opType == 1">立即登录</span>
              <span v-if="opType == 2">重置密码</span>
            </el-button>
          </el-form-item>
        </el-form>
      </div>
    </div>
    <!--发送邮箱验证码-->
    <Dialog
      :show="dialogConfig4SendMailCode.show"
      :title="dialogConfig4SendMailCode.title"
      :buttons="dialogConfig4SendMailCode.buttons"
      width="500px"
      :showCancel="false"
      @close="dialogConfig4SendMailCode.show = false"
    >
      <el-form
        :model="formData4SendMailCode"
        :rules="rules"
        ref="formData4SendMailCodeRef"
        label-width="80px"
        @submit.prevent
      >
        <el-form-item label="邮箱">
          {{ formData.email }}
        </el-form-item>
        <el-form-item label="验证码" prop="checkCode">
          <div class="check-code-panel">
            <el-input
              size="large"
              placeholder="请输入验证码"
              v-model.trim="formData4SendMailCode.checkCode"
            >
              <template #prefix>
                <span class="iconfont icon-checkcode"></span>
              </template>
            </el-input>
            <img
              :src="checkCodeUrl4SendMailCode"
              class="check-code"
              @click="changeCheckCode(1)"
            />
          </div>
        </el-form-item>
      </el-form>
    </Dialog>
  </div>
</template>

<script setup>
import { ref, reactive, getCurrentInstance, nextTick, onMounted } from "vue";
import { useRouter, useRoute } from "vue-router";
import md5 from "js-md5";

const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();
const api = {
  checkCode: "/api/checkCode",
  sendMailCode: "/sendEmailCode",
  register: "/register",
  login: "/login",
  resetPwd: "/resetPwd",
  qqlogin: "/qqlogin",
};

// 0:注册 1:登录 2:重置密码
const opType = ref(1);
const showPanel = (type) => {
  opType.value = type;
  resetForm();
};

onMounted(() => {
  showPanel(1);
});

const checkRePassword = (rule, value, callback) => {
  if (value !== formData.value.registerPassword) {
    callback(new Error(rule.message));
  } else {
    callback();
  }
};
const formData = ref({});
const formDataRef = ref();
const rules = {
  email: [
    { required: true, message: "请输入邮箱" },
    { validator: proxy.Verify.email, message: "请输入正确的邮箱" },
  ],
  password: [{ required: true, message: "请输入密码" }],
  emailCode: [{ required: true, message: "请输入邮箱验证码" }],
  nickName: [{ required: true, message: "请输入昵称" }],
  registerPassword: [
    { required: true, message: "请输入密码" },
    {
      validator: proxy.Verify.password,
      message: "密码只能是数字，字母，特殊字符 8-18位",
    },
  ],
  reRegisterPassword: [
    { required: true, message: "请再次输入密码" },
    {
      validator: checkRePassword,
      message: "两次输入的密码不一致",
    },
  ],
  checkCode: [{ required: true, message: "请输入图片验证码" }],
};
//验证码
const checkCodeUrl = ref();
const checkCodeUrl4SendMailCode = ref();
const changeCheckCode = (type) => {
  if (type == 0) {
    checkCodeUrl.value =
      api.checkCode + "?type=" + type + "&time=" + new Date().getTime();
  } else {
    checkCodeUrl4SendMailCode.value =
      api.checkCode + "?type=" + type + "&time=" + new Date().getTime();
  }
};

//发送邮箱验证码弹窗
const formData4SendMailCode = ref({});
const formData4SendMailCodeRef = ref();
const dialogConfig4SendMailCode = reactive({
  show: false,
  title: "发送邮箱验证码",
  buttons: [
    {
      type: "primary",
      text: "发送验证码",
      click: () => {
        sendEmailCode();
      },
    },
  ],
});
//获取邮箱验证码
const getEmailCode = () => {
  formDataRef.value.validateField("email", (valid) => {
    if (!valid) {
      return;
    }
    dialogConfig4SendMailCode.show = true;

    nextTick(() => {
      changeCheckCode(1);
      formData4SendMailCodeRef.value.resetFields();
      formData4SendMailCode.value = {
        email: formData.value.email,
      };
    });
  });
};
//发送邮件
const sendEmailCode = () => {
  formData4SendMailCodeRef.value.validate(async (valid) => {
    if (!valid) {
      return;
    }
    const params = Object.assign({}, formData4SendMailCode.value);
    params.type = opType.value == 0 ? 0 : 1;
    let result = await proxy.Request({
      url: api.sendMailCode,
      params: params,
      errorCallback: () => {
        changeCheckCode(1);
      },
    });
    if (!result) {
      return;
    }
    proxy.Message.success("验证码发送成功，请登录邮箱查看");
    dialogConfig4SendMailCode.show = false;
  });
};

//重置表单
const resetForm = () => {
  nextTick(() => {
    changeCheckCode(0);
    formDataRef.value.resetFields();
    formData.value = {};

    //登录
    if (opType.value == 1) {
      const cookieLoginInfo = proxy.VueCookies.get("loginInfo");
      if (cookieLoginInfo) {
        formData.value = cookieLoginInfo;
      }
    }
  });
};

// 登录、注册、重置密码  提交表单
const doSubmit = () => {
  formDataRef.value.validate(async (valid) => {
    if (!valid) {
      return;
    }
    let params = {};
    Object.assign(params, formData.value);
    //注册
    if (opType.value == 0 || opType.value == 2) {
      params.password = params.registerPassword;
      delete params.registerPassword;
      delete params.reRegisterPassword;
    }
    //登录
    if (opType.value == 1) {
      let cookieLoginInfo = proxy.VueCookies.get("loginInfo");
      let cookiePassword =
        cookieLoginInfo == null ? null : cookieLoginInfo.password;
      if (params.password !== cookiePassword) {
        params.password = md5(params.password);
      }
    }
    let url = null;
    if (opType.value == 0) {
      url = api.register;
    } else if (opType.value == 1) {
      url = api.login;
    } else if (opType.value == 2) {
      url = api.resetPwd;
    }
    let result = await proxy.Request({
      url: url,
      params: params,
      errorCallback: () => {
        changeCheckCode(0);
      },
    });
    if (!result) {
      return;
    }
    //注册返回
    if (opType.value == 0) {
      proxy.Message.success("注册成功,请登录");
      showPanel(1);
    } else if (opType.value == 1) {
      //登录
      if (params.rememberMe) {
        const loginInfo = {
          email: params.email,
          password: params.password,
          rememberMe: params.rememberMe,
        };
        proxy.VueCookies.set("loginInfo", loginInfo, "7d");
      } else {
        proxy.VueCookies.remove("loginInfo");
      }
      proxy.Message.success("登录成功");
      //存储cookie
      proxy.VueCookies.set("userInfo", result.data, 0);
      //重定向到原始页面
      const redirectUrl = route.query.redirectUrl || "/";
      router.push(redirectUrl);
    } else if (opType.value == 2) {
      //重置密码
      proxy.Message.success("重置密码成功,请登录");
      showPanel(1);
    }
  });
};

//QQ登录
const qqLogin = async () => {
  let result = await proxy.Request({
    url: api.qqlogin,
    params: {
      callbackUrl: route.query.redirectUrl || "",
    },
  });
  if (!result) {
    return;
  }
  proxy.VueCookies.remove("userInfo");
  document.location.href = result.data;
};
</script>

<style lang="scss" scoped>
.login-body {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  position: relative;
  overflow: hidden;  // 防止元素溢出

  // 添加浮动元素
  &::before,
  &::after {
    content: '';
    position: absolute;
    width: 300px;
    height: 300px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    animation: float 15s infinite linear;
  }

  &::before {
    top: -150px;
    right: -50px;
    animation-delay: -5s;
  }

  &::after {
    bottom: -150px;
    left: -50px;
    width: 250px;
    height: 250px;
    animation-delay: -2.5s;
  }

  // 添加更多装饰元素
  .decoration {
    position: absolute;
    pointer-events: none;
    
    &:nth-child(1) {
      top: 20%;
      left: 20%;
      width: 60px;
      height: 60px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 12px;
      animation: spin 20s infinite linear;
    }

    &:nth-child(2) {
      top: 60%;
      right: 15%;
      width: 80px;
      height: 80px;
      border: 2px solid rgba(255, 255, 255, 0.1);
      border-radius: 50%;
      animation: float 15s infinite ease-in-out;
    }

    &:nth-child(3) {
      bottom: 10%;
      left: 30%;
      width: 40px;
      height: 40px;
      background: rgba(255, 255, 255, 0.1);
      clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
      animation: spin 25s infinite linear reverse;
    }
  }

  // 添加动画关键帧
  @keyframes float {
    0% {
      transform: translate(0, 0) rotate(0deg);
    }
    33% {
      transform: translate(30px, -50px) rotate(120deg);
    }
    66% {
      transform: translate(-30px, 50px) rotate(240deg);
    }
    100% {
      transform: translate(0, 0) rotate(360deg);
    }
  }

  @keyframes spin {
    from {
      transform: rotate(0deg);
    }
    to {
      transform: rotate(360deg);
    }
  }

  .login-container {
    display: flex;
    width: 1000px;
    height: 680px;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
    overflow: hidden;

    .left-panel {
      flex: 1.2;
      background: #f8f9ff;
      
      img {
        width: 100%;
        height: 100%;
        object-fit: cover;
      }
    }

    .login-panel {
      flex: 1;
      display: flex;
      align-items: center;
      padding: 40px;

      .login-register {
        width: 100%;

        .welcome-text {
          font-size: 28px;
          font-weight: 600;
          color: #333;
          margin-bottom: 10px;
          text-align: center;
        }

        .login-title {
          font-size: 24px;
          color: #5138ee;
          margin-bottom: 8px;
          text-align: center;
        }

        .login-subtitle {
          font-size: 16px;
          color: #666;
          margin-bottom: 30px;
          text-align: center;
        }

        .form-group {
          margin-bottom: 20px;

          :deep(.el-input) {
            .el-input__wrapper {
              border-radius: 12px;
              box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
              
              &:hover, &:focus {
                box-shadow: 0 2px 8px rgba(81, 56, 238, 0.15);
              }
            }
          }

          .el-form-item {
            margin-bottom: 20px;
          }
        }

        .op-btn {
          width: 100%;
          height: 48px;
          border-radius: 12px;
          background-color: #5138ee;
          border-color: #5138ee;
          font-size: 16px;
          font-weight: 500;
          margin-top: 10px;

          &:hover {
            background-color: #4530d1;
            border-color: #4530d1;
          }
        }

        .bottom-actions {
          margin-top: 30px;

          .divider {
            display: flex;
            align-items: center;
            margin: 20px 0;
            
            &::before,
            &::after {
              content: '';
              flex: 1;
              height: 1px;
              background: #e0e0e0;
            }

            span {
              padding: 0 15px;
              color: #999;
              font-size: 14px;
            }
          }

          .social-login {
            text-align: center;
            margin: 20px 0;

            .social-title {
              font-size: 14px;
              color: #666;
              margin-bottom: 15px;
            }

            .social-icons {
              display: flex;
              justify-content: center;
              gap: 20px;

              .social-icon {
                width: 40px;
                height: 40px;
                cursor: pointer;
                transition: transform 0.2s;

                &:hover {
                  transform: scale(1.1);
                }
              }
            }
          }

          .additional-links {
            text-align: center;
            margin-top: 20px;

            .a-link {
              color: #5138ee;
              text-decoration: none;
              font-size: 14px;
              transition: color 0.2s;

              &:hover {
                color: #4530d1;
              }
            }

            .separator {
              margin: 0 10px;
              color: #ddd;
            }
          }
        }

        // 验证码相关样式优化
        .check-code-panel {
          display: flex;
          gap: 10px;

          .el-input {
            flex: 1;
          }

          .check-code {
            height: 40px;
            border-radius: 8px;
            cursor: pointer;
          }
        }

        .send-emali-panel {
          display: flex;
          gap: 10px;

          .el-input {
            flex: 1;
          }

          .send-mail-btn {
            border-radius: 12px;
            background-color: #5138ee;
            border-color: #5138ee;

            &:hover {
              background-color: #4530d1;
              border-color: #4530d1;
            }
          }
        }
      }
    }
  }
}

// 添加 Dialog 按钮样式
:deep(.dialog-footer) {
  .el-button {
    width: 100%;
    height: 48px;
    border-radius: 12px;
    background-color: #5138ee;
    border-color: #5138ee;
    font-size: 16px;
    font-weight: 500;
    margin-top: 10px;

    &:hover {
      background-color: #4530d1;
      border-color: #4530d1;
    }
  }

}// 调整 Dialog 内部表单样式
:deep(.el-dialog) {
  .check-code-panel {
    display: flex;
    gap: 10px;

    .el-input {
      flex: 1;
      
      .el-input__wrapper {
        border-radius: 12px;
        box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
        
        &:hover, &:focus {
          box-shadow: 0 2px 8px rgba(81, 56, 238, 0.15);
        }
      }
    }

    .check-code {
      height: 40px;
      border-radius: 8px;
      cursor: pointer;
    }
  }
}
</style>