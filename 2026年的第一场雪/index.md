---
title: "2026年的第一场雪"
date: 2026-01-20T10:57:20+08:00
---

<style>
.media-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 8px;
  margin-bottom: 20px;
}
@media (max-width: 1200px) {
  .media-grid { grid-template-columns: repeat(4, 1fr); }
}
@media (max-width: 768px) {
  .media-grid { grid-template-columns: repeat(3, 1fr); }
}
@media (max-width: 480px) {
  .media-grid { grid-template-columns: repeat(2, 1fr); }
}
.media-item {
  position: relative;
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: 8px;
  cursor: pointer;
  background: #f0f0f0;
}
.media-item img, .media-item video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}
.media-item:hover img, .media-item:hover video {
  transform: scale(1.05);
}
.media-item .cover-btn {
  position: absolute;
  bottom: 5px;
  right: 5px;
  padding: 4px 8px;
  background: rgba(255,152,0,0.9);
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 11px;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.3s;
}
.media-item:hover .cover-btn {
  opacity: 1;
}
.media-item .cover-btn:hover {
  background: rgba(255,152,0,1);
}
.media-item.video-item .play-button {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 50px;
  height: 50px;
  background: rgba(0,0,0,0.6);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}
.media-item.video-item:hover .play-button {
  background: rgba(0,0,0,0.8);
}
.media-item.video-item .play-button svg {
  width: 24px;
  height: 24px;
  margin-left: 3px;
}
/* Lightbox */
.lightbox {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.95);
  z-index: 9999;
  align-items: center;
  justify-content: center;
}
.lightbox.active { display: flex; }
.lightbox-content {
  max-width: 90%;
  max-height: 90%;
  object-fit: contain;
}
.lightbox-close {
  position: absolute;
  top: 20px;
  right: 30px;
  font-size: 40px;
  color: white;
  cursor: pointer;
  z-index: 10000;
}
.lightbox-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-size: 50px;
  color: white;
  cursor: pointer;
  padding: 20px;
  user-select: none;
}
.lightbox-prev { left: 10px; }
.lightbox-next { right: 10px; }
</style>

<div class="media-grid">
    <div class="media-item video-item" onclick="openVideoPlayer(this)">
      <video src="001_2026-01-20_110405_483.mp4" muted preload="metadata"></video>
      <div class="play-button">
        <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
      </div>
    </div>
    <div class="media-item video-item" onclick="openVideoPlayer(this)">
      <video src="001_2026-01-20_111326_687.mp4" muted preload="metadata"></video>
      <div class="play-button">
        <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
      </div>
    </div>
    <div class="media-item" onclick="openLightbox(this)">
      <img src="001_snow.jpg" alt="001_snow.jpg" loading="lazy">
      <button class="cover-btn" onclick="event.stopPropagation(); setCover('001_snow.jpg')">设为封面</button>
    </div>
    <div class="media-item video-item" onclick="openVideoPlayer(this)">
      <video src="002_2026-01-20_111337_386.mp4" muted preload="metadata"></video>
      <div class="play-button">
        <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
      </div>
    </div>
    <div class="media-item" onclick="openLightbox(this)">
      <img src="002_snow.jpg" alt="002_snow.jpg" loading="lazy">
      <button class="cover-btn" onclick="event.stopPropagation(); setCover('002_snow.jpg')">设为封面</button>
    </div>
    <div class="media-item video-item" onclick="openVideoPlayer(this)">
      <video src="003_2026-01-20_111349_853.mp4" muted preload="metadata"></video>
      <div class="play-button">
        <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
      </div>
    </div>
    <div class="media-item" onclick="openLightbox(this)">
      <img src="003_snow.jpg" alt="003_snow.jpg" loading="lazy">
      <button class="cover-btn" onclick="event.stopPropagation(); setCover('003_snow.jpg')">设为封面</button>
    </div>
    <div class="media-item video-item" onclick="openVideoPlayer(this)">
      <video src="004_2026-01-20_111359_303.mp4" muted preload="metadata"></video>
      <div class="play-button">
        <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
      </div>
    </div>
    <div class="media-item" onclick="openLightbox(this)">
      <img src="004_snow.jpg" alt="004_snow.jpg" loading="lazy">
      <button class="cover-btn" onclick="event.stopPropagation(); setCover('004_snow.jpg')">设为封面</button>
    </div>
    <div class="media-item" onclick="openLightbox(this)">
      <img src="feature.jpg" alt="feature.jpg" loading="lazy">
      <button class="cover-btn" onclick="event.stopPropagation(); setCover('feature.jpg')">设为封面</button>
    </div>
</div>

<!-- Lightbox -->
<div id="lightbox" class="lightbox" onclick="closeLightbox(event)">
  <span class="lightbox-close" onclick="closeLightbox()">&times;</span>
  <span class="lightbox-nav lightbox-prev" onclick="navigateLightbox(-1, event)">&lt;</span>
  <span class="lightbox-nav lightbox-next" onclick="navigateLightbox(1, event)">&gt;</span>
  <img id="lightbox-img" class="lightbox-content" style="display:none;">
  <video id="lightbox-video" class="lightbox-content" controls style="display:none;"></video>
