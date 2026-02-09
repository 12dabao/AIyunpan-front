<template>
  <div class="share-page">
    <!-- 顶部导航 -->
    <div class="header">
      <div class="header-content">
        <div class="logo" @click="jump">
          <!-- <span class="iconfont icon-pan"></span> -->
          <img src="@/assets/logo-white.png" alt="logo" class="icon-pan">
          <span class="name">飞云网盘</span>
        </div>
      </div>
    </div>

    <div class="share-body">
      <!-- 加载状态 -->
      <template v-if="Object.keys(shareInfo).length == 0">
        <div v-loading="true" class="loading"></div>
      </template>

      <template v-else>
        <!-- 分享信息面板 -->
        <div class="share-panel">
          <div class="share-user-info">
            <div class="avatar">
              <Avatar
                :userId="shareInfo.userId"
                :avatar="shareInfo.avatar"
                :width="50"
              ></Avatar>
            </div>
            <div class="share-info">
              <div class="user-info">
                <span class="nick-name">{{ shareInfo.nickName }}</span>
                <span class="share-time">分享于 {{ shareInfo.shareTime }}</span>
              </div>
              <div class="file-name">分享文件：{{ shareInfo.fileName }}</div>
            </div>
          </div>
          <div class="share-op-btn">
            <el-button
              type="primary"
              v-if="shareInfo.currentUser"
              @click="cancelShare"
              class="action-btn cancel-btn"
            >
              <span class="iconfont icon-cancel"></span>
              取消分享
            </el-button>
            <el-button
              v-else
              type="primary"
              :disabled="selectFileIdList.length == 0"
              @click="save2MyPan"
              class="action-btn save-btn"
            >
              <span class="iconfont icon-import"></span>
              保存到我的网盘
            </el-button>
          </div>
        </div>

        <!-- 导航栏 -->
        <Navigation
          ref="navigationRef"
          @navChange="navChange"
          :shareId="shareId"
        ></Navigation>

        <!-- 文件列表 -->
        <div class="file-list">
          <Table
            :columns="columns"
            :showPagination="true"
            :dataSource="tableData"
            :fetch="loadDataList"
            :initFetch="false"
            :options="tableOptions"
            :showPageSize="false"
            @rowSelected="rowSelected"
            class="custom-table"
          >
            <template #fileName="{ index, row }">
              <div
                class="file-item"
                @mouseenter="showOp(row)"
                @mouseleave="cancelShowOp(row)"
              >
                <!-- 文件图标 -->
                <template v-if="(row.fileType == 3 || row.fileType == 1) && row.status !== 0">
                  <icon :cover="row.fileCover"></icon>
                </template>
                <template v-else>
                  <icon v-if="row.folderType == 0" :fileType="row.fileType"></icon>
                  <icon v-if="row.folderType == 1" :fileType="0"></icon>
                </template>

                <!-- 文件名称 -->
                <span class="file-name" :title="row.fileName">
                  <span @click="preview(row)" class="name-text">{{ row.fileName }}</span>
                </span>

                <!-- 操作按钮 -->
                <span class="op">
                  <span
                    v-if="row.folderType == 0"
                    class="op-btn download-btn"
                    @click="download(row.fileId)"
                  >
                    <i class="iconfont icon-download"></i>
                    下载
                  </span>
                  <template v-if="row.showOp && !shareInfo.currentUser">
                    <span
                      class="op-btn save-btn"
                      @click="save2MyPanSingle(row)"
                    >
                      <i class="iconfont icon-import"></i>
                      保存到我的网盘
                    </span>
                  </template>
                </span>
              </div>
            </template>

            <template #fileSize="{ index, row }">
              <span v-if="row.fileSize" class="file-size">
                {{ proxy.Utils.size2Str(row.fileSize) }}
              </span>
            </template>
          </Table>
        </div>
      </template>

      <!-- 选择目录弹窗 -->
      <FolderSelect
        ref="folderSelectRef"
        @folderSelect="save2MyPanDone"
      ></FolderSelect>

      <!-- 预览组件 -->
      <Preview ref="previewRef"></Preview>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, getCurrentInstance, watch } from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();
const api = {
  getShareLoginInfo: "/showShare/getShareLoginInfo",
  loadFileList: "/showShare/loadFileList",
  createDownloadUrl: "/showShare/createDownloadUrl",
  download: "/api/showShare/download",
  cancelShare: "/share/cancelShare",
  saveShare: "/showShare/saveShare",
};

const shareId = route.params.shareId;
const shareInfo = ref({});
const getShareInfo = async () => {
  let result = await proxy.Request({
    url: api.getShareLoginInfo,
    showLoading: false,
    params: {
      shareId,
    },
  });
  if (!result) {
    return;
  }
  if (result.data == null) {
    router.push("/shareCheck/" + shareId);
    return;
  }
  shareInfo.value = result.data;
};
getShareInfo();

//列表
const columns = [
  {
    label: "文件名",
    prop: "fileName",
    scopedSlots: "fileName",
  },
  {
    label: "修改时间",
    prop: "lastUpdateTime",
    width: 200,
  },
  {
    label: "大小",
    prop: "fileSize",
    scopedSlots: "fileSize",
    width: 200,
  },
];
const tableData = ref({});
const tableOptions = {
  extHeight: 80,
  selectType: "checkbox",
};

const loadDataList = async () => {
  let params = {
    pageNo: tableData.value.pageNo,
    pageSize: tableData.value.pageSize,
    shareId: shareId,
    filePid: currentFolder.value.fileId,
  };
  let result = await proxy.Request({
    url: api.loadFileList,
    params,
  });
  if (!result) {
    return;
  }
  tableData.value = result.data;
};
//展示操作按钮
const showOp = (row) => {
  tableData.value.list.forEach((element) => {
    element.showOp = false;
  });
  row.showOp = true;
};

