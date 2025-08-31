<template>
  <div class="camera-container">
    <!-- Animated Background -->
    <div class="animated-background">
      <div class="particles" v-for="i in 50" :key="i"></div>
    </div>

    <!-- Background YouTube Player -->
    <div class="youtube-background" v-if="isFaceDetected && isMusicPlaying">
      <iframe
        ref="youtubeIframe"
        :src="currentTrack.embedUrl"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
        class="youtube-iframe"
      ></iframe>
    </div>

    <!-- Main Content -->
    <div class="main-content">
      <!-- Header with enhanced styling -->
      <div class="header">
        <div class="logo">
          <div class="logo-icon">🎥</div>
          <h1>Smart Face Camera</h1>
        </div>
        <p class="subtitle">AI-powered face detection with intelligent music selection</p>

        <!-- Voice Command Status -->
        <div class="voice-status" v-if="isVoiceEnabled">
          <span class="voice-indicator" :class="{ listening: isListening }">
            {{ isListening ? '🎤 Listening...' : '🎤 Voice Ready' }}
          </span>
        </div>
      </div>

      <!-- Camera Section with Enhanced UI -->
      <div class="camera-section">
        <div class="camera-wrapper">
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

          <!-- Face Detection Overlay -->
          <div class="face-overlay" v-if="isFaceDetected">
            <div class="face-frame">
              <div class="corner top-left"></div>
              <div class="corner top-right"></div>
              <div class="corner bottom-left"></div>
              <div class="corner bottom-right"></div>
            </div>
            <div class="face-info">
              <span class="confidence">{{ Math.round(faceConfidence) }}%</span>
            </div>
          </div>

          <!-- Camera Status -->
          <div class="camera-status" v-if="!isCameraActive">
            <div class="status-icon">📷</div>
            <p>Camera Ready</p>
          </div>
        </div>

        <!-- Enhanced Controls -->
        <div class="controls">
          <button
            @click="startCamera"
            :disabled="isCameraActive"
            class="btn btn-primary"
          >
            <span class="btn-icon">🎥</span>
            {{ isCameraActive ? 'Camera Active' : 'Start Camera' }}
          </button>

          <button
            @click="stopCamera"
            :disabled="!isCameraActive"
            class="btn btn-secondary"
          >
            <span class="btn-icon">⏹️</span>
            Stop Camera
          </button>

          <button
            @click="toggleVoiceCommands"
            class="btn btn-voice"
            :class="{ active: isVoiceEnabled }"
          >
            <span class="btn-icon">🎤</span>
            {{ isVoiceEnabled ? 'Voice On' : 'Voice Off' }}
          </button>
        </div>
      </div>

      <!-- Enhanced Status Section -->
      <div class="status-section">
        <div class="status-indicator" :class="{ active: isFaceDetected }">
          <span class="status-icon">{{ isFaceDetected ? '😊' : '😐' }}</span>
          <span class="status-text">
            {{ isFaceDetected ? 'Face Detected! 🎵' : 'No Face Detected' }}
          </span>
        </div>

        <!-- Music Controls with Track Selection -->
        <div class="music-section" v-if="isFaceDetected">
          <div class="music-info">
            <h3>🎵 Now Playing</h3>
            <p class="track-title">{{ currentTrack.title }}</p>
          </div>

          <div class="music-controls">
            <button
              @click="previousTrack"
              class="btn btn-control"
              :disabled="!isMusicPlaying"
            >
              ⏮️
            </button>

            <button
              @click="toggleMusic"
              class="btn btn-music"
            >
              {{ isMusicPlaying ? '⏸️' : '▶️' }}
            </button>

            <button
              @click="nextTrack"
              class="btn btn-control"
              :disabled="!isMusicPlaying"
            >
              ⏭️
            </button>
          </div>

          <!-- Track Progress -->
          <div class="track-progress" v-if="isMusicPlaying">
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: musicProgress + '%' }"></div>
            </div>
          </div>
        </div>

        <!-- Track Selection -->
        <div class="track-selection" v-if="isFaceDetected">
          <h4>🎼 Available Tracks</h4>
          <div class="track-grid">
            <div
              v-for="(track, index) in musicTracks"
              :key="index"
              class="track-item"
              :class="{ active: currentTrackIndex === index }"
              @click="selectTrack(index)"
            >
              <div class="track-thumbnail">{{ track.emoji }}</div>
              <div class="track-details">
                <span class="track-name">{{ track.title }}</span>
                <span class="track-duration">{{ track.duration }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Statistics Panel -->
      <div class="stats-panel" v-if="isCameraActive">
        <div class="stat-item">
          <span class="stat-label">Detection Time</span>
          <span class="stat-value">{{ formatTime(detectionTime) }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Face Confidence</span>
          <span class="stat-value">{{ Math.round(faceConfidence) }}%</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Music Played</span>
          <span class="stat-value">{{ musicPlayCount }}</span>
        </div>
      </div>
    </div>

    <!-- Voice Command Instructions -->
    <div class="voice-instructions" v-if="isVoiceEnabled">
      <h4>🎤 Voice Commands</h4>
      <ul>
        <li>"Play music" - Start playing</li>
        <li>"Stop music" - Pause playing</li>
        <li>"Next song" - Skip to next track</li>
        <li>"Previous song" - Go to previous track</li>
        <li>"Camera on/off" - Toggle camera</li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onUnmounted, watch, computed } from 'vue'

// Refs
const videoRef = ref<HTMLVideoElement>()
const canvasRef = ref<HTMLCanvasElement>()
const youtubeIframe = ref<HTMLIFrameElement>()

// State
const isCameraActive = ref(false)
const isFaceDetected = ref(false)
const isMusicPlaying = ref(false)
const isVoiceEnabled = ref(false)
const isListening = ref(false)
const stream = ref<MediaStream | null>(null)
const faceConfidence = ref(0)
const detectionTime = ref(0)
const musicPlayCount = ref(0)
const currentTrackIndex = ref(0)
const musicProgress = ref(0)

// Music tracks with different genres
const musicTracks = ref([
  {
    title: "Chill Vibes",
    emoji: "🌊",
    duration: "3:45",
    embedUrl: "https://www.youtube.com/embed/9gyxzFPzcO0?autoplay=0&controls=1&modestbranding=1&rel=0"
  },
  {
    title: "Upbeat Energy",
    emoji: "⚡",
    duration: "4:20",
    embedUrl: "https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=0&controls=1&modestbranding=1&rel=0"
  },
  {
    title: "Relaxing Ambient",
    emoji: "🍃",
    duration: "5:15",
    embedUrl: "https://www.youtube.com/embed/jfKfPfyJRdk?autoplay=0&controls=1&modestbranding=1&rel=0"
  },
  {
    title: "Epic Soundtrack",
    emoji: "🎭",
    duration: "6:30",
    embedUrl: "https://www.youtube.com/embed/ZZ5LpwO-An4?autoplay=0&controls=1&modestbranding=1&rel=0"
  }
])

// Computed
const currentTrack = computed(() => musicTracks.value[currentTrackIndex.value])

// Face detection variables
let faceDetectionInterval: number | null = null
let lastFaceDetectionTime = 0
let detectionStartTime = 0
let musicProgressInterval: number | null = null
const FACE_DETECTION_THRESHOLD = 1000 // 1 second

// Voice recognition
let recognition: any = null

// Initialize voice recognition
const initVoiceRecognition = () => {
  if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
    recognition = new (window as any).webkitSpeechRecognition() || new (window as any).SpeechRecognition()
    recognition.continuous = true
    recognition.interimResults = false
    recognition.lang = 'en-US'

    recognition.onstart = () => {
      isListening.value = true
    }

    recognition.onend = () => {
      isListening.value = false
    }

    recognition.onresult = (event: any) => {
      const command = event.results[event.results.length - 1][0].transcript.toLowerCase()
      handleVoiceCommand(command)
    }
  }
}

