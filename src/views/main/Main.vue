<template>
  <div class="main-container">
    <!-- 顶部操作栏美化 -->
    <div class="top">
      <div class="top-op">
        <!-- 上传按钮 -->
        <div class="btn">
          <el-upload
            :show-file-list="false"
            :with-credentials="true"
            :multiple="true"
            :http-request="addFile"
            :accept="fileAccept"
          >
            <el-button type="primary" class="action-btn upload-btn">
              <span class="iconfont icon-upload"></span>
              上传
            </el-button>
          </el-upload>
        </div>

        <!-- 新建文件夹按钮 -->
        <el-button 
          type="success" 
          @click="newFolder" 
          v-if="category == 'all'"
          class="action-btn folder-btn"
        >
          <span class="iconfont icon-folder-add"></span>
          新建文件夹
        </el-button>

        <!-- 批量删除按钮 -->
        <el-button
          @click="delFileBatch"
          type="danger"
          :disabled="selectFileIdList.length == 0"
          class="action-btn delete-btn"
        >
          <span class="iconfont icon-del"></span>
          批量删除
        </el-button>

        <!-- 批量移动按钮 -->
        <el-button
          @click="moveFolderBatch"
          type="warning"
          :disabled="selectFileIdList.length == 0"
          class="action-btn move-btn"
        >
          <span class="iconfont icon-move"></span>
          批量移动
        </el-button>

        <!-- 搜索框美化 -->
        <div class="search-panel">
          <el-input
            clearable
            placeholder="输入文件名搜索"
            v-model="fileNameFuzzy"
            @keyup.enter="search"
            class="search-input"
          >
            <template #suffix>
              <i class="iconfont icon-search" @click="search"></i>
            </template>
          </el-input>
        </div>

        <!-- 刷新按钮 -->
        <div class="refresh-btn" @click="loadDataList">
          <i class="iconfont icon-refresh"></i>
        </div>
      </div>

      <!-- 导航栏 -->
      <Navigation ref="navigationRef" @navChange="navChange"></Navigation>
    </div>

    <!-- 文件列表区域美化 -->
    <div class="file-list" v-if="tableData.list && tableData.list.length > 0">
      <Table
        ref="dataTableRef"
        :columns="columns"
        :showPagination="true"
        :dataSource="tableData"
        :fetch="loadDataList"
        :initFetch="false"
        :options="tableOptions"
        @rowSelected="rowSelected"
        class="custom-table"
      >
        <!-- 文件名列模板 -->
        <template #fileName="{ index, row }">
          <div
            class="file-item"
            @mouseenter="showOp(row)"
            @mouseleave="cancelShowOp(row)"
          >
            <!-- 文件图标 -->
            <template v-if="(row.fileType == 3 || row.fileType == 1) && row.status == 2">
              <icon :cover="row.fileCover" :width="32"></icon>
            </template>
            <template v-else>
              <icon v-if="row.folderType == 0" :fileType="row.fileType"></icon>
              <icon v-if="row.folderType == 1" :fileType="0"></icon>
            </template>

            <!-- 文件名称 -->
            <span class="file-name" v-if="!row.showEdit" :title="row.fileName">
              <span @click="preview(row)" class="name-text">{{ row.fileName }}</span>
              <span v-if="row.status == 0" class="transfer-status">转码中</span>
              <span v-if="row.status == 1" class="transfer-status transfer-fail">转码失败</span>
            </span>

            <!-- 编辑面板 -->
            <div class="edit-panel" v-if="row.showEdit">
              <el-input
                v-model.trim="row.fileNameReal"
                ref="editNameRef"
                :maxLength="190"
                @keyup.enter="saveNameEdit(index)"
                class="edit-input"
              >
                <template #suffix>{{ row.fileSuffix }}</template>
              </el-input>
              <span
                :class="[
                  'iconfont icon-right1',
                  row.fileNameReal ? '' : 'not-allow',
                ]"
                @click="saveNameEdit(index)"
              ></span>
              <span
                class="iconfont icon-error"
                @click="cancelNameEdit(index)"
              ></span>
            </div>

            <!-- 操作按钮 -->
            <span class="op">
              <template v-if="row.showOp && row.fileId && row.status == 2">
                <span class="op-btn share-btn" @click="share(row)">
                  <i class="iconfont icon-share1"></i>
                  分享
                </span>
                <span
                  class="op-btn download-btn"
                  @click="download(row)"
                  v-if="row.folderType == 0"
                >
                  <i class="iconfont icon-download"></i>
                  下载
                </span>
                <span class="op-btn delete-btn" @click="delFile(row)">
                  <i class="iconfont icon-del"></i>
                  删除
                </span>
                <span class="op-btn rename-btn" @click.stop="editFileName(index)">
                  <i class="iconfont icon-edit"></i>
                  重命名
                </span>
                <span class="op-btn move-btn" @click="moveFolder(row)">
                  <i class="iconfont icon-move"></i>
                  移动
                </span>
              </template>
            </span>
          </div>
        </template>

        <!-- 文件大小列模板 -->
        <template #fileSize="{ index, row }">
          <span v-if="row.fileSize" class="file-size">
            {{ proxy.Utils.size2Str(row.fileSize) }}
          </span>
        </template>
      </Table>
    </div>

    <!-- 空状态美化 -->
    <div class="no-data" v-else>
      <div class="no-data-inner">
        <Icon iconName="no_data" :width="120" fit="fill"></Icon>
        <div class="tips">当前目录为空，上传你的第一个文件吧</div>
        <div class="op-list">
          <el-upload
            :show-file-list="false"
            :with-credentials="true"
            :multiple="true"
            :http-request="addFile"
            :accept="fileAccept"
          >
            <div class="op-item upload-item">
              <Icon iconName="file" :width="60"></Icon>
              <div>上传文件</div>
            </div>
          </el-upload>
          <div class="op-item folder-item" v-if="category == 'all'" @click="newFolder">
            <Icon iconName="folder" :width="60"></Icon>
            <div>新建目录</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 预览组件 -->
    <Preview ref="previewRef"></Preview>
    
    <!-- 移动文件夹组件 -->
    <FolderSelect ref="folderSelectRef" @folderSelect="moveFolderDone"></FolderSelect>
    
    <!-- 分享组件 -->
    <FileShare ref="shareRef"></FileShare>
  </div>
