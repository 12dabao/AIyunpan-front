<template>
  <div class="share-check">
    <!-- 背景动画元素 -->
    <div class="background-wrapper">
      <div class="geometric-elements">
        <div class="element circle element-1"></div>
        <div class="element circle element-2"></div>
        <div class="element circle element-3"></div>
        <div class="element circle element-4"></div>
        <div class="element circle element-5"></div>
        <div class="element circle element-6"></div>
        <div class="element square element-7"></div>
        <div class="element square element-8"></div>
        <div class="element triangle element-9"></div>
        <div class="element triangle element-10"></div>
      </div>
    </div>

    <div class="header">
      <div class="header-content">
        <div class="logo" @click="jump">
          <!-- <span class="iconfont icon-pan"></span> -->
          <img src="@/assets/logo-white.png" alt="logo" class="icon-pan">
          <span class="name">飞云网盘</span>
        </div>
      </div>
    </div>

    <div class="body-content">
      <div class="check-panel">
        <div class="share-info">
          <div class="avatar">
            <Avatar
              :userId="shareInfo.userId"
              :avatar="shareInfo.avatar"
              :width="60"
            ></Avatar>
          </div>
          <div class="info-content">
            <div class="user-info">
              <span class="nick-name">{{ shareInfo.nickName }}</span>
              <span class="share-time">分享于 {{ shareInfo.shareTime }}</span>
            </div>
            <div class="file-name">
              <span class="label">分享文件：</span>
              <span class="name">{{ shareInfo.fileName }}</span>
            </div>
          </div>
        </div>

        <div class="code-panel">
          <div class="tips">请输入提取码：</div>
          <div class="input-area">
            <el-form
              :model="formData"
              :rules="rules"
              ref="formDataRef"
              @submit.prevent
            >
              <el-form-item prop="code">
                <el-input
                  class="code-input"
                  v-model="formData.code"
                  maxlength="5"
                  placeholder="请输入5位提取码"
                  @keyup.enter="checkShare"
                >
                  <template #prefix>
                    <i class="iconfont icon-lock"></i>
                  </template>
                </el-input>
                <el-button type="primary" @click="checkShare" class="submit-btn">
                  <span class="iconfont icon-right"></span>
                  提取文件
                </el-button>
              </el-form-item>
            </el-form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, getCurrentInstance, nextTick, watch } from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();

const api = {
  getShareInfo: "/showShare/getShareInfo",
  checkShareCode: "/showShare/checkShareCode",
};

const shareId = route.params.shareId;
const shareInfo = ref({});
const getShareInfo = async () => {
  let result = await proxy.Request({
    url: api.getShareInfo,
    params: {
      shareId,
    },
  });
  if (!result) {
    return;
  }
  shareInfo.value = result.data;
};
getShareInfo();

const formData = ref({});
const formDataRef = ref();
const rules = {
  code: [
    { required: true, message: "请输入提取码" },
    { min: 5, message: "提取码为5位" },
    { max: 5, message: "提取码为5位" },
  ],
};

const checkShare = async () => {
  formDataRef.value.validate(async (valid) => {
    if (!valid) {
      return;
    }
    let result = await proxy.Request({
      url: api.checkShareCode,
      params: {
        shareId: shareId,
        code: formData.value.code,
      },
    });
    if (!result) {
      return;
    }
    router.push(`/share/${shareId}`);
  });
};
</script>

