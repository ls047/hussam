<template>
  <div class="camera-container">
    <!-- Background YouTube Player -->
    <div class="youtube-background" v-if="isFaceDetected">
      <iframe
        ref="youtubeIframe"
        :src="youtubeEmbedUrl"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
        class="youtube-iframe"
      ></iframe>
    </div>

    <!-- Main Content -->
    <div class="main-content">
      <div class="header">
        <h1>Face Detection Camera</h1>
        <p>Look at the camera to trigger background music</p>
      </div>

      <div class="camera-section">
        <video
          ref="videoRef"
          class="camera-video"
          autoplay
          muted
          playsinline
        ></video>

        <canvas
          ref="canvasRef"
          class="face-canvas"
        ></canvas>

        <div class="controls">
          <button
            @click="startCamera"
            :disabled="isCameraActive"
            class="btn btn-primary"
          >
            {{ isCameraActive ? 'Camera Active' : 'Start Camera' }}
          </button>

          <button
            @click="stopCamera"
            :disabled="!isCameraActive"
            class="btn btn-secondary"
          >
            Stop Camera
          </button>
        </div>
      </div>

      <div class="status-section">
        <div class="status-indicator" :class="{ active: isFaceDetected }">
          <span class="status-text">
            {{ isFaceDetected ? 'Face Detected! 🎵' : 'No Face Detected' }}
          </span>
        </div>

        <div class="music-controls" v-if="isFaceDetected">
          <button
            @click="toggleMusic"
            class="btn btn-music"
          >
            {{ isMusicPlaying ? '⏸️ Pause Music' : '▶️ Play Music' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onUnmounted, watch } from 'vue'

// Refs
const videoRef = ref<HTMLVideoElement>()
const canvasRef = ref<HTMLCanvasElement>()
const youtubeIframe = ref<HTMLIFrameElement>()

// State
const isCameraActive = ref(false)
const isFaceDetected = ref(false)
const isMusicPlaying = ref(false)
const stream = ref<MediaStream | null>(null)

// YouTube configuration
const youtubeEmbedUrl = ref('https://www.youtube.com/embed/9gyxzFPzcO0?autoplay=0&controls=1&modestbranding=1&rel=0')

// Face detection variables
let faceDetectionInterval: number | null = null
let lastFaceDetectionTime = 0
const FACE_DETECTION_THRESHOLD = 1000 // 1 second

// Start camera
const startCamera = async () => {
  try {
    stream.value = await navigator.mediaDevices.getUserMedia({
      video: {
        width: { ideal: 1280 },
        height: { ideal: 720 },
        facingMode: 'user'
      }
    })

    if (videoRef.value) {
      videoRef.value.srcObject = stream.value
      isCameraActive.value = true
      startFaceDetection()
    }
  } catch (error) {
    console.error('Error accessing camera:', error)
    alert('Unable to access camera. Please ensure camera permissions are granted.')
  }
}

// Stop camera
const stopCamera = () => {
  if (stream.value) {
    stream.value.getTracks().forEach(track => track.stop())
    stream.value = null
  }

  if (videoRef.value) {
    videoRef.value.srcObject = null
  }

  isCameraActive.value = false
  isFaceDetected.value = false
  isMusicPlaying.value = false
  stopFaceDetection()
}

// Simple face detection using canvas analysis
const detectFace = () => {
  if (!videoRef.value || !canvasRef.value || !isCameraActive.value) return

  const video = videoRef.value
  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')

  if (!ctx) return

  // Set canvas size to match video
  canvas.width = video.videoWidth
  canvas.height = video.videoHeight

  // Draw video frame to canvas
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height)

  // Get image data for analysis
  const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height)
  const data = imageData.data

  // Simple skin tone detection (very basic face detection)
  let skinPixels = 0
  const totalPixels = data.length / 4

  for (let i = 0; i < data.length; i += 4) {
    const r = data[i]
    const g = data[i + 1]
    const b = data[i + 2]

    // Basic skin tone detection
    if (r > 95 && g > 40 && b > 20 &&
        Math.max(r, g, b) - Math.min(r, g, b) > 15 &&
        Math.abs(r - g) > 15 && r > g && r > b) {
      skinPixels++
    }
  }

  const skinPercentage = (skinPixels / totalPixels) * 100
  const hasFace = skinPercentage > 5 // Threshold for face detection

  // Update face detection status with debouncing
  const now = Date.now()
  if (hasFace && !isFaceDetected.value) {
    if (now - lastFaceDetectionTime > FACE_DETECTION_THRESHOLD) {
      isFaceDetected.value = true
      lastFaceDetectionTime = now
      if (!isMusicPlaying.value) {
        playMusic()
      }
    }
  } else if (!hasFace && isFaceDetected.value) {
    if (now - lastFaceDetectionTime > FACE_DETECTION_THRESHOLD) {
      isFaceDetected.value = false
      lastFaceDetectionTime = now
      pauseMusic()
    }
  }
}

