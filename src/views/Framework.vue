<template>
  <div class="framework">
    <div class="header">
      <div class="logo">
        <!-- <span class="iconfont icon-pan"></span> -->
         <!-- 图标更新 -->
         <img src="@/assets/logo.png" alt="logo" class="icon-pan">
        <span class="name">飞云网盘</span>
      </div>
      <div class="right-panel">
        <el-popover
          :width="800"
          trigger="click"
          v-model:visible="showUploader"
          :offset="20"
          transition="none"
          :hide-after="0"
          :popper-style="{ padding: '0px' }"
        >
          <template #reference>
            <el-button type="primary" class="upload-btn">
              <span class="iconfont icon-transfer"></span>
              <span>上传文件</span>
            </el-button>
          </template>
          <template #default>
            <Uploader
              ref="uploaderRef"
              @uploadCallback="uploadCallbackHandler"
            ></Uploader>
          </template>
        </el-popover>

        <el-dropdown>
          <div class="user-info">
            <div class="avatar">
              <Avatar
                :userId="userInfo.userId"
                :avatar="userInfo.avatar"
                :timestamp="timestamp"
                :width="46"
              ></Avatar>
            </div>
            <span class="nick-name">{{ userInfo.nickName }}</span>
            <i class="el-icon-arrow-down"></i>
          </div>
          <template #dropdown>
            <el-dropdown-menu class="user-dropdown">
              <el-dropdown-item @click="updateAvatar">
                <i class="el-icon-user"></i>修改头像
              </el-dropdown-item>
              <el-dropdown-item @click="updatePassword">
                <i class="el-icon-lock"></i>修改密码
              </el-dropdown-item>
              <el-dropdown-item @click="logout">
                <i class="el-icon-switch-button"></i>退出
              </el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>
    </div>
    <div class="body">
      <div class="left-sider">
        <div class="menu-list">
          <template v-for="item in menus">
            <div
              v-if="item.allShow || (!item.allShow && userInfo.admin)"
              @click="jump(item)"
              :class="[
                'menu-item',
                item.menuCode == currentMenu.menuCode ? 'active' : '',
              ]"
            >
              <div :class="['iconfont', 'icon-' + item.icon]"></div>
              <div class="text">
                {{ item.name }}
              </div>
            </div>
          </template>
        </div>
        <div class="menu-sub-list">
          <div
            @click="jump(sub)"
            :class="['menu-item-sub', currentPath == sub.path ? 'active' : '']"
            v-for="sub in currentMenu.children"
          >
            <span
              :class="['iconfont', 'icon-' + sub.icon]"
              v-if="sub.icon"
            ></span>
            <span class="text">{{ sub.name }}</span>
          </div>
          <div class="tips" v-if="currentMenu && currentMenu.tips">
            <i class="el-icon-info"></i>
            {{ currentMenu.tips }}
          </div>
          <div class="space-info">
            <div class="space-title">
              <i class="el-icon-storage"></i>
              <span>空间使用</span>
            </div>
            <div class="percent">
              <el-progress
                :percentage="
                  Math.floor(
                    (useSpaceInfo.useSpace / useSpaceInfo.totalSpace) * 10000
                  ) / 100
                "
                :format="format => `${format}%`"
                :stroke-width="10"
                color="#5138ee"
              />
            </div>
            <div class="space-use">
              <div class="use">
                {{ proxy.Utils.size2Str(useSpaceInfo.useSpace) }}/
                {{ proxy.Utils.size2Str(useSpaceInfo.totalSpace) }}
              </div>
              <div class="refresh-btn" @click="getUseSpace">
                <i class="el-icon-refresh"></i>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="body-content">
        <router-view v-slot="{ Component }">
          <component
            @addFile="addFile"
            ref="routerViewRef"
            :is="Component"
            @reload="getUseSpace"
          />
        </router-view>
      </div>
    </div>
    <!--修改头像-->
    <UpdateAvatar
      ref="updateAvatarRef"
      @updateAvatar="reloadAvatar"
    ></UpdateAvatar>
    <!--修改密码-->
    <UpdatePassword ref="updatePasswordRef"></UpdatePassword>
  </div>
</template>

