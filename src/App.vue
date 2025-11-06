<template>
  <div id="app">
    <div class="container">
      <div class="stopwatch">
        <div class="display" v-html="displayTime"></div>
        <div class="controls">
          <button v-if="!isRunning" @click="start">Start</button>
          <button v-if="isRunning" @click="pause">Pause</button>
          <button @click="lap" :disabled="!isRunning">Lap</button>
          <button @click="reset">Reset</button>
        </div>
      </div>
      
      <div class="laps-container">
        <div v-if="laps.length === 0" class="no-laps">暂无计圈记录</div>
        <div v-for="lap in laps" :key="lap.number" class="lap-item">
          <span>Lap {{ lap.number }}</span>
          <span>{{ formatTime(lap.time) }}</span>
          <span>+{{ formatTime(lap.diff) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      startTime: 0,
      elapsedTime: 0,
      timerInterval: null,
      isRunning: false,
      laps: [],
      lastLapTime: 0
    }
  },
  computed: {
    displayTime() {
      return this.formatTime(this.elapsedTime).replace(/(\.\d{3})/, '<span class="milliseconds">$1</span>');
    }
  },
  methods: {
    formatTime(ms) {
      const totalSeconds = Math.floor(ms / 1000);
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;
      const milliseconds = ms % 1000;
      
      return String(hours).padStart(2, '0') + ':' + 
             String(minutes).padStart(2, '0') + ':' + 
             String(seconds).padStart(2, '0') + '.' + 
             String(milliseconds).padStart(3, '0');
    },
    start() {
      if (!this.isRunning) {
        this.startTime = Date.now() - this.elapsedTime;
        this.timerInterval = setInterval(() => {
          this.elapsedTime = Date.now() - this.startTime;
        }, 10);
        this.isRunning = true;
      }
    },
    pause() {
      if (this.isRunning) {
        clearInterval(this.timerInterval);
        this.isRunning = false;
      }
    },
    reset() {
      clearInterval(this.timerInterval);
      this.isRunning = false;
      this.elapsedTime = 0;
      this.laps = [];
      this.lastLapTime = 0;
    },
    lap() {
      if (this.isRunning) {
        const lapTime = this.elapsedTime;
        const lapDiff = lapTime - this.lastLapTime;
        this.laps.unshift({
          number: this.laps.length + 1,
          time: lapTime,
          diff: lapDiff
        });
        this.lastLapTime = lapTime;
      }
    }
  }
}
</script>

<style>
body {
  margin: 0;
  padding: 0;
  background: #000;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: 'Courier New', monospace;
  color: #0f0;
}

.container {
  max-width: 600px;
  width: 100%;
  padding: 20px;
}

.stopwatch {
  text-align: center;
  margin-bottom: 30px;
}

.display {
  font-size: 64px;
  color: #0f0;
  margin-bottom: 30px;
  text-shadow: 0 0 10px #0f0;
  letter-spacing: 4px;
  font-weight: bold;
}

.milliseconds {
  font-size: 32px;
  color: #0a0;
}

.controls {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

button {
  padding: 12px 24px;
  font-size: 16px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  text-transform: uppercase;
  background: #111;
  color: #0f0;
  border: 2px solid #0f0;
  min-width: 80px;
}

button:hover {
  background: #0f0;
  color: #000;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 255, 0, 0.3);
}

button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
  border-color: #060;
  color: #060;
}

button:disabled:hover {
  background: #111;
  color: #060;
  transform: none;
  box-shadow: none;
}

.laps-container {
  max-height: 300px;
  overflow-y: auto;
  border: 2px solid #0f0;
  border-radius: 8px;
  padding: 10px;
  background: rgba(0, 255, 0, 0.05);
}

.lap-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 12px;
  margin-bottom: 5px;
  background: rgba(0, 255, 0, 0.1);
  border-radius: 4px;
  border-left: 3px solid #0f0;
}

.no-laps {
  text-align: center;
  color: #060;
  padding: 20px;
  font-style: italic;
}
</style>
