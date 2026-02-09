<template>
  <div class="recycle-container">
    <!-- 顶部操作栏 -->
    <div class="top">
      <div class="top-op">
        <el-button
          type="success"
          :disabled="selectFileIdList.length == 0"
          @click="revertBatch"
          class="action-btn revert-btn"
        >
          <span class="iconfont icon-revert"></span>
          还原
        </el-button>
        <el-button
          type="danger"
          :disabled="selectFileIdList.length == 0"
          @click="delBatch"
          class="action-btn delete-btn"
        >
          <span class="iconfont icon-del"></span>
          彻底删除
        </el-button>
      </div>
    </div>

    <!-- 文件列表 -->
    <div class="file-list">
      <Table
        :columns="columns"
        :showPagination="true"
        :dataSource="tableData"
        :fetch="loadDataList"
        :options="tableOptions"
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
              <span>{{ row.fileName }}</span>
            </span>

            <!-- 操作按钮 -->
            <span class="op">
              <template v-if="row.showOp && row.fileId">
                <span class="op-btn revert-btn" @click="revert(row)">
                  <i class="iconfont icon-revert"></i>
                  还原
                </span>
                <span class="op-btn delete-btn" @click="delFile(row)">
                  <i class="iconfont icon-del"></i>
                  彻底删除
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

    <!-- 空状态 -->
    <div class="empty-state" v-if="!tableData.list || tableData.list.length === 0">
      <div class="empty-inner">
        <Icon iconName="no_data" :width="120" fit="fill"></Icon>
        <div class="tips">回收站是空的</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, getCurrentInstance, nextTick } from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();

const api = {
  loadDataList: "/recycle/loadRecycleList",
  delFile: "/recycle/delFile",
  recoverFile: "/recycle/recoverFile",
};

//列表
const columns = [
  {
    label: "文件名",
    prop: "fileName",
    scopedSlots: "fileName",
  },
  {
    label: "删除时间",
    prop: "recoveryTime",
    width: 200,
  },
  {
    label: "大小",
    prop: "fileSize",
    scopedSlots: "fileSize",
    width: 200,
  },
];
//列表
const tableData = ref({});
const tableOptions = {
  extHeight: 20,
  selectType: "checkbox",
};
const loadDataList = async () => {
  let params = {
    pageNo: tableData.value.pageNo,
    pageSize: tableData.value.pageSize,
  };
  if (params.category !== "all") {
    delete params.filePid;
  }
  let result = await proxy.Request({
    url: api.loadDataList,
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

const selectFileIdList = ref([]);
const rowSelected = (rows) => {
  selectFileIdList.value = [];
  rows.forEach((item) => {
    selectFileIdList.value.push(item.fileId);
  });
};

//恢复
const revert = (row) => {
  proxy.Confirm(`你确定要还原【${row.fileName}】吗？`, async () => {
    let result = await proxy.Request({
      url: api.recoverFile,
      params: {
        fileIds: row.fileId,
      },
    });
    if (!result) {
      return;
    }
    loadDataList();
  });
};

const revertBatch = () => {
  if (selectFileIdList.value.length == 0) {
    return;
  }
  proxy.Confirm(`你确定要还原这些文件吗？`, async () => {
    let result = await proxy.Request({
      url: api.recoverFile,
      params: {
        fileIds: selectFileIdList.value.join(","),
      },
    });
    if (!result) {
      return;
    }
    loadDataList();
  });
};
//删除文件
const emit = defineEmits(["reload"]);
const delFile = (row) => {
  proxy.Confirm(`你确定要删除【${row.fileName}】？`, async () => {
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
    emit("reload");
  });
};

const delBatch = (row) => {
  if (selectFileIdList.value.length == 0) {
    return;
  }
  proxy.Confirm(`你确定要删除选中的文件?删除将无法恢复`, async () => {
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
    emit("reload");
  });
};
</script>

<style lang="scss" scoped>
.recycle-container {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
  height: 100%;
  display: flex;
  flex-direction: column;

  .top {
    padding: 20px;
    border-bottom: 1px solid #eee;

    .top-op {
      display: flex;
      align-items: center;
      gap: 12px;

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

        &.revert-btn {
          background: #67c23a;
          
          &:hover {
            background: #529b2e;
          }

          &:disabled {
            background: #b3e19d;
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
      }
    }
  }

  .file-list {
    flex: 1;
    padding: 20px;
    overflow-y: auto;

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
        color: #333;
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

          &.revert-btn {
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

  .empty-state {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;

    .empty-inner {
      text-align: center;

      .tips {
        color: #666;
        margin-top: 20px;
        font-size: 14px;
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