<template>
  <div class="share-container">
    <!-- 顶部操作栏 -->
    <div class="top">
      <div class="top-op">
        <el-button
          type="danger"
          :disabled="selectIdList.length == 0"
          @click="cancelShareBatch"
          class="action-btn cancel-btn"
        >
          <span class="iconfont icon-cancel"></span>
          取消分享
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
                <span class="op-btn copy-btn" @click="copy(row)">
                  <i class="iconfont icon-link"></i>
                  复制链接
                </span>
                <span class="op-btn cancel-btn" @click="cancelShare(row)">
                  <i class="iconfont icon-cancel"></i>
                  取消分享
                </span>
              </template>
            </span>
          </div>
        </template>

        <template #expireTime="{ index, row }">
          <span class="expire-time" :class="{ 'permanent': row.validType == 3 }">
            {{ row.validType == 3 ? "永久" : row.expireTime }}
          </span>
        </template>
      </Table>
    </div>

    <!-- 空状态 -->
    <div class="empty-state" v-if="!tableData.list || tableData.list.length === 0">
      <div class="empty-inner">
        <Icon iconName="no_data" :width="120" fit="fill"></Icon>
        <div class="tips">暂无分享文件</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import useClipboard from "vue-clipboard3";
const { toClipboard } = useClipboard();
import { ref, reactive, getCurrentInstance, watch } from "vue";
import { useRouter, useRoute } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();

const api = {
  loadDataList: "/share/loadShareList",
  cancelShare: "/share/cancelShare",
};

const shareUrl = ref(document.location.origin + "/share/");

//列表
const columns = [
  {
    label: "文件名",
    prop: "fileName",
    scopedSlots: "fileName",
  },
  {
    label: "分享时间",
    prop: "shareTime",
    width: 200,
  },
  {
    label: "失效时间",
    prop: "expireTime",
    scopedSlots: "expireTime",
    width: 200,
  },
  {
    label: "浏览次数",
    prop: "showCount",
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

//复制链接
const copy = async (data) => {
  await toClipboard(
    `链接:${shareUrl.value}${data.shareId} 提取码: ${data.code}`
  );
  proxy.Message.success("复制成功");
};

//多选 批量选择
const selectIdList = ref([]);
const rowSelected = (rows) => {
  selectIdList.value = [];
  rows.forEach((item) => {
    selectIdList.value.push(item.shareId);
  });
};

//取消分享
const cancelShareIdList = ref([]);
const cancelShareBatch = () => {
  if (selectIdList.value.length == 0) {
    return;
  }
  cancelShareIdList.value = selectIdList.value;
  cancelShareDone();
};

const cancelShare = (row) => {
  cancelShareIdList.value = [row.shareId];
  cancelShareDone();
};

const cancelShareDone = async () => {
  proxy.Confirm(`你确定要取消分享吗？`, async () => {
    let result = await proxy.Request({
      url: api.cancelShare,
      params: {
        shareIds: cancelShareIdList.value.join(","),
      },
    });
    if (!result) {
      return;
    }
    proxy.Message.success("取消分享成功");
    loadDataList();
  });
};
</script>

<style lang="scss" scoped>
.share-container {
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

        &.cancel-btn {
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

          &.copy-btn {
            color: #5138ee;
            
            &:hover {
              background: #eef9fe;
            }
          }

          &.cancel-btn {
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

    .expire-time {
      color: #666;
      
      &.permanent {
        color: #67c23a;
      }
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