---
title: "上传图片/视频"
description: "上传图片或视频到相册"
layout: "simple"
---

<script src="https://cdn.jsdelivr.net/npm/sortablejs@1.15.0/Sortable.min.js"></script>

<style>
.upload-tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.upload-tab {
  padding: 10px 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
  cursor: pointer;
  background: #f5f5f5;
  font-size: 14px;
}
.upload-tab.active {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}
.upload-tab[data-type="video"].active {
  background: #2196F3;
  border-color: #2196F3;
}
.upload-panel {
  display: none;
}
.upload-panel.active {
  display: block;
}
.preview-item {
  position: relative;
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: 8px;
  cursor: grab;
  transition: transform 0.2s, box-shadow 0.2s;
}
.preview-item:hover {
  transform: scale(1.02);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.preview-item.sortable-ghost {
  opacity: 0.4;
}
.preview-item img, .preview-item video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
}
.preview-item .order-badge {
  position: absolute;
  top: 5px;
  left: 5px;
  width: 24px;
  height: 24px;
  background: #4CAF50;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
}
.preview-item .delete-btn {
  position: absolute;
  top: 5px;
  right: 5px;
  width: 24px;
  height: 24px;
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  opacity: 0;
  transition: opacity 0.2s;
}
.preview-item:hover .delete-btn {
  opacity: 1;
}
.preview-item .video-icon {
  position: absolute;
  bottom: 5px;
  left: 5px;
  background: rgba(0,0,0,0.6);
  color: white;
  padding: 2px 6px;
  border-radius: 3px;
  font-size: 12px;
}
.sort-hint {
  text-align: center;
  color: #888;
  font-size: 14px;
  margin-top: 10px;
  display: none;
}
.progress-container {
  display: none;
  margin-top: 15px;
}
.progress-bar {
  width: 100%;
  height: 20px;
  background: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4CAF50, #8BC34A);
  border-radius: 10px;
  transition: width 0.3s ease;
  width: 0%;
}
.progress-fill.video {
  background: linear-gradient(90deg, #2196F3, #03A9F4);
}
.progress-text {
  text-align: center;
  margin-top: 8px;
  font-size: 14px;
  color: #666;
}
</style>

<div id="upload-container" style="max-width: 800px; margin: 0 auto; padding: 20px;">
  <div id="album-select" style="margin-bottom: 20px;">
    <label for="album-name" style="display: block; margin-bottom: 8px; font-weight: bold;">相册名称：</label>
    <input type="text" id="album-name" placeholder="输入相册名称（如：2024旅行）"
           style="width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 5px; font-size: 14px; box-sizing: border-box;">
  </div>

  <div class="upload-tabs">
    <div class="upload-tab active" data-type="image">上传图片</div>
    <div class="upload-tab" data-type="video">上传视频</div>
  </div>

  <!-- 图片上传面板 -->
  <div id="image-panel" class="upload-panel active">
    <div id="image-drop-zone" style="border: 2px dashed #ccc; border-radius: 10px; padding: 40px; text-align: center; cursor: pointer;">
      <p style="font-size: 18px; margin-bottom: 10px;">拖拽图片到这里，或点击选择图片</p>
      <p style="color: #888; font-size: 14px;">支持 JPG、PNG、GIF、WebP 格式</p>
      <input type="file" id="image-input" multiple accept="image/*" style="display: none;">
    </div>
    <p id="image-sort-hint" class="sort-hint">拖拽可调整顺序，点击右上角 X 可删除</p>
    <div id="image-preview" style="margin-top: 20px; display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px;"></div>
    <button id="image-upload-btn" style="display: none; margin-top: 20px; width: 100%; padding: 12px; background: #4CAF50; color: white; border: none; border-radius: 5px; font-size: 16px; cursor: pointer;">
      上传图片
    </button>
    <div id="image-progress" class="progress-container">
      <div class="progress-bar"><div class="progress-fill"></div></div>
      <div class="progress-text">准备上传...</div>
    </div>
  </div>

  <!-- 视频上传面板 -->
  <div id="video-panel" class="upload-panel">
    <div id="video-drop-zone" style="border: 2px dashed #ccc; border-radius: 10px; padding: 40px; text-align: center; cursor: pointer;">
      <p style="font-size: 18px; margin-bottom: 10px;">拖拽视频到这里，或点击选择视频</p>
      <p style="color: #888; font-size: 14px;">支持 MP4、WebM、MOV、AVI、MKV 格式</p>
      <input type="file" id="video-input" multiple accept="video/*" style="display: none;">
    </div>
    <p id="video-sort-hint" class="sort-hint">拖拽可调整顺序，点击右上角 X 可删除</p>
    <div id="video-preview" style="margin-top: 20px; display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px;"></div>
    <button id="video-upload-btn" style="display: none; margin-top: 20px; width: 100%; padding: 12px; background: #2196F3; color: white; border: none; border-radius: 5px; font-size: 16px; cursor: pointer;">
      上传视频
    </button>
    <div id="video-progress" class="progress-container">
      <div class="progress-bar"><div class="progress-fill video"></div></div>
      <div class="progress-text">准备上传...</div>
    </div>
  </div>

  <div id="status" style="margin-top: 15px; text-align: center;"></div>
</div>

<script>
const albumNameInput = document.getElementById('album-name');
const statusDiv = document.getElementById('status');

// Tab 切换
document.querySelectorAll('.upload-tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.upload-tab').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.upload-panel').forEach(p => p.classList.remove('active'));
    tab.classList.add('active');
    document.getElementById(tab.dataset.type + '-panel').classList.add('active');
  });
});