<style lang="scss" scoped>
.share-check {
  min-height: 100vh;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #eef2ff 0%, #e6e9ff 50%, #dde0ff 100%);

  // 背景动画元素
  .background-wrapper {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    opacity: 0.4;

    .geometric-elements {
      position: absolute;
      width: 100%;
      height: 100%;

      .element {
        position: absolute;
        opacity: 0.15;
        animation: float 20s infinite ease-in-out;

        &.circle {
          border-radius: 50%;
          background: #5138ee;
        }

        &.square {
          background: #673fd7;
          transform: rotate(45deg);
        }

        &.triangle {
          width: 0;
          height: 0;
          background: transparent;
          border-left: 50px solid transparent;
          border-right: 50px solid transparent;
          border-bottom: 86px solid #8244be;
        }

        &.element-1 {
          width: 300px;
          height: 300px;
          top: -150px;
          left: -150px;
          animation-delay: 0s;
        }

        &.element-2 {
          width: 400px;
          height: 400px;
          top: 20%;
          right: -200px;
          animation-delay: -2s;
        }

        &.element-3 {
          width: 200px;
          height: 200px;
          bottom: 10%;
          left: 10%;
          animation-delay: -4s;
        }

        &.element-4 {
          width: 250px;
          height: 250px;
          bottom: -100px;
          right: 20%;
          animation-delay: -6s;
        }

        &.element-5 {
          width: 150px;
          height: 150px;
          top: 30%;
          left: 20%;
          animation-delay: -8s;
        }

        &.element-6 {
          width: 180px;
          height: 180px;
          top: 40%;
          right: 15%;
          animation-delay: -10s;
        }

        &.element-7 {
          width: 100px;
          height: 100px;
          top: 15%;
          left: 40%;
          animation-delay: -12s;
        }

        &.element-8 {
          width: 120px;
          height: 120px;
          bottom: 20%;
          right: 40%;
          animation-delay: -14s;
        }

        &.element-9 {
          top: 25%;
          left: 60%;
          animation-delay: -16s;
        }

        &.element-10 {
          bottom: 30%;
          right: 5%;
          animation-delay: -18s;
        }
      }
    }
  }

  // 添加更多动画变体
  @keyframes float {
    0%, 100% {
      transform: translate(0, 0) rotate(0deg);
    }
    25% {
      transform: translate(-20px, 20px) rotate(5deg);
    }
    50% {
      transform: translate(10px, -15px) rotate(-3deg);
    }
    75% {
      transform: translate(15px, 10px) rotate(3deg);
    }
  }

  // 为三角形添加特殊动画
  .triangle {
    animation: floatRotate 25s infinite ease-in-out !important;
  }

  @keyframes floatRotate {
    0%, 100% {
      transform: translate(0, 0) rotate(0deg);
    }
    25% {
      transform: translate(-20px, 20px) rotate(120deg);
    }
    50% {
      transform: translate(10px, -15px) rotate(240deg);
    }
    75% {
      transform: translate(15px, 10px) rotate(360deg);
    }
  }

  .header {
    width: 100%;
    position: fixed;
    background: #5138ee;
    height: 60px;
    z-index: 1000;

    .header-content {
      width: 70%;
      margin: 0 auto;
      height: 100%;
      display: flex;
      align-items: center;

      .logo {
        display: flex;
        align-items: center;
        cursor: pointer;
        color: #fff;
        transition: all 0.3s;

        &:hover {
          transform: translateY(-2px);
        }

        .icon-pan {
          width: 28px;
          font-size: 32px;
        }

        .name {
          font-weight: bold;
          margin-left: 8px;
          font-size: 20px;
        }
      }
    }
  }

  .body-content {
    padding-top: 120px;
    width: 100%;
    display: flex;
    justify-content: center;

    .check-panel {
      width: 500px;
      background: #fff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);

      .share-info {
        padding: 24px;
        background: #5138ee;
        color: #fff;
        display: flex;
        align-items: center;
        gap: 16px;

        .info-content {
          flex: 1;
          min-width: 0;

          .user-info {
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 12px;

            .nick-name {
              font-size: 16px;
              font-weight: 500;
            }

            .share-time {
              font-size: 13px;
              opacity: 0.8;
            }
          }

          .file-name {
            font-size: 14px;
            display: flex;
            gap: 4px;
            
            .label {
              opacity: 0.8;
            }

            .name {
              flex: 1;
              min-width: 0;
              white-space: nowrap;
              overflow: hidden;
              text-overflow: ellipsis;
            }
          }
        }
      }

      .code-panel {
        padding: 32px 24px;

        .tips {
          font-size: 16px;
          font-weight: 500;
          color: #333;
          margin-bottom: 16px;
        }

        .input-area {
          :deep(.el-form-item) {
            margin-bottom: 0;
            display: flex;
            gap: 12px;

            .code-input {
              flex: 1;

              .el-input__wrapper {
                border-radius: 8px;
                box-shadow: 0 0 0 1px #dcdfe6;

                &:hover {
                  box-shadow: 0 0 0 1px #5138ee;
                }

                &.is-focus {
                  box-shadow: 0 0 0 1px #5138ee;
                }

                .iconfont {
                  font-size: 16px;
                  color: #999;
                }
              }
            }

            .submit-btn {
              height: 40px;
              border-radius: 8px;
              padding: 0 24px;
              border: none;
              background: #5138ee;
              display: flex;
              align-items: center;
              gap: 6px;
              transition: all 0.3s;

              &:hover {
                transform: translateY(-2px);
                background: #422fd4;
              }

              .iconfont {
                font-size: 16px;
              }
            }
          }
        }
      }
    }
  }
}
</style>