// Start face detection loop
const startFaceDetection = () => {
  faceDetectionInterval = window.setInterval(detectFace, 100) // Check every 100ms
}

// Stop face detection
const stopFaceDetection = () => {
  if (faceDetectionInterval) {
    clearInterval(faceDetectionInterval)
    faceDetectionInterval = null
  }
}

// Play music
const playMusic = () => {
  isMusicPlaying.value = true
  // Update YouTube URL to autoplay
  youtubeEmbedUrl.value = 'https://www.youtube.com/embed/9gyxzFPzcO0?autoplay=1&controls=1&modestbranding=1&rel=0'
}

// Pause music
const pauseMusic = () => {
  isMusicPlaying.value = false
  // Update YouTube URL to stop autoplay
  youtubeEmbedUrl.value = 'https://www.youtube.com/embed/9gyxzFPzcO0?autoplay=0&controls=1&modestbranding=1&rel=0'
}

// Toggle music manually
const toggleMusic = () => {
  if (isMusicPlaying.value) {
    pauseMusic()
  } else {
    playMusic()
  }
}

// Watch for face detection changes
watch(isFaceDetected, (newValue) => {
  if (newValue && !isMusicPlaying.value) {
    playMusic()
  } else if (!newValue && isMusicPlaying.value) {
    pauseMusic()
  }
})

// Cleanup on unmount
onUnmounted(() => {
  stopCamera()
})
</script>

<style scoped>
.camera-container {
  position: relative;
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  overflow: hidden;
}

.main-content {
  position: relative;
  z-index: 10;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: 2.5rem;
}

.header p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

.camera-section {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 30px;
}

.camera-video {
  width: 100%;
  max-width: 900px;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  background-color: #000;
}

.face-canvas {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  max-width: 900px;
  height: auto;
  pointer-events: none;
  border-radius: 12px;
}

.controls {
  margin-top: 20px;
  display: flex;
  gap: 15px;
}

.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
}

.btn-secondary {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(245, 87, 108, 0.3);
}

.btn-music {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: white;
}

.btn-music:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(79, 172, 254, 0.3);
}

.status-section {
  text-align: center;
  margin-bottom: 30px;
}

.status-indicator {
  display: inline-block;
  padding: 15px 30px;
  border-radius: 50px;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%);
  color: white;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  margin-bottom: 15px;
}

.status-indicator.active {
  background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
  transform: scale(1.05);
  box-shadow: 0 8px 25px rgba(0, 184, 148, 0.3);
}

.status-text {
  display: flex;
  align-items: center;
  gap: 8px;
}

.music-controls {
  margin-top: 15px;
}

.youtube-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 1;
  pointer-events: none;
}

.youtube-iframe {
  width: 100%;
  height: 100%;
  opacity: 0.3;
  filter: blur(2px);
}

@media (max-width: 768px) {
  .camera-container {
    padding: 15px;
  }

  .header h1 {
    font-size: 2rem;
  }

  .controls {
    flex-direction: column;
    width: 100%;
    max-width: 300px;
  }

  .btn {
    width: 100%;
  }

  .youtube-background {
    opacity: 0.2;
  }
}
</style>
