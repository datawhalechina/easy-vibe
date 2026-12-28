<script setup>
import { computed, onUnmounted, ref } from 'vue'
import { useI18n } from '../../../composables/useI18n.js'
import { computerFundamentalsLocale } from '../../../locales/computer-fundamentals/index.js'

const { t, messages } = useI18n(computerFundamentalsLocale)

const STEP_STATES = [
  { power: 'rising', cpuReset: true, pc: 'none', exec: null, active: ['power', 'cpu'], links: ['power'], ramReady: false, pill: null },
  { power: 'good', cpuReset: false, pc: 'none', exec: null, active: ['power', 'cpu'], links: ['power'], ramReady: false, pill: null },
  { power: 'good', cpuReset: false, pc: 'resetVector', exec: null, active: ['cpu'], links: [], ramReady: false, pill: null },
  { power: 'good', cpuReset: false, pc: 'resetVector', exec: null, active: ['cpu', 'flash'], links: ['flash'], ramReady: false, pill: 'addressRead' },
  { power: 'good', cpuReset: false, pc: 'resetVector', exec: 'firmware', active: ['flash', 'cpu'], links: ['flash'], ramReady: false, pill: 'dataFirst' },
  { power: 'good', cpuReset: false, pc: 'resetVector', exec: 'firmware', active: ['flash', 'ram'], links: ['flash'], ramReady: true, pill: null },
  { power: 'good', cpuReset: false, pc: 'resetVector', exec: 'firmware', active: ['flash', 'disk'], links: ['disk'], ramReady: true, pill: 'espRead' },
  { power: 'good', cpuReset: false, pc: 'bootEntry', exec: 'bootloader', active: ['cpu', 'ram', 'disk'], links: ['disk', 'ram'], ramReady: true, pill: 'handoff' }
]

const step = ref(0)
const playing = ref(false)
let timer = null

const steps = computed(() => messages.value.bootHardwareTrace.steps)

const atFirst = computed(() => step.value === 0)
const atLast = computed(() => step.value >= steps.value.length - 1)
const state = computed(() => STEP_STATES[step.value])
const stepTitle = computed(() => steps.value[step.value].title)
const stepNote = computed(() => steps.value[step.value].note)

function isActive(id) {
  return state.value.active.includes(id)
}

function isLinked(id) {
  return state.value.links.includes(id)
}

const powerText = computed(() =>
  t(`bootHardwareTrace.nodes.power.${state.value.power}`)
)

const cpuStateText = computed(() =>
  state.value.cpuReset
    ? t('bootHardwareTrace.nodes.cpu.reset')
    : t('bootHardwareTrace.nodes.cpu.running')
)

const pcText = computed(() => {
  if (state.value.pc === 'resetVector') return '0xFFFFFFF0'
  if (state.value.pc === 'bootEntry') {
    return t('bootHardwareTrace.nodes.cpu.bootEntry')
  }
  return '—'
})

const execText = computed(() => {
  if (state.value.exec === 'firmware') {
    return t('bootHardwareTrace.nodes.cpu.execFirmware')
  }
  if (state.value.exec === 'bootloader') {
    return t('bootHardwareTrace.nodes.cpu.execBootloader')
  }
  return '—'
})

const pcLine = computed(() => `PC = ${pcText.value}`)
const execLine = computed(() =>
  t('bootHardwareTrace.nodes.cpu.execLine', { name: execText.value })
)
const ramText = computed(() =>
  state.value.ramReady
    ? t('bootHardwareTrace.nodes.ram.on')
    : t('bootHardwareTrace.nodes.ram.off')
)
const pillText = computed(() =>
  state.value.pill ? t(`bootHardwareTrace.pills.${state.value.pill}`) : ''
)
const diagramLabel = computed(() =>
  t('bootHardwareTrace.diagramAlt', {
    step: step.value + 1,
    title: stepTitle.value
  })
)