const cancelShowOp = (row) => {
  row.showOp = false;
};

//多选 批量选择
const selectFileIdList = ref([]);
const rowSelected = (rows) => {
  selectFileIdList.value = [];
  rows.forEach((item) => {
    selectFileIdList.value.push(item.fileId);
  });
};

//目录
const currentFolder = ref({ fileId: 0 });
const navChange = (data) => {
  const { curFolder } = data;
  currentFolder.value = curFolder;
  loadDataList();
};

//查看
const previewRef = ref();
const navigationRef = ref();
const preview = (data) => {
  if (data.folderType == 1) {
    navigationRef.value.openFolder(data);
    return;
  }
  data.shareId = shareId;
  previewRef.value.showPreview(data, 2);
};

//下载文件
const download = async (fileId) => {
  let result = await proxy.Request({
    url: api.createDownloadUrl + "/" + shareId + "/" + fileId,
  });
  if (!result) {
    return;
  }
  window.location.href = api.download + "/" + result.data;
};

//保存到我的网盘
const folderSelectRef = ref();
const save2MyPanFileIdArray = [];
const save2MyPan = () => {
  if (selectFileIdList.value.length == 0) {
    return;
  }
  if (!proxy.VueCookies.get("userInfo")) {
    router.push("/login?redirectUrl=" + route.path);
    return;
  }
  save2MyPanFileIdArray.values = selectFileIdList.value;
  folderSelectRef.value.showFolderDialog();
};
const save2MyPanSingle = (row) => {
  if (!proxy.VueCookies.get("userInfo")) {
    router.push("/login?redirectUrl=" + route.path);
    return;
  }
  save2MyPanFileIdArray.values = [row.fileId];
  folderSelectRef.value.showFolderDialog();
};
//执行保存操作
const save2MyPanDone = async (folderId) => {
  let result = await proxy.Request({
    url: api.saveShare,
    params: {
      shareId: shareId,
      shareFileIds: save2MyPanFileIdArray.values.join(","),
      myFolderId: folderId,
    },
  });
  if (!result) {
    return;
  }
  loadDataList();
  proxy.Message.success("保存成功");
  folderSelectRef.value.close();
};

//取消分享
const cancelShare = () => {
  proxy.Confirm(`你确定要取消分享吗？`, async () => {
    let result = await proxy.Request({
      url: api.cancelShare,
      params: {
        shareIds: shareId,
      },
    });
    if (!result) {
      return;
    }
    proxy.Message.success("取消分享成功");
    router.push("/");
  });
};

const jump = () => {
  router.push("/");
};
</script>

<style lang="scss" scoped>
.share-page {
  min-height: 100vh;
  background: #f5f5f5;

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

  .share-body {
    width: 70%;
    margin: 0 auto;
    padding-top: 80px;

    .loading {
      height: calc(100vh / 2);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .share-panel {
      background: #fff;
      border-radius: 12px;
      padding: 24px;
      margin-bottom: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);

      .share-user-info {
        display: flex;
        align-items: center;
        gap: 16px;

        .share-info {
          .user-info {
            margin-bottom: 8px;

            .nick-name {
              font-size: 16px;
              font-weight: 500;
              color: #333;
              margin-right: 12px;
            }

            .share-time {
              color: #999;
              font-size: 13px;
            }
          }

          .file-name {
            color: #666;
            font-size: 14px;
          }
        }
      }

      .share-op-btn {
        .action-btn {
          height: 40px;
          border-radius: 8px;
          padding: 0 20px;
          border: none;
          display: flex;
          align-items: center;
          gap: 6px;
          transition: all 0.3s;

          &:hover {
            transform: translateY(-2px);
          }

          .iconfont {
            font-size: 16px;
          }

          &.cancel-btn {
            background: #f56c6c;
            
            &:hover {
              background: #e64242;
            }
          }

          &.save-btn {
            background: #5138ee;
            
            &:hover {
              background: #422fd4;
            }

            &:disabled {
              background: #b2a8f7;
            }
          }
        }
      }
    }

    .file-list {
      background: #fff;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);

      .file-item {
        display: flex;
        align-items: center;
        padding: 12px;
        border-radius: 8px;
        transition: all 0.3s;

        &:hover {
          background: #f8f9ff;
        }

        .file-name {
          margin: 0 12px;
          flex: 1;
          
          .name-text {
            color: #333;
            cursor: pointer;

            &:hover {
              color: #5138ee;
            }
          }
        }

        .op {
          display: flex;
          gap: 8px;
          opacity: 0;
          transition: opacity 0.3s;

          .op-btn {
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 4px;
            font-size: 13px;
            transition: all 0.3s;

            .iconfont {
              font-size: 14px;
            }

            &.download-btn {
              color: #67c23a;
              
              &:hover {
                background: #f0f9eb;
              }
            }

            &.save-btn {
              color: #5138ee;
              
              &:hover {
                background: #eef9fe;
              }
            }
          }
        }

        &:hover .op {
          opacity: 1;
        }
      }

      .file-size {
        color: #666;
      }
    }
  }
}

// 自定义表格样式
:deep(.custom-table) {
  .el-table {
    border-radius: 8px;
    overflow: hidden;

    th {
      background: #f8f9ff;
      color: #333;
      font-weight: 500;
    }

    td {
      color: #666;
    }
  }
}
</style>
