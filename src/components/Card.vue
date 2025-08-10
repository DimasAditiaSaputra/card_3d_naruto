<script setup>
import { ref } from "vue";

const posX = ref(0);
const posY = ref(0);

function handleMouseMove(event) {
  // Dapatkan posisi relatif kursor terhadap kartu
  const card = event.currentTarget;
  // console.log(card);
  const rect = card.getBoundingClientRect();
  // console.log(rect);

  // Hitung posisi kursor relatif terhadap tengah kartu (nilai antara -1 dan 1)
  const relativeX =
    (event.clientX - rect.left - rect.width / 2) / (rect.width / 2);
  const relativeY =
    (event.clientY - rect.top - rect.height / 2) / (rect.height / 2);

  // Atur rotasi maksimal (15 derajat untuk efek yang bagus)
  const maxRotation = 15;

  // Hitung rotasi berdasarkan posisi kursor
  posX.value = -relativeY * maxRotation; // Rotasi X tergantung posisi Y (agar natural)
  posY.value = relativeX * maxRotation; // Rotasi Y tergantung posisi X

  // console.log(`x: ${posX.value} y: ${posY.value}`);
}
</script>

<template>
  <div
    class="card"
    @mouseover="handleMouseMove"
    :style="{ transform: `rotateX(${posX}deg) rotateY(${posY}deg)` }"
  >
    <div class="card-header">
      <img src="../assets/Uzumaki_Naruto-removebg-preview.png" alt="Naruto" />
    </div>
    <div class="card-body">
      <h2>Naruto Uzumaki</h2>
      <p>
        Hokage ke-7 dari Konoha, shinobi yang bercita-cita menjadi yang terkuat
        dan melindungi desa.
      </p>
    </div>
  </div>
</template>

<style scoped>
.card {
  width: 650px;
  height: 350px;
  background: linear-gradient(
    145deg,
    var(--naruto-orange),
    var(--naruto-yellow)
  );
  border-radius: 20px;
  overflow: visible;
  display: flex;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
  border: 5px solid var(--naruto-black);
  position: relative;
  transition: transform 0.3s ease-in-out;
}

.card-header {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  background: var(--naruto-black);
  perspective: 1000px;
  transform-style: preserve-3d;
}

.card-header img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  transition: transform 0.3s ease;
  position: absolute;
  top: 0px;
  transition: all 0.3s ease-in-out;
}

.card-body {
  flex: 1;
  padding: 20px;
  background: rgba(0, 0, 0, 0.5);
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.card-body h2 {
  font-size: 2rem;
  margin-bottom: 10px;
  color: var(--naruto-yellow);
  text-shadow: 2px 2px var(--naruto-black);
}

.card-body p {
  font-size: 1.1rem;
  line-height: 1.5;
}

/* .card:hover {
  transform: rotateX(20deg) rotateY(10deg);
} */

.card-header img:hover {
  transform: translateZ(50px);
  top: -50px;
}

@media only screen and (max-width: 765px) {
  .card {
    flex-direction: column;
    width: 350px;
    height: 450px;
  }
}
</style>