// Handle voice commands
const handleVoiceCommand = (command: string) => {
  if (command.includes('play music')) {
    if (isFaceDetected.value) playMusic()
  } else if (command.includes('stop music')) {
    pauseMusic()
  } else if (command.includes('next song')) {
    nextTrack()
  } else if (command.includes('previous song')) {
    previousTrack()
  } else if (command.includes('camera on')) {
    if (!isCameraActive.value) startCamera()
  } else if (command.includes('camera off')) {
    if (isCameraActive.value) stopCamera()
  }
}

// Toggle voice commands
const toggleVoiceCommands = () => {
  isVoiceEnabled.value = !isVoiceEnabled.value
  if (isVoiceEnabled.value) {
    initVoiceRecognition()
    if (recognition) recognition.start()
  } else {
    if (recognition) recognition.stop()
  }
}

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
      detectionStartTime = Date.now()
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
  stopMusicProgress()
}

// Enhanced face detection with confidence calculation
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

  // Enhanced skin tone detection with confidence
  let skinPixels = 0
  const totalPixels = data.length / 4
  let confidenceSum = 0

  for (let i = 0; i < data.length; i += 4) {
    const r = data[i]
    const g = data[i + 1]
    const b = data[i + 2]

    // Enhanced skin tone detection with confidence scoring
    const skinScore = calculateSkinScore(r, g, b)
    if (skinScore > 0.5) {
      skinPixels++
      confidenceSum += skinScore
    }
  }

  const skinPercentage = (skinPixels / totalPixels) * 100
  const avgConfidence = skinPixels > 0 ? (confidenceSum / skinPixels) * 100 : 0

  faceConfidence.value = avgConfidence
  const hasFace = skinPercentage > 5 && avgConfidence > 30

  // Update face detection status with debouncing
  const now = Date.now()
  if (hasFace && !isFaceDetected.value) {
    if (now - lastFaceDetectionTime > FACE_DETECTION_THRESHOLD) {
      isFaceDetected.value = true
      lastFaceDetectionTime = now
      musicPlayCount.value++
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

  // Update detection time
  if (isCameraActive.value) {
    detectionTime.value = Date.now() - detectionStartTime
  }
}

// Enhanced skin tone scoring
const calculateSkinScore = (r: number, g: number, b: number): number => {
  // Multiple skin tone detection algorithms
  const score1 = r > 95 && g > 40 && b > 20 &&
                 Math.max(r, g, b) - Math.min(r, g, b) > 15 &&
                 Math.abs(r - g) > 15 && r > g && r > b ? 1 : 0

  const score2 = r > 60 && g > 30 && b > 20 &&
                 r > g && r > b &&
                 Math.abs(r - g) > 10 ? 0.8 : 0

  const score3 = r > 100 && g > 50 && b > 30 &&
                 r > g * 1.2 && r > b * 1.2 ? 0.9 : 0

  return Math.max(score1, score2, score3)
}

// Start face detection loop
const startFaceDetection = () => {
  faceDetectionInterval = window.setInterval(detectFace, 100)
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
  // The currentTrack.value.embedUrl already contains autoplay=0 or autoplay=1
  // We need to toggle it to autoplay=1
  const currentEmbedUrl = currentTrack.value.embedUrl.replace('autoplay=0', 'autoplay=1')
  youtubeIframe.value?.setAttribute('src', currentEmbedUrl)
  startMusicProgress()
}

// Pause music
const pauseMusic = () => {
  isMusicPlaying.value = false
  // Update YouTube URL to stop autoplay
  const currentEmbedUrl = currentTrack.value.embedUrl.replace('autoplay=1', 'autoplay=0')
  youtubeIframe.value?.setAttribute('src', currentEmbedUrl)
  stopMusicProgress()
}

// Toggle music manually
const toggleMusic = () => {
  if (isMusicPlaying.value) {
    pauseMusic()
  } else {
    playMusic()
  }
}

// Track navigation
const nextTrack = () => {
  currentTrackIndex.value = (currentTrackIndex.value + 1) % musicTracks.value.length
  if (isMusicPlaying.value) {
    playMusic()
  }
}

const previousTrack = () => {
  currentTrackIndex.value = currentTrackIndex.value === 0
    ? musicTracks.value.length - 1
    : currentTrackIndex.value - 1
  if (isMusicPlaying.value) {
    playMusic()
  }
}

const selectTrack = (index: number) => {
  currentTrackIndex.value = index
  if (isMusicPlaying.value) {
    playMusic()
  }
}

// Music progress simulation
const startMusicProgress = () => {
  musicProgress.value = 0
  musicProgressInterval = window.setInterval(() => {
    if (musicProgress.value < 100) {
      musicProgress.value += 0.5
    } else {
      musicProgress.value = 0
    }
  }, 1000)
}

const stopMusicProgress = () => {
  if (musicProgressInterval) {
    clearInterval(musicProgressInterval)
    musicProgressInterval = null
  }
}

// Utility functions
const formatTime = (ms: number): string => {
  const seconds = Math.floor(ms / 1000)
  const minutes = Math.floor(seconds / 60)
  const remainingSeconds = seconds % 60
  return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`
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
  if (recognition) recognition.stop()
})
</script>

<style scoped>
.camera-container {
  position: relative;
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  overflow: hidden;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.animated-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 0;
  overflow: hidden;
}

.particles {
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
}

.particles:nth-child(odd) {
  animation-delay: -3s;
  animation-duration: 8s;
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); opacity: 0; }
  50% { transform: translateY(-100px) rotate(180deg); opacity: 1; }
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
  color: white;
}

.logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin-bottom: 10px;
}

.logo-icon {
  font-size: 3rem;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.header h1 {
  margin: 0;
  font-size: 2.5rem;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.subtitle {
  font-size: 1.1rem;
  opacity: 0.9;
  margin: 0;
}

.voice-status {
  margin-top: 15px;
}

.voice-indicator {
  display: inline-block;
  padding: 8px 16px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 20px;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.voice-indicator.listening {
  background: rgba(255, 255, 255, 0.3);
  animation: listening 1s ease-in-out infinite;
}

@keyframes listening {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.camera-section {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 30px;
}

.camera-wrapper {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  background: #000;
}

.camera-video {
  width: 100%;
  max-width: 900px;
  height: auto;
  display: block;
}

.face-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.face-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.face-frame {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 200px;
  height: 200px;
  border: 3px solid #00ff88;
  border-radius: 50%;
  animation: faceDetected 2s ease-in-out infinite;
}

@keyframes faceDetected {
  0%, 100% { border-color: #00ff88; box-shadow: 0 0 20px rgba(0, 255, 136, 0.5); }
  50% { border-color: #00ccff; box-shadow: 0 0 30px rgba(0, 204, 255, 0.7); }
}

.corner {
  position: absolute;
  width: 20px;
  height: 20px;
  border: 3px solid #00ff88;
}

.top-left {
  top: -10px;
  left: -10px;
  border-right: none;
  border-bottom: none;
}

.top-right {
  top: -10px;
  right: -10px;
  border-left: none;
  border-bottom: none;
}

.bottom-left {
  bottom: -10px;
  left: -10px;
  border-right: none;
  border-top: none;
}

.bottom-right {
  bottom: -10px;
  right: -10px;
  border-left: none;
  border-top: none;
}

.face-info {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 8px 12px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
}

.camera-status {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: white;
  background: rgba(0, 0, 0, 0.7);
  padding: 30px;
  border-radius: 20px;
}

.status-icon {
  font-size: 3rem;
  margin-bottom: 10px;
}

.controls {
  margin-top: 20px;
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  justify-content: center;
}

.btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none !important;
}

.btn-icon {
  font-size: 1.2rem;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(245, 87, 108, 0.4);
}

.btn-voice {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: white;
}

.btn-voice:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(79, 172, 254, 0.4);
}

.btn-voice.active {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%);
}

.status-section {
  text-align: center;
  margin-bottom: 30px;
}

.status-indicator {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 15px 30px;
  border-radius: 50px;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%);
  color: white;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  margin-bottom: 20px;
  box-shadow: 0 8px 25px rgba(255, 107, 107, 0.3);
}

.status-indicator.active {
  background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
  transform: scale(1.05);
  box-shadow: 0 8px 25px rgba(0, 184, 148, 0.4);
}

.status-icon {
  font-size: 1.5rem;
}

.music-section {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 20px;
  backdrop-filter: blur(10px);
}

.music-info {
  margin-bottom: 15px;
}

.music-info h3 {
  margin: 0 0 5px 0;
  color: white;
  font-size: 1.2rem;
}

.track-title {
  margin: 0;
  color: rgba(255, 255, 255, 0.9);
  font-size: 1rem;
}

.music-controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 15px;
}

.btn-music {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: white;
  font-size: 1.5rem;
  padding: 15px;
  border-radius: 50%;
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-control {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  font-size: 1.2rem;
  padding: 12px;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.track-progress {
  margin-top: 15px;
}

.progress-bar {
  width: 100%;
  height: 6px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%);
  border-radius: 3px;
  transition: width 0.3s ease;
}

.track-selection {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 20px;
  backdrop-filter: blur(10px);
}

.track-selection h4 {
  margin: 0 0 15px 0;
  color: white;
  text-align: center;
}

.track-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.track-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.track-item:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

.track-item.active {
  border-color: #4facfe;
  background: rgba(79, 172, 254, 0.2);
}

.track-thumbnail {
  font-size: 2rem;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 10px;
}

.track-details {
  flex: 1;
}

.track-name {
  display: block;
  color: white;
  font-weight: 600;
  margin-bottom: 5px;
}

.track-duration {
  display: block;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.9rem;
}

.stats-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin-top: 20px;
}

.stat-item {
  background: rgba(255, 255, 255, 0.1);
  padding: 15px;
  border-radius: 15px;
  text-align: center;
  backdrop-filter: blur(10px);
}

.stat-label {
  display: block;
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.stat-value {
  display: block;
  color: white;
  font-size: 1.5rem;
  font-weight: 700;
}

.voice-instructions {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 20px;
  border-radius: 15px;
  max-width: 300px;
  backdrop-filter: blur(10px);
}

.voice-instructions h4 {
  margin: 0 0 10px 0;
  color: #4facfe;
}

.voice-instructions ul {
  margin: 0;
  padding-left: 20px;
}

.voice-instructions li {
  margin-bottom: 5px;
  font-size: 0.9rem;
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
  opacity: 0.2;
  filter: blur(3px);
}

@media (max-width: 768px) {
  .main-content {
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

  .track-grid {
    grid-template-columns: 1fr;
  }

  .stats-panel {
    grid-template-columns: 1fr;
  }

  .voice-instructions {
    position: static;
    margin-top: 20px;
    max-width: none;
  }
}
</style>