</div>

<script>
const mediaItems = document.querySelectorAll('.media-item');
let currentIndex = 0;

function openLightbox(el) {
  currentIndex = Array.from(mediaItems).indexOf(el);
  showLightboxContent();
  document.getElementById('lightbox').classList.add('active');
  document.body.style.overflow = 'hidden';
}

function openVideoPlayer(el) {
  openLightbox(el);
}

function showLightboxContent() {
  const item = mediaItems[currentIndex];
  const img = document.getElementById('lightbox-img');
  const video = document.getElementById('lightbox-video');

  if (item.classList.contains('video-item')) {
    img.style.display = 'none';
    video.style.display = 'block';
    video.src = item.querySelector('video').src;
    video.play();
  } else {
    video.style.display = 'none';
    video.pause();
    img.style.display = 'block';
    img.src = item.querySelector('img').src;
  }
}

function closeLightbox(e) {
  if (e && e.target !== e.currentTarget && !e.target.classList.contains('lightbox-close')) return;
  document.getElementById('lightbox').classList.remove('active');
  document.getElementById('lightbox-video').pause();
  document.body.style.overflow = '';
}

function navigateLightbox(dir, e) {
  e.stopPropagation();
  currentIndex = (currentIndex + dir + mediaItems.length) % mediaItems.length;
  showLightboxContent();
}

document.addEventListener('keydown', (e) => {
  if (!document.getElementById('lightbox').classList.contains('active')) return;
  if (e.key === 'Escape') closeLightbox();
  if (e.key === 'ArrowLeft') navigateLightbox(-1, e);
  if (e.key === 'ArrowRight') navigateLightbox(1, e);
});
</script>
<script src="https://cdn.jsdelivr.net/npm/sortablejs@1.15.0/Sortable.min.js"></script>