function stop() {
  playing.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function go(delta) {
  stop()
  step.value = Math.min(
    steps.value.length - 1,
    Math.max(0, step.value + delta)
  )
}

function reset() {
  stop()
  step.value = 0
}

function togglePlay() {
  if (playing.value) {
    stop()
    return
  }
  if (atLast.value) step.value = 0
  playing.value = true
  timer = setInterval(() => {
    step.value += 1
    if (step.value >= steps.value.length - 1) stop()
  }, 1700)
}

onUnmounted(stop)
</script>

<template>
  <section class="boot-trace-demo" aria-labelledby="boot-trace-title">
    <header class="demo-header">
      <span class="icon" aria-hidden="true">🔌</span>
      <span id="boot-trace-title" class="title">{{
        t('bootHardwareTrace.title')
      }}</span>
      <span class="subtitle">{{ t('bootHardwareTrace.subtitle') }}</span>
    </header>

    <div class="board-wrap">
      <svg class="board" viewBox="0 0 560 372" role="img" :aria-label="diagramLabel">
        <g class="links">
          <line
            class="link"
            :class="{ active: isLinked('power') }"
            x1="90"
            y1="190"
            x2="112"
            y2="190"
          />
          <path
            class="link"
            :class="{ active: isLinked('flash') }"
            d="M254 190H330V70H392"
          />
          <line
            class="link"
            :class="{ active: isLinked('ram') }"
            x1="254"
            y1="190"
            x2="392"
            y2="190"
          />
          <path
            class="link"
            :class="{ active: isLinked('disk') }"
            d="M254 190H330V310H392"
          />
        </g>

        <g v-if="pillText" class="pill">
          <rect x="6" y="8" width="236" height="26" rx="13" />
          <text x="124" y="25" text-anchor="middle">{{ pillText }}</text>
        </g>

        <g class="node" :class="{ active: isActive('power') }">
          <rect class="node-box" x="6" y="142" width="84" height="96" rx="10" />
          <text class="t-title" x="48" y="166" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.power.title')
          }}</text>
          <text class="t-sub" x="48" y="192" text-anchor="middle">{{
            powerText
          }}</text>
        </g>

        <g class="node" :class="{ active: isActive('cpu') }">
          <rect class="node-box" x="112" y="124" width="142" height="132" rx="12" />
          <text class="t-title" x="183" y="148" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.cpu.title')
          }}</text>
          <text class="t-sub" x="183" y="170" text-anchor="middle">{{
            cpuStateText
          }}</text>
          <text class="t-val" x="183" y="192" text-anchor="middle">{{
            pcLine
          }}</text>
          <text class="t-sub" x="183" y="214" text-anchor="middle">{{
            execLine
          }}</text>
        </g>

        <g class="node" :class="{ active: isActive('flash') }">
          <rect class="node-box" x="392" y="32" width="162" height="76" rx="8" />
          <text class="t-title" x="473" y="60" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.flash.title')
          }}</text>
          <text class="t-sub" x="473" y="82" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.flash.sub')
          }}</text>
        </g>

        <g class="node" :class="{ active: isActive('ram') }">
          <rect class="node-box" x="392" y="152" width="162" height="76" rx="8" />
          <text class="t-title" x="473" y="180" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.ram.title')
          }}</text>
          <text class="t-sub" x="473" y="202" text-anchor="middle">{{
            ramText
          }}</text>
        </g>

        <g class="node" :class="{ active: isActive('disk') }">
          <rect class="node-box" x="392" y="272" width="162" height="76" rx="8" />
          <text class="t-title" x="473" y="300" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.disk.title')
          }}</text>
          <text class="t-sub" x="473" y="322" text-anchor="middle">{{
            t('bootHardwareTrace.nodes.disk.sub')
          }}</text>
        </g>
      </svg>
    </div>

    <div class="controls">
      <button type="button" class="ctrl-btn" :disabled="atFirst" @click="go(-1)">
        ← {{ t('bootHardwareTrace.controls.prev') }}
      </button>
      <button type="button" class="ctrl-btn primary" @click="togglePlay">
        {{ playing ? t('bootHardwareTrace.controls.pause') : t('bootHardwareTrace.controls.play') }}
      </button>
      <button type="button" class="ctrl-btn" :disabled="atLast" @click="go(1)">
        {{ t('bootHardwareTrace.controls.next') }} →
      </button>
      <button
        type="button"
        class="ctrl-btn"
        :disabled="atFirst && !playing"
        @click="reset"
      >
        {{ t('bootHardwareTrace.controls.reset') }}
      </button>
      <label class="step-picker">
        <span class="step-counter">{{
          t('bootHardwareTrace.stepCounter', {
            step: step + 1,
            total: steps.length
          })
        }}</span>
        <input
          v-model.number="step"
          type="range"
          min="0"
          :max="steps.length - 1"
          step="1"
          :aria-label="t('bootHardwareTrace.sliderLabel')"
          @input="stop"
        />
      </label>
    </div>

    <div class="caption" aria-live="polite">
      <strong class="caption-title">{{ stepTitle }}</strong>
      <p class="caption-note">{{ stepNote }}</p>
    </div>

    <div class="info-box">
      <span class="icon" aria-hidden="true">💡</span>
      <span>{{ t('bootHardwareTrace.helper') }}</span>
    </div>
  </section>
