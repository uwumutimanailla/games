<template>
  <div class="game">
    <h2>Hill Climb Simple 🚗</h2>
    <p>Use ← → to drive</p>

    <div class="world">
      <!-- Ground -->
      <div class="ground"></div>

      <!-- Car -->
      <img
        :src="carImg"
        class="car"
        :style="{
          left: carX + 'px',
          bottom: carY + 'px',
          transform: `rotate(${rotation}deg)`
        }"
      />
    </div>
  </div>
</template>

<script>
import carImg from "@/assets/cars.jpg";

export default {
  data() {
    return {
      carImg,
      carX: 50,
      carY: 50,
      velocityY: 0,
      gravity: -0.5,
      speed: 2,
      rotation: 0,
      keys: {}
    };
  },
  mounted() {
    window.addEventListener("keydown", (e) => (this.keys[e.key] = true));
    window.addEventListener("keyup", (e) => (this.keys[e.key] = false));
    this.gameLoop();
  },
  methods: {
    gameLoop() {
      // gravity
      this.velocityY += this.gravity;
      this.carY += this.velocityY;

      // simple ground collision
      if (this.carY < 50) {
        this.carY = 50;
        this.velocityY = 0;
      }

      // movement
      if (this.keys["ArrowRight"]) {
        this.carX += this.speed;
        this.rotation = 10;
      }
      if (this.keys["ArrowLeft"]) {
        this.carX -= this.speed;
        this.rotation = -10;
      }

      // reset rotation slowly
      this.rotation *= 0.9;

      requestAnimationFrame(this.gameLoop);
    }
  }
};
</script>

<style>
.game {
  text-align: center;
}

.world {
  width: 500px;
  height: 300px;
  margin: auto;
  background: skyblue;
  position: relative;
  overflow: hidden;
}

/* ground */
.ground {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 60px;
  background: #654321;
}

/* car */
.car {
  position: absolute;
  width: 80px;
  transition: transform 0.1s;
}
</style>gameLoop() {
  // move left/right
  if (this.keys["ArrowRight"]) this.carX += this.speed;
  if (this.keys["ArrowLeft"]) this.carX -= this.speed;

  // 🌄 create hill using sine wave
  const groundHeight = 60 + Math.sin(this.carX * 0.02) * 40;

  // apply gravity
  this.velocityY += this.gravity;
  this.carY += this.velocityY;

  // collision with hill
  if (this.carY < groundHeight) {
    this.carY = groundHeight;
    this.velocityY = 0;

    // rotate car based on slope
    const slope = Math.cos(this.carX * 0.02);
    this.rotation = slope * 30;
  }

  requestAnimationFrame(this.gameLoop);
}