<style>
.upload-section { margin-top: 40px; padding-top: 20px; border-top: 1px solid #eee; }
.upload-section h3 { margin-bottom: 15px; }
.upload-tabs { display: flex; gap: 10px; margin-bottom: 15px; }
.upload-tab { padding: 8px 16px; border: 1px solid #ccc; border-radius: 5px; cursor: pointer; background: #f5f5f5; }
.upload-tab.active { background: #4CAF50; color: white; border-color: #4CAF50; }
.upload-panel { display: none; }
.upload-panel.active { display: block; }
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
.preview-item.sortable-ghost { opacity: 0.4; }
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
.preview-item:hover .delete-btn { opacity: 1; }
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

<div class="upload-section">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
    <h3 style="margin: 0;">继续上传</h3>
    <button id="rename-btn" onclick="showRenameDialog()" style="padding: 8px 16px; background: #ff9800; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 14px;">重命名相册</button>
  </div>
  <div class="upload-tabs">
    <div class="upload-tab active" data-type="image">上传图片</div>
    <div class="upload-tab" data-type="video">上传视频</div>
  </div>

  <!-- 图片上传面板 -->
  <div id="image-panel" class="upload-panel active">
    <div id="image-drop-zone" class="drop-zone" style="border: 2px dashed #ccc; border-radius: 10px; padding: 30px; text-align: center; cursor: pointer;">
      <p>拖拽图片到这里，或点击选择图片</p>
      <p style="color: #888; font-size: 12px;">支持 JPG、PNG、GIF、WebP</p>
      <input type="file" id="image-input" multiple accept="image/*" style="display: none;">
    </div>
    <p id="image-sort-hint" style="text-align: center; color: #888; font-size: 14px; margin-top: 10px; display: none;">拖拽可调整顺序</p>
    <div id="image-preview" style="margin-top: 15px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px;"></div>
    <button id="image-upload-btn" style="display: none; margin-top: 15px; width: 100%; padding: 12px; background: #4CAF50; color: white; border: none; border-radius: 5px; font-size: 16px; cursor: pointer;">上传图片</button>
    <div id="image-progress" class="progress-container">
      <div class="progress-bar"><div class="progress-fill"></div></div>
      <div class="progress-text">准备上传...</div>
    </div>
  </div>

  <!-- 视频上传面板 -->
  <div id="video-panel" class="upload-panel">
    <div id="video-drop-zone" class="drop-zone" style="border: 2px dashed #ccc; border-radius: 10px; padding: 30px; text-align: center; cursor: pointer;">
      <p>拖拽视频到这里，或点击选择视频</p>
      <p style="color: #888; font-size: 12px;">支持 MP4、WebM、MOV、AVI、MKV</p>
      <input type="file" id="video-input" multiple accept="video/*" style="display: none;">
    </div>
    <p id="video-sort-hint" style="text-align: center; color: #888; font-size: 14px; margin-top: 10px; display: none;">拖拽可调整顺序</p>
    <div id="video-preview" style="margin-top: 15px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px;"></div>
    <button id="video-upload-btn" style="display: none; margin-top: 15px; width: 100%; padding: 12px; background: #2196F3; color: white; border: none; border-radius: 5px; font-size: 16px; cursor: pointer;">上传视频</button>
    <div id="video-progress" class="progress-container">
      <div class="progress-bar"><div class="progress-fill video"></div></div>
      <div class="progress-text">准备上传...</div>
    </div>
  </div>

  <div id="status" style="margin-top: 10px; text-align: center;"></div>
</div>

<script>
const albumName = "2026年的第一场雪";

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
imageDropZone.addEventListener('dragover', (e) => { e.preventDefault(); imageDropZone.style.borderColor = '#4CAF50'; });
imageDropZone.addEventListener('dragleave', () => { imageDropZone.style.borderColor = '#ccc'; });
imageDropZone.addEventListener('drop', (e) => { e.preventDefault(); imageDropZone.style.borderColor = '#ccc'; handleImageFiles(e.dataTransfer.files); });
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
    div.innerHTML = `<span class="order-badge">${index + 1}</span><button class="delete-btn" onclick="deleteImage(this, 'image')">&times;</button><img src="${e.target.result}">`;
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
videoDropZone.addEventListener('dragover', (e) => { e.preventDefault(); videoDropZone.style.borderColor = '#2196F3'; });
videoDropZone.addEventListener('dragleave', () => { videoDropZone.style.borderColor = '#ccc'; });
videoDropZone.addEventListener('drop', (e) => { e.preventDefault(); videoDropZone.style.borderColor = '#ccc'; handleVideoFiles(e.dataTransfer.files); });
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
  div.innerHTML = `<span class="order-badge">${index + 1}</span><button class="delete-btn" onclick="deleteImage(this, 'video')">&times;</button><video src="${url}" muted></video><span class="video-icon">VIDEO</span>`;
  videoPreview.appendChild(div);
}

videoUploadBtn.addEventListener('click', () => uploadFiles(selectedVideos, 'videos', videoUploadBtn, videoPreview, videoSortHint, () => { selectedVideos = []; }));

// 通用删除函数
function deleteImage(btn, type) {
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
  const statusDiv = document.getElementById('status');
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
  files.forEach((file, index) => {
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
          progressFill.style.width = '100%';
          progressText.textContent = '上传完成！';
          statusDiv.innerHTML = '<span style="color: green;">上传成功！刷新页面查看</span>';
          resetFn();
          preview.innerHTML = '';
          btn.style.display = 'none';
          hint.style.display = 'none';
          setTimeout(() => location.reload(), 1500);
        } else {
          statusDiv.innerHTML = '<span style="color: red;">上传失败：' + result.error + '</span>';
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
    statusDiv.innerHTML = '<span style="color: red;">上传失败：请确保上传服务器正在运行</span>';
    progressContainer.style.display = 'none';
    btn.disabled = false;
    btn.textContent = fieldName === 'images' ? '上传图片' : '上传视频';
  });

  xhr.open('POST', 'http://localhost:5000/upload');
  xhr.send(formData);
}

// 设置封面功能
function setCover(filename) {
  const statusDiv = document.getElementById('status');
  statusDiv.innerHTML = '<span style="color: #666;">正在设置封面...</span>';

  fetch('http://localhost:5000/set-cover', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ album: albumName, cover: filename })
  })
  .then(res => res.json())
  .then(result => {
    if (result.success) {
      statusDiv.innerHTML = '<span style="color: green;">封面设置成功！</span>';
      setTimeout(() => { statusDiv.innerHTML = ''; }, 2000);
    } else {
      statusDiv.innerHTML = '<span style="color: red;">设置失败：' + result.error + '</span>';
    }
  })
  .catch(err => {
    statusDiv.innerHTML = '<span style="color: red;">设置失败：请确保上传服务器正在运行</span>';
  });
}

// 重命名功能
function showRenameDialog() {
  const newName = prompt('请输入新的相册名称：', albumName);
  if (newName && newName.trim() && newName.trim() !== albumName) {
    renameAlbum(newName.trim());
  }
}

function renameAlbum(newName) {
  const statusDiv = document.getElementById('status');
  statusDiv.innerHTML = '<span style="color: #666;">正在重命名...</span>';

  fetch('http://localhost:5000/rename', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ old_name: albumName, new_name: newName })
  })
  .then(res => res.json())
  .then(result => {
    if (result.success) {
      statusDiv.innerHTML = '<span style="color: green;">重命名成功！正在跳转...</span>';
      setTimeout(() => {
        window.location.href = result.new_url;
      }, 1000);
    } else {
      statusDiv.innerHTML = '<span style="color: red;">重命名失败：' + result.error + '</span>';
    }
  })
  .catch(err => {
    statusDiv.innerHTML = '<span style="color: red;">重命名失败：请确保上传服务器正在运行</span>';
  });
}
</script>