</template>

<script setup>
import CategoryInfo from "@/js/CategoryInfo.js";
import FileShare from "./ShareFile.vue";
import { ref, reactive, getCurrentInstance, nextTick, computed } from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();
const emit = defineEmits(["addFile"]);
//添加文件
const addFile = async (fileData) => {
  emit("addFile", { file: fileData.file, filePid: currentFolder.value.fileId });
};
//添加文件回调
const reload = () => {
  showLoading.value = false;
  loadDataList();
};
defineExpose({
  reload,
});

const currentFolder = ref({ fileId: 0 });

const api = {
  loadDataList: "/file/loadDataList",
  rename: "/file/rename",
  newFoloder: "/file/newFoloder",
  getFolderInfo: "/file/getFolderInfo",
  delFile: "/file/delFile",
  changeFileFolder: "/file/changeFileFolder",
  createDownloadUrl: "/file/createDownloadUrl",
  download: "/api/file/download",
};

const fileAccept = computed(() => {
  const categoryItem = CategoryInfo[category.value];
  return categoryItem ? categoryItem.accept : "*";
});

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
//搜索
const search = () => {
  showLoading.value = true;
  loadDataList();
};
//列表
const tableData = ref({});
const tableOptions = {
  extHeight: 50,
  selectType: "checkbox",
};

const fileNameFuzzy = ref();
const showLoading = ref(true);
const category = ref();