<script setup>
import UpdateAvatar from "./UpdateAvatar.vue";
import UpdatePassword from "./UpdatePassword.vue";
import Uploader from "@/views/main/Uploader.vue";
import {
  ref,
  reactive,
  getCurrentInstance,
  watch,
  nextTick,
  computed,
} from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();

const api = {
  getUseSpace: "/getUseSpace",
  logout: "/logout",
};

//显示上传窗口
const showUploader = ref(false);

//添加文件
const uploaderRef = ref();
const addFile = (data) => {
  const { file, filePid } = data;
  showUploader.value = true;
  uploaderRef.value.addFile(file, filePid);
};

//上传文件回调
const routerViewRef = ref();
const uploadCallbackHandler = () => {
  nextTick(() => {
    routerViewRef.value.reload();
    getUseSpace();
  });
};

const timestamp = ref(0);
//获取用户信息
const userInfo = ref(proxy.VueCookies.get("userInfo"));
const menus = [
  {
    icon: "cloude",
    name: "首页",
    menuCode: "main",
    path: "/main/all",
    allShow: true,
    children: [
      {
        icon: "all",
        name: "全部",
        category: "all",
        path: "/main/all",
      },
      {
        icon: "video",
        name: "视频",
        category: "video",
        path: "/main/video",
      },
      {
        icon: "music",
        name: "音频",
        category: "music",
        path: "/main/music",
      },
      {
        icon: "image",
        name: "图片",
        category: "image",
        path: "/main/image",
      },
      {
        icon: "doc",
        name: "文档",
        category: "doc",
        path: "/main/doc",
      },
      {
        icon: "more",
        name: "其他",
        category: "others",
        path: "/main/others",
      },
    ],
  },
  {
    path: "/myshare",
    icon: "share",
    name: "分享",
    menuCode: "share",
    allShow: true,
    children: [
      {
        name: "分享记录",
        path: "/myshare",
      },
    ],
  },
  {
    path: "/recycle",
    icon: "del",
    name: "回收站",
    menuCode: "recycle",
    tips: "回收站为你保存10天内删除的文件",
    allShow: true,
    children: [
      {
        name: "删除的文件",
        path: "/recycle",
      },
    ],
  },
  {
    path: "/settings/fileList",
    icon: "settings",
    name: "设置",
    menuCode: "settings",
    allShow: false,
    children: [
      {
        name: "用户文件",
        path: "/settings/fileList",
      },
      {
        name: "用户管理",
        path: "/settings/userList",
      },
      {
        path: "/settings/sysSetting",
        name: "系统设置",
      },
    ],
  },
];

const currentMenu = ref({});
const currentPath = ref();

const jump = (data) => {
  if (!data.path || data.menuCode == currentMenu.value.menuCode) {
    return;
  }
  router.push(data.path);
};

const setMenu = (menuCode, path) => {
  const menu = menus.find((item) => {
    return item.menuCode === menuCode;
  });
  currentMenu.value = menu;
  currentPath.value = path;
};

watch(
  () => route,
  (newVal, oldVal) => {
    if (newVal.meta.menuCode) {
      setMenu(newVal.meta.menuCode, newVal.path);
    }
  },
  { immediate: true, deep: true }
);

//修改头像
const updateAvatarRef = ref();
const updateAvatar = () => {
  updateAvatarRef.value.show(userInfo.value);
};
const reloadAvatar = () => {
  userInfo.value = proxy.VueCookies.get("userInfo");
  timestamp.value = new Date().getTime();
};

//修改密码
const updatePasswordRef = ref();
const updatePassword = () => {
  updatePasswordRef.value.show();
};

//退出登录
const logout = () => {
  proxy.Confirm(`你确定要删除退出吗`, async () => {
    let result = await proxy.Request({
      url: api.logout,
    });
    if (!result) {
      return;
    }
    proxy.VueCookies.remove("userInfo");
    router.push("/login");
  });
};

//使用空间
const useSpaceInfo = ref({ useSpace: 0, totalSpace: 1 });
const getUseSpace = async () => {
  let result = await proxy.Request({
    url: api.getUseSpace,
    showLoading: false,
  });
  if (!result) {
    return;
  }
  useSpaceInfo.value = result.data;
};
getUseSpace();
</script>