// 图片上传
const imageDropZone = document.getElementById('image-drop-zone');
const imageInput = document.getElementById('image-input');
const imagePreview = document.getElementById('image-preview');
const imageUploadBtn = document.getElementById('image-upload-btn');
const imageSortHint = document.getElementById('image-sort-hint');
let selectedImages = [];
let imageSortable = null;

function initImageSortable() {
  if (imageSortable) return;
  imageSortable = new Sortable(imagePreview, {
    animation: 150,
    ghostClass: 'sortable-ghost',
    onEnd: function() {
      const items = imagePreview.querySelectorAll('.preview-item');
      const newFiles = [];
      items.forEach((item) => {
        const index = parseInt(item.dataset.index);
        newFiles.push(selectedImages[index]);
      });
      selectedImages = newFiles;
      updateImageIndices();
    }
  });
}

function updateImageIndices() {
  const items = imagePreview.querySelectorAll('.preview-item');
  items.forEach((item, i) => {
    item.dataset.index = i;
    item.querySelector('.order-badge').textContent = i + 1;
  });
}

imageDropZone.addEventListener('click', () => imageInput.click());
imageDropZone.addEventListener('dragover', (e) => { e.preventDefault(); imageDropZone.style.borderColor = '#4CAF50'; imageDropZone.style.background = '#f0fff0'; });
imageDropZone.addEventListener('dragleave', () => { imageDropZone.style.borderColor = '#ccc'; imageDropZone.style.background = 'transparent'; });
imageDropZone.addEventListener('drop', (e) => { e.preventDefault(); imageDropZone.style.borderColor = '#ccc'; imageDropZone.style.background = 'transparent'; handleImageFiles(e.dataTransfer.files); });
imageInput.addEventListener('change', (e) => handleImageFiles(e.target.files));

function handleImageFiles(files) {
  for (let file of files) {
    if (file.type.startsWith('image/')) {
      const index = selectedImages.length;
      selectedImages.push(file);
      showImagePreview(file, index);
    }
  }
  if (selectedImages.length > 0) {
    imageUploadBtn.style.display = 'block';
    imageSortHint.style.display = 'block';
    initImageSortable();
  }
}

function showImagePreview(file, index) {
  const reader = new FileReader();
  reader.onload = (e) => {
    const div = document.createElement('div');
    div.className = 'preview-item';
    div.dataset.index = index;
    div.innerHTML = `<span class="order-badge">${index + 1}</span><button class="delete-btn" onclick="deleteFile(this, 'image')">&times;</button><img src="${e.target.result}">`;
    imagePreview.appendChild(div);
  };
  reader.readAsDataURL(file);
}

imageUploadBtn.addEventListener('click', () => uploadFiles(selectedImages, 'images', imageUploadBtn, imagePreview, imageSortHint, () => { selectedImages = []; }));

// 视频上传
const videoDropZone = document.getElementById('video-drop-zone');
const videoInput = document.getElementById('video-input');
const videoPreview = document.getElementById('video-preview');
const videoUploadBtn = document.getElementById('video-upload-btn');
const videoSortHint = document.getElementById('video-sort-hint');
let selectedVideos = [];
let videoSortable = null;

function initVideoSortable() {
  if (videoSortable) return;
  videoSortable = new Sortable(videoPreview, {
    animation: 150,
    ghostClass: 'sortable-ghost',
    onEnd: function() {
      const items = videoPreview.querySelectorAll('.preview-item');
      const newFiles = [];
      items.forEach((item) => {
        const index = parseInt(item.dataset.index);
        newFiles.push(selectedVideos[index]);
      });
      selectedVideos = newFiles;
      updateVideoIndices();
    }
  });
}

function updateVideoIndices() {
  const items = videoPreview.querySelectorAll('.preview-item');
  items.forEach((item, i) => {
    item.dataset.index = i;
    item.querySelector('.order-badge').textContent = i + 1;
  });
}

videoDropZone.addEventListener('click', () => videoInput.click());
videoDropZone.addEventListener('dragover', (e) => { e.preventDefault(); videoDropZone.style.borderColor = '#2196F3'; videoDropZone.style.background = '#e3f2fd'; });
videoDropZone.addEventListener('dragleave', () => { videoDropZone.style.borderColor = '#ccc'; videoDropZone.style.background = 'transparent'; });
videoDropZone.addEventListener('drop', (e) => { e.preventDefault(); videoDropZone.style.borderColor = '#ccc'; videoDropZone.style.background = 'transparent'; handleVideoFiles(e.dataTransfer.files); });
videoInput.addEventListener('change', (e) => handleVideoFiles(e.target.files));