const loadDataList = async () => {
  let params = {
    pageNo: tableData.value.pageNo,
    pageSize: tableData.value.pageSize,
    fileNameFuzzy: fileNameFuzzy.value,
    category: category.value,
    filePid: currentFolder.value.fileId,
  };
  if (params.category !== "all") {
    delete params.filePid;
  }
  let result = await proxy.Request({
    url: api.loadDataList,
    showLoading: showLoading,
    params,
  });
  if (!result) {
    return;
  }
  tableData.value = result.data;
  editing.value = false;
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

//编辑行
const editing = ref(false);
const editNameRef = ref();
//新建文件夹
const newFolder = () => {
  if (editing.value) {
    return;
  }
  tableData.value.list.forEach((element) => {
    element.showEdit = false;
  });
  editing.value = true;
  tableData.value.list.unshift({
    showEdit: true,
    fileType: 0,
    fileId: "",
    filePid: currentFolder.value.fileId,
  });
  nextTick(() => {
    editNameRef.value.focus();
  });
};

const cancelNameEdit = (index) => {
  const fileData = tableData.value.list[index];
  if (fileData.fileId) {
    fileData.showEdit = false;
  } else {
    tableData.value.list.splice(index, 1);
  }
  editing.value = false;
};

const saveNameEdit = async (index) => {
  const { fileId, filePid, fileNameReal } = tableData.value.list[index];
  if (fileNameReal == "" || fileNameReal.indexOf("/") != -1) {
    proxy.Message.warning("文件名不能为空且不能含有斜杠");
    return;
  }
  let url = api.rename;
  if (fileId == "") {
    url = api.newFoloder;
  }
  let result = await proxy.Request({
    url: url,
    params: {
      fileId,
      filePid: filePid,
      fileName: fileNameReal,
    },
  });
  if (!result) {
    return;
  }
  tableData.value.list[index] = result.data;
  editing.value = false;
};

//编辑文件名
const editFileName = (index) => {
  if (tableData.value.list[0].fileId == "") {
    tableData.value.list.splice(0, 1);
    index = index - 1;
  }
  tableData.value.list.forEach((element) => {
    element.showEdit = false;
  });
  let cureentData = tableData.value.list[index];
  cureentData.showEdit = true;

  //编辑文件
  if (cureentData.folderType == 0) {
    cureentData.fileNameReal = cureentData.fileName.substring(
      0,
      cureentData.fileName.indexOf(".")
    );
    cureentData.fileSuffix = cureentData.fileName.substring(
      cureentData.fileName.indexOf(".")
    );
  } else {
    cureentData.fileNameReal = cureentData.fileName;
    cureentData.fileSuffix = "";
  }
  editing.value = true;
  nextTick(() => {
    editNameRef.value.focus();
  });
};

//多选 批量选择
const selectFileIdList = ref([]);
const selectFileList = ref([]);
const rowSelected = (rows) => {
  selectFileList.value = rows;
  selectFileIdList.value = [];
  rows.forEach((item) => {
    selectFileIdList.value.push(item.fileId);
  });
};

//删除文件
const delFile = (row) => {
  proxy.Confirm(
    `你确定要删除【${row.fileName}】吗？删除的文件可在10天内通过回收站还原`,
    async () => {
      let result = await proxy.Request({
        url: api.delFile,
        params: {
          fileIds: row.fileId,
        },
      });
      if (!result) {
        return;
      }
      loadDataList();
    }
  );
};
//批量删除
const delFileBatch = () => {
  if (selectFileIdList.value.length == 0) {
    return;
  }
  proxy.Confirm(
    `你确定要删除这些文件吗？删除的文件可在10天内通过回收站还原`,
    async () => {
      let result = await proxy.Request({
        url: api.delFile,
        params: {
          fileIds: selectFileIdList.value.join(","),
        },
      });
      if (!result) {
        return;
      }
      loadDataList();
    }
  );
};

//移动目录
const folderSelectRef = ref();
const currentMoveFile = ref({});
const moveFolder = (data) => {
  currentMoveFile.value = data;
  folderSelectRef.value.showFolderDialog(data.fileId);
};

//批量移动
const moveFolderBatch = () => {
  currentMoveFile.value = {};
  //批量移动如果选择的是文件夹，那么要讲文件夹也过滤
  const excludeFileIdList = [currentFolder.value.fileId];
  selectFileList.value.forEach((item) => {
    if (item.folderType == 1) {
      excludeFileIdList.push(item.fileId);
    }
  });
  folderSelectRef.value.showFolderDialog(excludeFileIdList.join(","));
};

const moveFolderDone = async (folderId) => {
  if (
    currentMoveFile.value.filePid === folderId ||
    currentFolder.value.fileId == folderId
  ) {
    proxy.Message.warning("文件正在当前目录，无需移动");
    return;
  }
  let filedIdsArray = [];
  if (currentMoveFile.value.fileId) {
    filedIdsArray.push(currentMoveFile.value.fileId);
  } else {
    filedIdsArray = filedIdsArray.concat(selectFileIdList.value);
  }
  let result = await proxy.Request({
    url: api.changeFileFolder,
    params: {
      fileIds: filedIdsArray.join(","),
      filePid: folderId,
    },
  });
  if (!result) {
    return;
  }
  folderSelectRef.value.close();
  loadDataList();
};

const previewRef = ref();
const navigationRef = ref();
const preview = (data) => {
  if (data.folderType == 1) {
    //openFolder(data);
    navigationRef.value.openFolder(data);
    return;
  }
  if (data.status != 2) {
    proxy.Message.warning("文件正在转码中，无法预览");
    return;
  }
  previewRef.value.showPreview(data, 0);
};

//目录
const navChange = (data) => {
  const { curFolder, categoryId } = data;
  currentFolder.value = curFolder;
  showLoading.value = true;
  category.value = categoryId;
  loadDataList();
};

//下载文件
const download = async (row) => {
  let result = await proxy.Request({
    url: api.createDownloadUrl + "/" + row.fileId,
  });
  if (!result) {
    return;
  }
  window.location.href = api.download + "/" + result.data;
};

//分享
const shareRef = ref();
const share = (row) => {
  shareRef.value.show(row);
};
</script>

<style lang="scss" scoped>
.main-container {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
  
  .top {
    padding: 20px;
    border-bottom: 1px solid #eee;

    .top-op {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;

      .action-btn {
        height: 40px;
        border-radius: 8px;
        padding: 0 16px;
        display: flex;
        align-items: center;
        gap: 6px;
        transition: all 0.3s;
        border: none;

        &:hover {
          transform: translateY(-2px);
        }

        .iconfont {
          font-size: 16px;
        }

        &.upload-btn {
          background: #5138ee;
          
          &:hover {
            background: #4530d1;
          }
        }

        &.folder-btn {
          background: #67c23a;
          
          &:hover {
            background: #529b2e;
          }
        }

        &.delete-btn {
          background: #f56c6c;
          
          &:hover {
            background: #e64242;
          }

          &:disabled {
            background: #fab6b6;
          }
        }

        &.move-btn {
          background: #e6a23c;
          
          &:hover {
            background: #d48b1c;
          }

          &:disabled {
            background: #f3d19e;
          }
        }
      }

      .search-panel {
        flex: 1;
        max-width: 300px;

        .search-input {
          :deep(.el-input__wrapper) {
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);

            &:hover, &:focus {
              box-shadow: 0 2px 8px rgba(81, 56, 238, 0.15);
            }
          }

          .icon-search {
            cursor: pointer;
            color: #666;
            
            &:hover {
              color: #5138ee;
            }
          }
        }
      }

      .refresh-btn {
        width: 40px;
        height: 40px;
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.3s;
        color: #666;

        &:hover {
          background: #f3f4f6;
          color: #5138ee;
        }

        .iconfont {
          font-size: 20px;
        }
      }
    }
  }

  .file-list {
    padding: 20px;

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
          cursor: pointer;
          color: #333;

          &:hover {
            color: #5138ee;
          }
        }

        .transfer-status {
          margin-left: 8px;
          padding: 2px 8px;
          border-radius: 4px;
          font-size: 12px;
          background: #e6a23c;
          color: #fff;

          &.transfer-fail {
            background: #f56c6c;
          }
        }
      }

      .edit-panel {
        flex: 1;
        display: flex;
        align-items: center;
        gap: 8px;

        .edit-input {
          :deep(.el-input__wrapper) {
            border-radius: 8px;
          }
        }

        .iconfont {
          cursor: pointer;
          font-size: 18px;

          &.icon-right1 {
            color: #67c23a;

            &.not-allow {
              color: #999;
              cursor: not-allowed;
            }
          }

          &.icon-error {
            color: #f56c6c;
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

          &.share-btn {
            color: #5138ee;
            
            &:hover {
              background: #eef9fe;
            }
          }

          &.download-btn {
            color: #67c23a;
            
            &:hover {
              background: #f0f9eb;
            }
          }

          &.delete-btn {
            color: #f56c6c;
            
            &:hover {
              background: #fef0f0;
            }
          }

          &.rename-btn {
            color: #409eff;
            
            &:hover {
              background: #ecf5ff;
            }
          }

          &.move-btn {
            color: #e6a23c;
            
            &:hover {
              background: #fdf6ec;
            }
          }
        }
      }

      &:hover .op {
        opacity: 1;
      }
    }
  }

  .no-data {
    padding: 60px 20px;
    text-align: center;

    .no-data-inner {
      .tips {
        color: #666;
        margin: 20px 0 30px;
      }

      .op-list {
        display: flex;
        justify-content: center;
        gap: 40px;

        .op-item {
          width: 120px;
          height: 120px;
          border-radius: 12px;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          cursor: pointer;
          transition: all 0.3s;
          color: #666;

          &:hover {
            transform: translateY(-5px);
            color: #5138ee;
            background: #f8f9ff;
          }

          div {
            margin-top: 12px;
            font-size: 14px;
          }
        }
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