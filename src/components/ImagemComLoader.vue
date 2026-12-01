<script setup>
import { ref, watch, defineProps } from 'vue';

const props = defineProps({
  src: {
    type: String,
    default: ''
  },
  alt: {
    type: String,
    default: 'Imagem'
  },
  mode: {
    type: String,
    default: 'skeleton' // 'skeleton' | 'spinner'
  }
});

const isLoading = ref(true);
const hasError = ref(false);

watch(
  () => props.src,
  (novoSrc) => {
    hasError.value = false;
    isLoading.value = Boolean(novoSrc);
  },
  { immediate: true }
);

const onLoad = () => {
  isLoading.value = false;
};

const onError = () => {
  isLoading.value = false;
  hasError.value = true;
};
</script>

<template>
  <div class="img-loader-box">
    <!-- Skeleton -->
    <div
      v-if="isLoading && mode === 'skeleton'"
      class="skeleton-placeholder"
      aria-hidden="true"
    ></div>

    <!-- Spinner -->
    <div
      v-if="isLoading && mode === 'spinner'"
      class="spinner-placeholder"
      aria-hidden="true"
    >
      <div class="spinner-ring"></div>
    </div>

    <!-- Fallback caso a imagem falhe -->
    <div v-if="hasError && !isLoading" class="img-error">
      Falha ao carregar imagem
    </div>

    <!-- Imagem real -->
    <img
      v-show="!hasError"
      :src="src"
      :alt="alt"
      width="80%" height="75%"
      class="img-content"
      :class="{ 'is-hidden': isLoading }"
      @load="onLoad"
      @error="onError"
    />
  </div>
</template>

<style lang="scss" scoped>
.img-loader-box {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 0;
  max-width: 320px;
  border-radius: 0px;
  overflow: hidden;
}

.img-content {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Skeleton animado */
.skeleton-placeholder {
  width: 100%;
  height: 100%;
  min-height: 180px;
  background: linear-gradient(90deg, #e6e9ef 25%, #f4f6f9 50%, #e6e9ef 75%);
  background-size: 200% 100%;
  animation: skeleton-shimmer 1.4s infinite linear;
}

@keyframes skeleton-shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

/* Spinner centralizado */
.spinner-placeholder {
  width: 100%;
  height: 100%;
  min-height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.spinner-ring {
  width: 34px;
  height: 34px;
  border: 3px solid #d5dbe3;
  border-top-color: #0056b3;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.img-error {
  max-height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  color: #c62828;
  background-color: #fff5f5;
  padding: 12px;
  text-align: center;
}
</style>