function handleVideoFiles(files) {
  for (let file of files) {
    if (file.type.startsWith('video/')) {
      const index = selectedVideos.length;
      selectedVideos.push(file);
      showVideoPreview(file, index);
    }
  }
  if (selectedVideos.length > 0) {
    videoUploadBtn.style.display = 'block';
    videoSortHint.style.display = 'block';
    initVideoSortable();
  }
}

function showVideoPreview(file, index) {
  const div = document.createElement('div');
  div.className = 'preview-item';
  div.dataset.index = index;
  const url = URL.createObjectURL(file);
  div.innerHTML = `<span class="order-badge">${index + 1}</span><button class="delete-btn" onclick="deleteFile(this, 'video')">&times;</button><video src="${url}" muted></video><span class="video-icon">VIDEO</span>`;
  videoPreview.appendChild(div);
}

videoUploadBtn.addEventListener('click', () => uploadFiles(selectedVideos, 'videos', videoUploadBtn, videoPreview, videoSortHint, () => { selectedVideos = []; }));

// 通用删除函数
function deleteFile(btn, type) {
  const item = btn.closest('.preview-item');
  const index = parseInt(item.dataset.index);
  if (type === 'image') {
    selectedImages.splice(index, 1);
    updateImageIndices();
    if (selectedImages.length === 0) { imageUploadBtn.style.display = 'none'; imageSortHint.style.display = 'none'; }
  } else {
    selectedVideos.splice(index, 1);
    updateVideoIndices();
    if (selectedVideos.length === 0) { videoUploadBtn.style.display = 'none'; videoSortHint.style.display = 'none'; }
  }
  item.remove();
}

// 通用上传函数
function uploadFiles(files, fieldName, btn, preview, hint, resetFn) {
  const albumName = albumNameInput.value.trim();
  if (!albumName) {
    statusDiv.innerHTML = '<span style="color: red;">请输入相册名称</span>';
    return;
  }

  const progressContainer = document.getElementById(fieldName === 'images' ? 'image-progress' : 'video-progress');
  const progressFill = progressContainer.querySelector('.progress-fill');
  const progressText = progressContainer.querySelector('.progress-text');

  btn.disabled = true;
  btn.textContent = '上传中...';
  statusDiv.innerHTML = '';
  progressContainer.style.display = 'block';
  progressFill.style.width = '0%';
  progressText.textContent = '准备上传...';

  const formData = new FormData();
  formData.append('album', albumName);
  let totalSize = 0;
  files.forEach((file, index) => {
    totalSize += file.size;
    const orderPrefix = String(index + 1).padStart(3, '0') + '_';
    const newFile = new File([file], orderPrefix + file.name, { type: file.type });
    formData.append(fieldName, newFile);
  });

  const xhr = new XMLHttpRequest();

  xhr.upload.addEventListener('progress', (e) => {
    if (e.lengthComputable) {
      const percent = Math.round((e.loaded / e.total) * 100);
      progressFill.style.width = percent + '%';
      const loadedMB = (e.loaded / 1024 / 1024).toFixed(2);
      const totalMB = (e.total / 1024 / 1024).toFixed(2);
      progressText.textContent = `上传中... ${percent}% (${loadedMB}MB / ${totalMB}MB)`;
    }
  });

  xhr.addEventListener('load', () => {
    if (xhr.status === 200) {
      try {
        const result = JSON.parse(xhr.responseText);
        if (result.success) {
          const type = fieldName === 'images' ? '图片' : '视频';
          progressFill.style.width = '100%';
          progressText.textContent = '上传完成！';
          statusDiv.innerHTML = `<span style="color: green;">上传成功！已保存 ${result.count} 个${type}到相册 "${albumName}"</span>`;
          resetFn();
          preview.innerHTML = '';
          btn.style.display = 'none';
          hint.style.display = 'none';
          setTimeout(() => { progressContainer.style.display = 'none'; }, 2000);
        } else {
          statusDiv.innerHTML = `<span style="color: red;">上传失败：${result.error}</span>`;
          progressContainer.style.display = 'none';
        }
      } catch (e) {
        statusDiv.innerHTML = '<span style="color: red;">上传失败：服务器响应错误</span>';
        progressContainer.style.display = 'none';
      }
    } else {
      statusDiv.innerHTML = '<span style="color: red;">上传失败：服务器错误</span>';
      progressContainer.style.display = 'none';
    }
    btn.disabled = false;
    btn.textContent = fieldName === 'images' ? '上传图片' : '上传视频';
  });

  xhr.addEventListener('error', () => {
    statusDiv.innerHTML = '<span style="color: red;">上传失败：请确保上传服务器正在运行 (python upload_server.py)</span>';
    progressContainer.style.display = 'none';
    btn.disabled = false;
    btn.textContent = fieldName === 'images' ? '上传图片' : '上传视频';
  });

  xhr.open('POST', 'http://localhost:5000/upload');
  xhr.send(formData);
}
</script>
