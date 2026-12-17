<script setup>
import { onMounted, onBeforeUnmount } from "vue";

const emit = defineEmits(["close"]);

function onKeydown(e) {
  if (e.key === "Escape") emit("close");
}

onMounted(() => window.addEventListener("keydown", onKeydown));
onBeforeUnmount(() => window.removeEventListener("keydown", onKeydown));
</script>

<!-- OffSeason.vue -->
<template>
  <div class="off-season-modal" @click.self="emit('close')">
    <div class="off-season-content" role="dialog" aria-modal="true" aria-label="Season's over">
      <div class="label kicker">
        <span>CHEQUERED FLAG</span>
        <button type="button" class="close" aria-label="Close" @click="emit('close')">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <h2>Season’s over 🥹</h2>
      <p class="label">Enjoy winter break — see you next year on the grid! 🏎️❄️</p>
    </div>
  </div>
</template>

<style scoped>
.off-season-modal {
  position: fixed;
  inset: 0; /* top:0; right:0; bottom:0; left:0 */
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(5, 5, 15, 0.75); /* transparent dark overlay */
  backdrop-filter: blur(4px);
  z-index: 9999; /* above Swiper, racecar, everything */
}

.off-season-content {
  width: 100%;
  max-width: 320px;
  box-sizing: border-box;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-top: 6px solid var(--team-color);
  padding: 28px 24px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  color: #fff;
}

.kicker {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6);
}

.close {
  width: 32px;
  height: 32px;
  border: 1px solid rgba(255, 255, 255, 0.28);
  background: transparent;
  color: #fff;
  cursor: pointer;
}

h2 {
  margin: 0;
  font-weight: 700;
  font-style: italic;
  font-size: 28px;
  line-height: 1.1;
}

p {
  margin: 0;
  font-size: 14px;
  line-height: 1.6;
  letter-spacing: normal;
  color: rgba(255, 255, 255, 0.82);
}
</style>
