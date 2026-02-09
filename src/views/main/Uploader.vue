<template>
  <div class="uploader-panel">
    <div class="uploader-header">
      <div class="title">
        <span class="main-title">上传任务</span>
        <span class="sub-title">（仅展示本次上传任务）</span>
      </div>
    </div>

    <div class="file-list">
      <div v-for="(item, index) in fileList" :key="item.uid" class="file-item">
        <div class="upload-content">
          <div class="file-info">
            <div class="file-name" :title="item.fileName">
              {{ item.fileName }}
            </div>
            <div class="progress">
              <el-progress
                :percentage="item.uploadProgress"
                :status="getProgressStatus(item)"
                v-if="shouldShowProgress(item)"
              />
            </div>
            <div class="upload-status">
              <span
                :class="['iconfont', 'icon-' + STATUS[item.status].icon]"
                :style="{ color: STATUS[item.status].color }"
              ></span>
              <span
                class="status-text"
                :style="{ color: STATUS[item.status].color }"
              >
                {{ item.status == "fail" ? item.errorMsg : STATUS[item.status].desc }}
              </span>
              <span
                class="upload-info"
                v-if="item.status == STATUS.uploading.value"
              >
                {{ proxy.Utils.size2Str(item.uploadSize) }}/{{
                  proxy.Utils.size2Str(item.totalSize)
                }}
              </span>
            </div>
          </div>

          <div class="operation">
            <!-- MD5计算进度 -->
            <el-progress
              type="circle"
              :width="46"
              :percentage="item.md5Progress"
              v-if="item.status == STATUS.init.value"
            />
            
            <div class="op-buttons">
              <!-- 上传/暂停按钮 -->
              <span v-if="item.status === STATUS.uploading.value">
                <icon
                  :width="28"
                  class="op-btn upload"
                  iconName="upload"
                  v-if="item.pause"
                  title="继续上传"
                  @click="startUpload(item.uid)"
                ></icon>
                <icon
                  :width="28"
                  class="op-btn pause"
                  iconName="pause"
                  title="暂停"
                  @click="pauseUpload(item.uid)"
                  v-else
                ></icon>
              </span>

              <!-- 删除按钮 -->
              <icon
                :width="28"
                class="op-btn delete"
                iconName="del"
                title="删除"
                v-if="showDeleteButton(item)"
                @click="delUpload(item.uid, index)"
              ></icon>

              <!-- 清除按钮 -->
              <icon
                :width="28"
                class="op-btn clean"
                iconName="clean"
                title="清除"
                v-if="showCleanButton(item)"
                @click="delUpload(item.uid, index)"
              ></icon>
            </div>
          </div>
        </div>
      </div>

      <!-- 空状态 -->
      <div v-if="fileList.length == 0" class="empty-state">
        <NoData msg="暂无上传任务"></NoData>
      </div>
    </div>
  </div>
</template>

<script setup>
import {
  getCurrentInstance,
  onMounted,
  reactive,
  ref,
  watch,
  nextTick,
} from "vue";
import SparkMD5 from "spark-md5";
const { proxy } = getCurrentInstance();

const api = {
  upload: "/file/uploadFile",
  check: "/file/upload/check" // 新增：查询已上传分片
};

const STATUS = {
  emptyfile: {
    value: "emptyfile",
    desc: "文件为空",
    color: "#F75000",
    icon: "close",
  },
  fail: {
    value: "fail",
    desc: "上传失败",
    color: "#F75000",
    icon: "close",
  },
  init: {
    value: "init",
    desc: "解析中",
    color: "#e6a23c",
    icon: "clock",
  },
  uploading: {
    value: "uploading",
    desc: "上传中",
    color: "#409eff",
    icon: "upload",
  },
  upload_finish: {
    value: "upload_finish",
    desc: "上传完成",
    color: "#67c23a",
    icon: "ok",
  },
  upload_seconds: {
    value: "upload_seconds",
    desc: "秒传",
    color: "#67c23a",
    icon: "ok",
  },
};

const chunkSize = 1024 * 512;
const fileList = ref([]);
const delList = ref([]);

// 断点续传辅助：持久化 fileId，让刷新/重开也能继续
const getFileKey = (fileItem) => `easypan:${fileItem.md5}:${fileItem.fileName}:${fileItem.totalSize}`;
const chunkByteSize = (idx, fileSize) => {
  const start = idx * chunkSize;
  const end = Math.min(fileSize, start + chunkSize);
  return end - start;
};
const sumUploadedBytes = (uploadedSet, fileSize) => {
  let sum = 0;
  for (let i of uploadedSet) sum += chunkByteSize(i, fileSize);
  return sum;
};
const fetchUploadedChunks = async (fileId) => {
  const res = await proxy.Request({
    url: api.check,
    showLoading: false,
    params: { fileId }
  });
  return new Set((res && res.data) ? res.data : []);
};

