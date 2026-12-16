<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const treeUrl = `${import.meta.env.BASE_URL}christmas-tree/index.html`
const frameRef = ref(null)

function removeUnlockListeners() {
  document.removeEventListener('touchstart', unlockMusic)
  document.removeEventListener('click', unlockMusic)
}

function unlockMusic() {
  const win = frameRef.value?.contentWindow
  if (win && typeof win.__startTreeMusic === 'function') {
    win.__startTreeMusic()
    const audio = win.document?.getElementById?.('bgm')
    if (audio && !audio.paused) removeUnlockListeners()
  }
}

onMounted(() => {
  document.addEventListener('touchstart', unlockMusic, { passive: true })
  document.addEventListener('click', unlockMusic)
})

onUnmounted(removeUnlockListeners)
</script>

<template>
  <div class="home-page">
    <iframe ref="frameRef" class="tree-frame" :src="treeUrl" title="圣诞树" allow="autoplay; camera"></iframe>
  </div>
</template>

<style scoped>
.home-page {
  height: 100%;
  background: #000;
}

.tree-frame {
  display: block;
  width: 100%;
  height: calc(100% - var(--tab-bar-height) - var(--safe-bottom));
  border: 0;
}
</style>