<style lang="scss" scoped>
.framework {
  min-height: 100vh;
  background: #f8f9ff;

  .header {
    background: #fff;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
    height: 64px;
    padding: 0 30px;
    position: relative;
    z-index: 200;
    display: flex;
    align-items: center;
    justify-content: space-between;

    .logo {
      display: flex;
      align-items: center;
      
      .icon-pan {
        // font-size: 40px;
        width: 28px;
        color: #5138ee;
      }

      .name {
        font-weight: 600;
        margin-left: 10px;
        font-size: 24px;
        color: #5138ee;
      }
    }

    .right-panel {
      display: flex;
      align-items: center;
      gap: 20px;

      .upload-btn {
        background: #5138ee;
        border: none;
        height: 40px;
        padding: 0 20px;
        border-radius: 8px;
        display: flex;
        align-items: center;
        gap: 8px;
        transition: all 0.3s;

        &:hover {
          background: #4530d1;
          transform: translateY(-2px);
        }

        .iconfont {
          font-size: 18px;
        }
      }

      .user-info {
        display: flex;
        align-items: center;
        cursor: pointer;
        padding: 5px 10px;
        border-radius: 8px;
        transition: all 0.3s;

        &:hover {
          background: #f3f4f6;
        }

        .avatar {
          margin-right: 10px;
        }

        .nick-name {
          color: #333;
          font-weight: 500;
          margin-right: 5px;
        }
      }
    }
  }

  .body {
    display: flex;
    height: calc(100vh - 64px);

    .left-sider {
      display: flex;
      background: #fff;
      box-shadow: 4px 0 10px rgba(0, 0, 0, 0.05);

      .menu-list {
        width: 80px;
        padding: 20px 0;

        .menu-item {
          padding: 15px 0;
          text-align: center;
          cursor: pointer;
          transition: all 0.3s;

          &:hover {
            background: #f3f4f6;
          }

          .iconfont {
            font-size: 24px;
            color: #666;
            margin-bottom: 5px;
          }

          .text {
            font-size: 12px;
            color: #666;
          }

          &.active {
            background: #eef9fe;

            .iconfont, .text {
              color: #5138ee;
            }
          }
        }
      }

      .menu-sub-list {
        width: 200px;
        padding: 20px;
        background: #fff;
        position: relative;

        .menu-item-sub {
          padding: 12px 20px;
          border-radius: 8px;
          cursor: pointer;
          transition: all 0.3s;
          margin-bottom: 5px;

          &:hover {
            background: #f3f4f6;
          }

          .iconfont {
            margin-right: 10px;
            font-size: 16px;
          }

          &.active {
            background: #eef9fe;
            
            .iconfont, .text {
              color: #5138ee;
            }
          }
        }

        .tips {
          margin: 20px 0;
          padding: 15px;
          background: #f8f9ff;
          border-radius: 8px;
          color: #666;
          font-size: 13px;
          line-height: 1.5;

          i {
            color: #5138ee;
            margin-right: 5px;
          }
        }

        .space-info {
          position: absolute;
          bottom: 20px;
          left: 20px;
          right: 20px;
          background: #f8f9ff;
          padding: 15px;
          border-radius: 8px;

          .space-title {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            color: #333;
            font-weight: 500;

            i {
              margin-right: 8px;
              color: #5138ee;
            }
          }

          .percent {
            margin-bottom: 10px;
          }

          .space-use {
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #666;
            font-size: 13px;

            .refresh-btn {
              cursor: pointer;
              width: 28px;
              height: 28px;
              border-radius: 50%;
              display: flex;
              align-items: center;
              justify-content: center;
              transition: all 0.3s;

              &:hover {
                background: #5138ee;
                color: #fff;
              }
            }
          }
        }
      }
    }

    .body-content {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
    }
  }
}

// 下拉菜单样式
:deep(.user-dropdown) {
  padding: 5px;
  min-width: 150px;

  .el-dropdown-menu__item {
    display: flex;
    align-items: center;
    padding: 10px 15px;
    border-radius: 6px;
    margin: 2px 0;

    i {
      margin-right: 10px;
      font-size: 16px;
    }

    &:hover {
      background: #f3f4f6;
      color: #5138ee;
    }
  }
}
</style>