const addFile = async (file, filePid) => {
  const fileItem = {
    file: file,
    //文件UID
    uid: file.uid,
    //md5进度
    md5Progress: 0,
    //md5值
    md5: null,
    //文件名
    fileName: file.name,
    //上传状态
    status: STATUS.init.value,
    //已上传大小
    uploadSize: 0,
    //文件总大小
    totalSize: file.size,
    //进度
    uploadProgress: 0,
    //暂停
    pause: false,
    //当前分片
    chunkIndex: 0,
    //父级ID
    filePid: filePid,
    //错误信息
    errorMsg: null,
    // fileId（断点续传用）
    fileId: null
  };
  //加入文件
  fileList.value.unshift(fileItem);
  if (fileItem.totalSize == 0) {
    fileItem.status = STATUS.emptyfile.value;
    return;
  }
  //文件MD5
  let md5FileUid = await computeMD5(fileItem);
  if (md5FileUid == null) {
    return;
  }
  uploadFile(md5FileUid);
};
defineExpose({ addFile });

//开始上传
const startUpload = (uid) => {
  let currentFile = getFileByUid(uid);
  currentFile.pause = false;
  uploadFile(uid, currentFile.chunkIndex);
};
//暂停上传
const pauseUpload = (uid) => {
  let currentFile = getFileByUid(uid);
  currentFile.pause = true;
};
//删除文件
const delUpload = (uid, index) => {
  delList.value.push(uid);
  fileList.value.splice(index, 1);
};

const emit = defineEmits(["uploadCallback"]);
const uploadFile = async (uid, chunkIndex) => {
  chunkIndex = (chunkIndex || chunkIndex === 0) ? chunkIndex : 0;

  let currentFile = getFileByUid(uid);
  const file = currentFile.file;
  const fileSize = currentFile.totalSize;
  const chunks = Math.ceil(fileSize / chunkSize);

  // 1) 优先从本地缓存取 fileId（断点恢复）
  if (!currentFile.fileId) {
    const cachedId = localStorage.getItem(getFileKey(currentFile));
    if (cachedId) currentFile.fileId = cachedId;
  }

  // 2) 查询已上传分片集合
  let uploadedSet = new Set();
  if (currentFile.fileId) {
    uploadedSet = await fetchUploadedChunks(currentFile.fileId);
  }

  // 3) 初始化进度
  currentFile.uploadSize = sumUploadedBytes(uploadedSet, fileSize);
  currentFile.uploadProgress = Math.floor((currentFile.uploadSize / fileSize) * 100);

  // 4) 找到起始分片（缺失的第一个）
  const startIndex = (() => {
    for (let i = chunkIndex; i < chunks; i++) if (!uploadedSet.has(i)) return i;
    return chunks;
  })();

  for (let i = startIndex; i < chunks; i++) {
    // 删除/暂停
    let delIndex = delList.value.indexOf(uid);
    if (delIndex != -1) {
      delList.value.splice(delIndex, 1);
      break;
    }
    currentFile = getFileByUid(uid);
    if (currentFile.pause) {
      currentFile.chunkIndex = i;
      break;
    }

    // 已有则跳过
    if (uploadedSet.has(i)) {
      currentFile.chunkIndex = i;
      continue;
    }

    let start = i * chunkSize;
    let end = start + chunkSize >= fileSize ? fileSize : start + chunkSize;
    let chunkFile = file.slice(start, end);

    let uploadResult = await proxy.Request({
      url: api.upload,
      showLoading: false,
      dataType: "file",
      params: {
        file: chunkFile,
        fileName: file.name,
        fileMd5: currentFile.md5,
        chunkIndex: i,
        chunks: chunks,
        fileId: currentFile.fileId, // 可能为空，后端会生成
        filePid: currentFile.filePid,
      },
      showError: false,
      errorCallback: (errorMsg) => {
        currentFile.status = STATUS.fail.value;
        currentFile.errorMsg = errorMsg;
      },
      uploadProgressCallback: (event) => {
        let loaded = event.loaded;
        if (loaded > (end - start)) loaded = (end - start);
        currentFile.uploadSize = sumUploadedBytes(uploadedSet, fileSize) + loaded;
        currentFile.uploadProgress = Math.floor(
          (currentFile.uploadSize / fileSize) * 100
        );
      },
    });
    if (uploadResult == null) {
      break;
    }

    // 首片后拿到 fileId，落本地缓存（断点续传关键）
    if (!currentFile.fileId && uploadResult.data && uploadResult.data.fileId) {
      currentFile.fileId = uploadResult.data.fileId;
      localStorage.setItem(getFileKey(currentFile), currentFile.fileId);
    }

    currentFile.status = STATUS[uploadResult.data.status].value;
    currentFile.chunkIndex = i;

    // 标记本分片完成，推进累计
    uploadedSet.add(i);
    currentFile.uploadSize = sumUploadedBytes(uploadedSet, fileSize);
    currentFile.uploadProgress = Math.floor(
      (currentFile.uploadSize / fileSize) * 100
    );

    // 完成态：清理本地缓存 fileId
    if (
      uploadResult.data.status == STATUS.upload_seconds.value ||
      uploadResult.data.status == STATUS.upload_finish.value
    ) {
      currentFile.uploadProgress = 100;
      localStorage.removeItem(getFileKey(currentFile));
      emit("uploadCallback");
      break;
    }
  }
};

