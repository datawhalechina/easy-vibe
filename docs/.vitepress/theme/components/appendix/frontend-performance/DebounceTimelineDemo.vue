<script setup>
import { computed, ref } from 'vue'
import { useI18n } from '../../../composables/useI18n.js'
import { frontendPerformanceLocale } from '../../../locales/frontend-performance/index.js'

const DEBOUNCE_DELAY = 300
const TIMELINE_MS = 900

const { t } = useI18n(frontendPerformanceLocale)

const thirdInput = ref(190)

const inputs = computed(() => [
  { text: 'C', at: 0 },
  { text: 'CS', at: 80 },
  { text: 'CSS', at: thirdInput.value }
])

const lanes = computed(() => {
  const times = inputs.value.map((input) => input.at)
  return inputs.value.map((input, i) => {
    const due = input.at + DEBOUNCE_DELAY
    const cancelled = i + 1 < times.length && times[i + 1] < due
    const end = cancelled ? times[i + 1] : due
    return {
      text: input.text,
      cancelled,
      end,
      label: cancelled
        ? t('debounceTimeline.cancelledLabel', { time: end })
        : t('debounceTimeline.firedLabel', { time: end }),
      left: `${(input.at / TIMELINE_MS) * 100}%`,
      width: `${((end - input.at) / TIMELINE_MS) * 100}%`
    }
  })
})

const summary = computed(() => {
  const queries = lanes.value.filter((lane) => !lane.cancelled)
  const list = queries
    .map((lane) =>
      t('debounceTimeline.queryItem', { time: lane.end, text: lane.text })
    )
    .join(t('debounceTimeline.listSeparator'))
  return t('debounceTimeline.summary', {
    time: thirdInput.value,
    count: queries.length,
    list
  })
})
</script>

<template>
  <div class="demo-container">
    <div class="demo-header">
      <span class="icon">⏱️</span>
      <span class="title">{{ t('debounceTimeline.title') }}</span>
      <span class="subtitle">{{ t('debounceTimeline.subtitle') }}</span>
    </div>

    <div class="controls">
      <label class="slider-label">
        <span class="slider-text">{{ t('debounceTimeline.thirdLabel') }}</span>
        <input
          v-model.number="thirdInput"
          type="range"
          min="90"
          max="600"
          step="10"
          :aria-valuetext="`${thirdInput}ms`"
        />
        <span class="slider-value">{{ thirdInput }}ms</span>
      </label>
      <div class="preset-buttons">
        <button
          type="button"
          :class="{ active: thirdInput === 190 }"
          :aria-pressed="thirdInput === 190"
          @click="thirdInput = 190"
        >
          {{ t('debounceTimeline.presetBurst') }}
        </button>
        <button
          type="button"
          :class="{ active: thirdInput === 520 }"
          :aria-pressed="thirdInput === 520"
          @click="thirdInput = 520"
        >
          {{ t('debounceTimeline.presetPause') }}
        </button>
      </div>
    </div>

    <div class="lanes">
      <div
        v-for="lane in lanes"
        :key="lane.text"
        class="lane"
        :class="{ cancelled: lane.cancelled }"
      >
        <span class="lane-name">{{ lane.text }}</span>
        <div class="lane-track" aria-hidden="true">
          <div
            class="lane-bar"
            :style="{ left: lane.left, width: lane.width }"
          />
        </div>
        <span class="lane-result">{{ lane.label }}</span>
      </div>
      <div class="lane axis" aria-hidden="true">
        <span></span>
        <div class="axis-track">
          <span>0ms</span>
          <span>300ms</span>
          <span>600ms</span>
          <span>900ms</span>
        </div>
        <span></span>
      </div>
    </div>

    <div class="result" role="status" aria-live="polite">
      {{ summary }}
    </div>

    <div class="info-box">
      <span class="icon">💡</span>
      <span>{{ t('debounceTimeline.helper') }}</span>
    </div>
  </div>
</template>

<style scoped>
.demo-container {
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg-soft);
  padding: 0.75rem;
  margin: 0.5rem 0;
}

.demo-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-bottom: 0.75rem;
}

.demo-header .icon {
  font-size: 1.25rem;
}

.demo-header .title {
  font-weight: bold;
  font-size: 1rem;
}

.demo-header .subtitle {
  color: var(--vp-c-text-2);
  font-size: 0.85rem;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
}

.slider-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1 1 280px;
  font-size: 0.85rem;
  color: var(--vp-c-text-1);
}

.slider-label input[type='range'] {
  flex: 1;
  min-width: 120px;
  accent-color: var(--vp-c-brand-1);
}

.slider-value {
  min-width: 3.2rem;
  text-align: right;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.preset-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.preset-buttons button {
  padding: 0.3rem 0.7rem;
  border-radius: 6px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.2s;
}

.preset-buttons button:hover {
  border-color: var(--vp-c-brand-1);
}

.preset-buttons button.active {
  background: var(--vp-c-brand-1);
  border-color: var(--vp-c-brand-1);
  color: #fff;
}

.lanes {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-bottom: 0.75rem;
}

.lane {
  display: grid;
  grid-template-columns: 3rem 1fr 6.5rem;
  align-items: center;
  gap: 0.5rem;
}

.lane-name {
  font-weight: 700;
  font-size: 0.85rem;
  text-align: center;
  color: var(--vp-c-text-1);
}

.lane-track {
  position: relative;
  height: 1.4rem;
  border-radius: 4px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  overflow: hidden;
}

.lane-bar {
  position: absolute;
  top: 0;
  bottom: 0;
  border-radius: 3px;
  background: var(--vp-c-brand-1);
}

.lane.cancelled .lane-bar {
  background: var(--vp-c-brand-soft);
}

.lane-result {
  font-size: 0.8rem;
  text-align: right;
  white-space: nowrap;
  color: var(--vp-c-text-2);
}

.lane:not(.cancelled) .lane-result {
  color: var(--vp-c-brand-1);
  font-weight: 600;
}

.lane.axis .axis-track {
  display: flex;
  justify-content: space-between;
  font-size: 0.7rem;
  color: var(--vp-c-text-3);
  font-variant-numeric: tabular-nums;
}

.result {
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  padding: 0.5rem 0.75rem;
  margin-bottom: 0.6rem;
  font-size: 0.85rem;
  color: var(--vp-c-text-1);
}

.info-box {
  background: var(--vp-c-bg-alt);
  padding: 0.75rem;
  border-radius: 6px;
  font-size: 0.85rem;
  color: var(--vp-c-text-2);
}

.info-box .icon {
  margin-right: 0.25rem;
}

@media (max-width: 720px) {
  .lane {
    grid-template-columns: 2.5rem 1fr 5.5rem;
    gap: 0.35rem;
  }

  .lane-result {
    white-space: normal;
  }
}
</style>