</template>

<style scoped>
.boot-trace-demo {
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

.board-wrap {
  overflow-x: auto;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  padding: 0.5rem;
  margin-bottom: 0.75rem;
}

.board {
  display: block;
  width: 100%;
  min-width: 460px;
  height: auto;
}

.board text {
  font-family: inherit;
  font-size: 11.5px;
  fill: var(--vp-c-text-1);
}

.board .t-title {
  font-weight: 700;
  font-size: 12.5px;
}

.board .t-sub {
  fill: var(--vp-c-text-2);
  font-size: 10.5px;
}

.board .t-val {
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 11px;
  font-weight: 600;
}

.node-box {
  fill: var(--vp-c-bg-soft);
  stroke: var(--vp-c-divider);
  stroke-width: 1.5;
  transition:
    stroke 0.2s,
    stroke-width 0.2s;
}

.node.active .node-box {
  stroke: var(--vp-c-brand-1);
  stroke-width: 2.25;
}

.link {
  fill: none;
  stroke: var(--vp-c-divider);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.link.active {
  stroke: var(--vp-c-brand-1);
  stroke-width: 3;
  stroke-dasharray: 7 5;
  animation: boot-trace-dash 0.9s linear infinite;
}

@keyframes boot-trace-dash {
  to {
    stroke-dashoffset: -24;
  }
}

@media (prefers-reduced-motion: reduce) {
  .link.active {
    animation: none;
  }
}

.pill rect {
  fill: var(--vp-c-brand-soft);
  stroke: var(--vp-c-brand-1);
  stroke-width: 1.25;
}

.pill text {
  font-size: 10.5px;
  font-weight: 600;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.ctrl-btn {
  padding: 0.3rem 0.7rem;
  border-radius: 6px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.2s;
}

.ctrl-btn:hover:not(:disabled) {
  border-color: var(--vp-c-brand-1);
}

.ctrl-btn:disabled {
  opacity: 0.45;
  cursor: default;
}

.ctrl-btn.primary {
  background: var(--vp-c-brand-1);
  border-color: var(--vp-c-brand-1);
  color: #fff;
}

.step-picker {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1 1 220px;
  font-size: 0.8rem;
  color: var(--vp-c-text-2);
  white-space: nowrap;
}

.step-picker input[type='range'] {
  flex: 1;
  min-width: 100px;
  accent-color: var(--vp-c-brand-1);
}

.step-counter {
  font-variant-numeric: tabular-nums;
}

.caption {
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  padding: 0.5rem 0.75rem;
  margin-bottom: 0.6rem;
}

.caption-title {
  display: block;
  font-size: 0.88rem;
  color: var(--vp-c-text-1);
  margin-bottom: 0.25rem;
}

.caption-note {
  margin: 0;
  font-size: 0.83rem;
  line-height: 1.55;
  color: var(--vp-c-text-2);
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
  .step-picker {
    flex-basis: 100%;
  }
}
</style>