const computeMD5 = (fileItem) => {
  let file = fileItem.file;
  let blobSlice =
    File.prototype.slice ||
    File.prototype.mozSlice ||
    File.prototype.webkitSlice;
  let chunks = Math.ceil(file.size / chunkSize);
  let currentChunk = 0;
  let spark = new SparkMD5.ArrayBuffer();
  let fileReader = new FileReader();
  let time = new Date().getTime();

  let loadNext = () => {
    let start = currentChunk * chunkSize;
    let end = start + chunkSize >= file.size ? file.size : start + chunkSize;
    fileReader.readAsArrayBuffer(blobSlice.call(file, start, end));
  };

  loadNext();
  return new Promise((resolve, reject) => {
    let resultFile = getFileByUid(file.uid);
    fileReader.onload = (e) => {
      spark.append(e.target.result);
      currentChunk++;
      if (currentChunk < chunks) {
        let percent = Math.floor((currentChunk / chunks) * 100);
        resultFile.md5Progress = percent;
        loadNext();
      } else {
        let md5 = spark.end();
        spark.destroy();
        resultFile.md5Progress = 100;
        resultFile.status = STATUS.uploading.value;
        resultFile.md5 = md5;
        resolve(fileItem.uid);
      }
    };
    fileReader.onerror = () => {
      resultFile.md5Progress = -1;
      resultFile.status = STATUS.fail.value;
      resolve(fileItem.uid);
    };
  }).catch((error) => {
    return null;
  });
};

//获取文件
const getFileByUid = (uid) => {
  let file = fileList.value.find((item) => {
    return item.file.uid === uid;
  });
  return file;
};

// 新增辅助方法
const getProgressStatus = (item) => {
  if (item.status === STATUS.fail.value) return 'exception';
  if (item.status === STATUS.upload_finish.value || item.status === STATUS.upload_seconds.value) return 'success';
  return '';
};

const shouldShowProgress = (item) => {
  return item.status == STATUS.uploading.value ||
         item.status == STATUS.upload_seconds.value ||
         item.status == STATUS.upload_finish.value;
};

const showDeleteButton = (item) => {
  return item.status != STATUS.init.value &&
         item.status != STATUS.upload_finish.value &&
         item.status != STATUS.upload_seconds.value;
};

const showCleanButton = (item) => {
  return item.status == STATUS.upload_finish.value ||
         item.status == STATUS.upload_seconds.value;
};
</script>

<style lang="scss" scoped>
.uploader-panel {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  height: 100%;
  display: flex;
  flex-direction: column;

  .uploader-header {
    padding: 16px 20px;
    border-bottom: 1px solid #eee;

    .title {
      display: flex;
      align-items: center;
      gap: 8px;

      .main-title {
        font-size: 16px;
        font-weight: 500;
        color: #333;
      }

      .sub-title {
        font-size: 13px;
        color: #999;
      }
    }
  }

  .file-list {
    flex: 1;
    overflow-y: auto;
    padding: 12px;

    .file-item {
      background: #f8f9ff;
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 12px;
      transition: all 0.3s;

      &:hover {
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
      }

      .upload-content {
        display: flex;
        justify-content: space-between;
        gap: 20px;

        .file-info {
          flex: 1;
          min-width: 0;

          .file-name {
            font-size: 14px;
            color: #333;
            margin-bottom: 12px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
          }

          .progress {
            margin-bottom: 8px;

            :deep(.el-progress-bar__outer) {
              border-radius: 4px;
              background-color: #e9ecef;
            }

            :deep(.el-progress-bar__inner) {
              border-radius: 4px;
              background-color: #5138ee;
              transition: all 0.3s;
            }
          }

          .upload-status {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 13px;

            .iconfont {
              font-size: 16px;
            }

            .upload-info {
              color: #666;
              margin-left: 8px;
            }
          }
        }

        .operation {
          display: flex;
          align-items: center;
          gap: 16px;

          :deep(.el-progress-circle) {
            .el-progress__text {
              color: #5138ee;
              font-size: 12px;
            }
          }

          .op-buttons {
            display: flex;
            gap: 8px;

            .op-btn {
              width: 32px;
              height: 32px;
              border-radius: 6px;
              display: flex;
              align-items: center;
              justify-content: center;
              cursor: pointer;
              transition: all 0.3s;

              &:hover {
                transform: translateY(-2px);
              }

              &.upload {
                color: #5138ee;
                background: #eef9fe;

                &:hover {
                  background: #5138ee;
                  color: #fff;
                }
              }

              &.pause {
                color: #e6a23c;
                background: #fdf6ec;

                &:hover {
                  background: #e6a23c;
                  color: #fff;
                }
              }

              &.delete {
                color: #f56c6c;
                background: #fef0f0;

                &:hover {
                  background: #f56c6c;
                  color: #fff;
                }
              }

              &.clean {
                color: #67c23a;
                background: #f0f9eb;

                &:hover {
                  background: #67c23a;
                  color: #fff;
                }
              }
            }
          }
        }
      }
    }

    .empty-state {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #999;
      font-size: 14px;
    }
  }
}
</style>