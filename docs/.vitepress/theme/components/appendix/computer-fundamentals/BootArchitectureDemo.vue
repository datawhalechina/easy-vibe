<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { useI18n } from '../../../composables/useI18n.js'
import { computerFundamentalsLocale } from '../../../locales/computer-fundamentals/index.js'

const { t, messages } = useI18n(computerFundamentalsLocale)

const COLORS = { signal: '#ffbf6a', request: '#79b5ff', data: '#5aebc9' }

// [from, to, label, captionX, captionY, points]
const WIRES = {
  button: ['btn', 'ctrl', 'PWRBTN#', 259, 46, [[200, 55], [318, 55]]],
  standby: ['psu', 'ctrl', '+5VSB', 259, 120, [[79, 184], [79, 115], [339, 115], [339, 94]]],
  on: ['ctrl', 'psu', 'PS_ON#', 259, 144, [[406, 94], [406, 139], [117, 139], [117, 184]]],
  good: ['psu', 'ctrl', 'PWR_OK', 259, 168, [[155, 184], [155, 163], [475, 163], [475, 94]]],
  supply: ['psu', 'vrm', '+12 V', 259, 213, [[200, 222], [318, 222]]],
  voltage: ['vrm', 'cpu', '@voltage', 555, 213, [[506, 222], [604, 222]]],
  reset: ['ctrl', 'cpu', '@reset', 555, 46, [[506, 55], [604, 55]]],
  spi: ['pch', 'flash', 'SPI', 259, 331, [[318, 344], [200, 344]]],
  dmi: ['cpu', 'pch', 'DMI', 524, 318, [[626, 260], [626, 279], [546, 279], [546, 344], [506, 344]]],
  ddr: ['cpu', 'ram', '@ddr', 777, 300, [[739, 260], [739, 330]]],
  pcie: ['pch', 'ssd', 'PCIe', 448, 411, [[412, 383], [412, 428]]],
  direct: ['cpu', 'ssd', 'PCIe', 542, 456, [[666, 260], [666, 292], [572, 292], [572, 466], [506, 466]]],
  graphics: ['cpu', 'gpu', 'PCIe', 857, 44, [[808, 55], [906, 55]]],
  video: ['gpu', 'monitor', 'HDMI / DP', 1053, 184, [[1003, 146], [1003, 211]]]
}

const STEPS = [
  { links: { standby: 'signal' }, target: 'btn', screen: 'off' },
  { links: { button: 'signal', on: 'signal' }, target: 'ctrl', screen: 'off' },
  { links: { supply: 'signal', voltage: 'signal', good: 'signal' }, target: 'vrm', screen: 'off' },
  { links: { reset: 'signal' }, target: 'cpu', screen: 'off' },
  { links: { dmi: 'read', spi: 'read' }, target: 'flash', screen: 'off' },
  { links: { ddr: 'read' }, target: 'ram', screen: 'off' },
  { links: { ddr: 'read', graphics: 'data', video: 'data' }, target: 'monitor', screen: 'logo' },
  { links: { ddr: 'data' }, target: 'ssd', screen: 'logo', disk: true, files: ['esp'] },
  { links: { ddr: 'data' }, target: 'ssd', screen: 'loading', disk: true, files: ['esp', 'os'] },
  { links: { ddr: 'data' }, target: 'ram', screen: 'loading', disk: true, files: ['os'] },
  { links: { ddr: 'both', graphics: 'data', video: 'data' }, target: 'ram', screen: 'login', disk: true, files: ['os'] },
  { links: { ddr: 'read', graphics: 'data', video: 'data' }, target: 'monitor', screen: 'desktop' }
]

const LAST = STEPS.length - 1

const step = ref(0)
const direct = ref(false)
const playing = ref(false)
const scroller = ref(null)
const board = ref(null)
let timer = null

const steps = computed(() => messages.value.bootArchitecture.steps)
const labels = computed(() => messages.value.bootArchitecture.labels)
const stepInfo = computed(() => steps.value[step.value])

const scene = computed(() => {
  const s = STEPS[step.value]
  const links = { ...s.links }
  if (s.disk) {
    if (direct.value) {
      links.direct = 'read'
    } else {
      links.pcie = 'read'
      links.dmi = 'read'
    }
  }
  return { ...s, links }
})

const activeNodes = computed(() => {
  const set = new Set()
  for (const key of Object.keys(scene.value.links)) {
    const wire = WIRES[key]
    if (wire) {
      set.add(wire[0])
      set.add(wire[1])
    }
  }
  return set
})

function linePath(points, offset = 0) {
  const normals = points
    .slice(1)
    .map(([x, y], i) => [-Math.sign(y - points[i][1]), Math.sign(x - points[i][0])])
  return points
    .map(([x, y], i) => {
      const [ax, ay] = normals[i - 1] || [0, 0]
      const [bx, by] = normals[i] || [0, 0]
      return `${i ? 'L' : 'M'}${x + offset * (ax + bx)} ${y + offset * (ay + by)}`
    })
    .join(' ')
}

const wireList = computed(() =>
  Object.entries(WIRES).filter(([id]) => id !== (direct.value ? 'pcie' : 'direct'))
)

const tracks = computed(() =>
  wireList.value.map(([id, wire]) => ({ id, d: linePath(wire[5]) }))
)

const flows = computed(() => {
  const list = []
  for (const [id, wire] of wireList.value) {
    const mode = scene.value.links[id]
    if (!mode) continue
    const pts = wire[5]
    if (mode === 'read' || mode === 'both') {
      const out = mode === 'read' ? 'request' : 'data'
      list.push({ key: id + '-out', dir: out, color: COLORS[out], d: linePath(pts, 3.5) })
      list.push({ key: id + '-back', dir: 'data', color: COLORS.data, d: linePath([...pts].reverse(), 3.5) })
    } else {
      list.push({ key: id, dir: mode, color: COLORS[mode], d: linePath(pts) })
    }
  }
  return list
})

const captions = computed(() =>
  wireList.value.map(([id, wire]) => {
    const mode = scene.value.links[id]
    const raw = wire[2]
    const label = raw.startsWith('@') ? t(`bootArchitecture.wireLabels.${raw.slice(1)}`) : raw
    return {
      id,
      x: wire[3],
      y: wire[4],
      label,
      cls: mode === 'read' || mode === 'both' ? 'data' : mode || ''
    }
  })
)

const markers = Object.entries(COLORS).map(([dir, color]) => ({ dir, color }))

const idle = computed(() => step.value === 0)
const powerColor = computed(() => (idle.value ? '#ffbf6a' : '#9db2cb'))
const screen = computed(() => scene.value.screen)
const screenLabel = computed(() => t(`bootArchitecture.labels.screens.${screen.value}`))
const fileList = computed(() => scene.value.files || [])

const cores = computed(() =>
  Array.from({ length: 6 }, (_, i) => ({
    x: -24 + 17 * (i % 3),
    y: -24 + 19 * Math.floor(i / 3),
    opacity: i === 0 && step.value >= 4 ? 1 : 0.52
  }))
)

const cpuStateText = computed(() =>
  step.value < 4 ? labels.value.cpuState : labels.value.cpuRunning
)

const ramStatus = computed(() => (step.value < 5 ? 'init' : step.value === 5 ? 'trained' : 'ok'))
const ramStatusText = computed(() => labels.value.ramStatus[ramStatus.value])

const ramRows = computed(() => {
  const n = step.value
  const boot =
    n < 7 ? 'none' : n === 7 ? 'managerLoaded' : n === 8 ? 'managerRunning' : n === 9 ? 'loaderRunning' : 'exited'
  const kernel = n < 9 ? 'none' : n === 9 ? 'loaded' : 'running'
  const driver = n < 9 ? 'none' : n === 9 ? 'loaded' : 'staged'
  return [
    {
      key: 'boot',
      y: 416,
      name: labels.value.ramRows.boot,
      value: labels.value.bootStates[boot],
      flag: n >= 7 && n <= 9 ? 'ready' : ''
    },
    {
      key: 'kernel',
      y: 449,
      name: labels.value.ramRows.kernel,
      value: labels.value.kernelStates[kernel],
      flag: n === 9 ? 'waiting' : n >= 10 ? 'ready' : ''
    },
    {
      key: 'driver',
      y: 482,
      name: labels.value.ramRows.driver,
      value: labels.value.driverStates[driver],
      flag: n === 9 ? 'waiting' : n >= 10 ? 'ready' : ''
    }
  ]
})

const partitions = computed(() => [
  {
    key: 'esp',
    x: 153,
    w: 159,
    name: labels.value.esp,
    file: labels.value.espFile,
    reading: fileList.value.includes('esp')
  },
  {
    key: 'os',
    x: 320,
    w: 176,
    name: labels.value.os,
    file: labels.value.osFile,
    reading: fileList.value.includes('os')
  }
])

const figureDesc = computed(() =>
  t('bootArchitecture.figureDesc', {
    trace: stepInfo.value.trace.join(' → '),
    cpu: stepInfo.value.cpu,
    screen: screenLabel.value,
    route: direct.value
      ? t('bootArchitecture.routeDescCpu')
      : t('bootArchitecture.routeDescPch')
  })
)

const powerBtnAria = computed(() =>
  idle.value ? labels.value.pressOnAria : labels.value.pressOffAria
)

const stepBadge = computed(() =>
  t('bootArchitecture.stepBadge', {
    current: pad(step.value + 1),
    total: steps.value.length,
    name: stepInfo.value.short
  })
)

const playLabel = computed(() =>
  playing.value
    ? t('bootArchitecture.controls.pause')
    : step.value === LAST
      ? t('bootArchitecture.controls.replay')
      : t('bootArchitecture.controls.play')
)

function pad(value) {
  return String(value).padStart(2, '0')
}

function nodeClass(id) {
  const isActive = activeNodes.value.has(id)
  return { active: isActive, powered: isActive && step.value <= 3 }
}

function go(index, automatic = false) {
  if (!automatic || index >= LAST) pause()
  step.value = Math.min(LAST, Math.max(0, index))
}

function pause() {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  playing.value = false
}

function togglePlay() {
  if (playing.value) {
    pause()
    return
  }
  if (step.value === LAST) step.value = 0
  playing.value = true
  timer = setInterval(() => go(step.value + 1, true), 8000)
}

function togglePower() {
  go(step.value === 0 ? 1 : 0)
}

function setPort(value) {
  pause()
  direct.value = value
}

function centerOnTarget() {
  const sc = scroller.value
  const svg = board.value
  if (!sc || !svg || sc.scrollWidth <= sc.clientWidth + 1) return
  const target = STEPS[step.value].target
  const node = svg.querySelector(`[data-node="${target}"] .case`)
  if (!node) return
  const rect = node.getBoundingClientRect()
  sc.scrollLeft +=
    rect.left + rect.width / 2 - sc.getBoundingClientRect().left - sc.clientWidth / 2
}

function onKeydown(event) {
  if (event.altKey || event.ctrlKey || event.metaKey || event.shiftKey) return
  if (event.target.closest('select, input, textarea, [contenteditable]')) return
  const map = { ArrowLeft: step.value - 1, ArrowRight: step.value + 1, Home: 0, End: LAST }
  const dest = map[event.key]
  if (typeof dest === 'number') {
    event.preventDefault()
    go(dest)
  }
}

function onVisibility() {
  if (document.hidden) pause()
}

watch(step, () => {
  nextTick(centerOnTarget)
})

onMounted(() => {
  document.addEventListener('visibilitychange', onVisibility)
})

onUnmounted(() => {
  document.removeEventListener('visibilitychange', onVisibility)
  pause()
})
</script>

<template>
  <div class="boot-arch-demo" @keydown="onKeydown">
    <div class="demo-header">
      <span class="icon" aria-hidden="true">🖥️</span>
      <span class="title">{{ t('bootArchitecture.title') }}</span>
      <span class="subtitle">{{ t('bootArchitecture.subtitle') }}</span>
    </div>

    <div class="step-chips" role="group" :aria-label="t('bootArchitecture.stepNavLabel')">
      <button
        v-for="(item, index) in steps"
        :key="index"
        type="button"
        class="step-chip"
        :class="{ active: step === index }"
        :aria-pressed="step === index"
        @click="go(index)"
      >
        <span class="chip-index">{{ pad(index + 1) }}</span>{{ item.short }}
      </button>
    </div>

    <div class="controls">
      <div class="control-buttons">
        <button
          type="button"
          class="ctrl-btn"
          :disabled="step === 0 && !playing"
          :title="t('bootArchitecture.controls.reset')"
          :aria-label="t('bootArchitecture.controls.reset')"
          @click="go(0)"
        >
          ↺
        </button>
        <button type="button" class="ctrl-btn" :disabled="step === 0" @click="go(step - 1)">
          ← {{ t('bootArchitecture.controls.prev') }}
        </button>
        <button type="button" class="ctrl-btn primary" :aria-pressed="playing" @click="togglePlay">
          {{ playLabel }}
        </button>
        <button type="button" class="ctrl-btn" :disabled="step === LAST" @click="go(step + 1)">
          {{ t('bootArchitecture.controls.next') }} →
        </button>
      </div>
      <span class="step-badge" aria-live="polite">{{ stepBadge }}</span>
    </div>

    <div class="meta-row">
      <div class="legend" :aria-label="t('bootArchitecture.legend.label')">
        <span class="key"><i class="line wire"></i>{{ t('bootArchitecture.legend.wire') }}</span>
        <span class="key"><i class="line signal"></i>{{ t('bootArchitecture.legend.signal') }}</span>
        <span class="key"><i class="line request"></i>{{ t('bootArchitecture.legend.request') }}</span>
        <span class="key"><i class="line data"></i>{{ t('bootArchitecture.legend.data') }}</span>
      </div>
      <div class="route">
        <span>{{ t('bootArchitecture.route.label') }}</span>
        <div class="route-options" role="group" :aria-label="t('bootArchitecture.route.label')">
          <button type="button" :class="{ active: !direct }" :aria-pressed="!direct" @click="setPort(false)">
            {{ t('bootArchitecture.route.pch') }}
          </button>
          <button type="button" :class="{ active: direct }" :aria-pressed="direct" @click="setPort(true)">
            {{ t('bootArchitecture.route.cpu') }}
          </button>
        </div>
      </div>
    </div>

    <div
      ref="scroller"
      class="schematic"
      tabindex="0"
      role="region"
      :aria-label="t('bootArchitecture.diagramTitle')"
    >
      <svg
        ref="board"
        class="arch-canvas"
        viewBox="0 0 1120 520"
        xmlns="http://www.w3.org/2000/svg"
        role="group"
        aria-labelledby="bootArchTitle bootArchDesc"
      >
        <title id="bootArchTitle">{{ t('bootArchitecture.diagramTitle') }}</title>
        <desc id="bootArchDesc">{{ figureDesc }}</desc>
        <defs>
          <linearGradient id="steel" x1="0" x2="0" y1="0" y2="1">
            <stop stop-color="#182b42" />
            <stop offset="1" stop-color="#112034" />
          </linearGradient>
          <linearGradient id="chipFace" x1="0" x2="1" y1="0" y2="1">
            <stop stop-color="#426380" />
            <stop offset=".46" stop-color="#253f58" />
            <stop offset="1" stop-color="#142a3f" />
          </linearGradient>
          <linearGradient id="wall" x1="0" x2="1" y1="0" y2="1">
            <stop stop-color="#16398b" />
            <stop offset=".56" stop-color="#126aa5" />
            <stop offset="1" stop-color="#40dbbc" />
          </linearGradient>
          <clipPath id="displayClip">
            <rect x="866" y="221" width="222" height="123" rx="4" />
          </clipPath>
          <g id="fan">
            <circle r="19" fill="#0c1928" stroke="currentColor" stroke-width="1.2" />
            <path
              fill="currentColor"
              opacity=".75"
              d="M0-3Q-6-10 2-16Q12-15 10-11Q4-9 3-2 M3 0Q10-6 16 2Q15 12 11 10Q9 4 2 3 M0 3Q6 10-2 16Q-12 15-10 11Q-4 9-3 2 M-3 0Q-10 6-16-2Q-15-12-11-10Q-9-4-2-3"
            />
            <circle r="3.5" fill="currentColor" />
          </g>
          <g id="chipPins" stroke="currentColor" stroke-width="2">
            <path d="M-30-43v8m10-8v8m10-8v8m10-8v8m10-8v8m10-8v8m10-8v8" />
          </g>
          <g id="pinRow" stroke="currentColor" stroke-width="3">
            <path d="M-12-14v7m8-7v7m8-7v7m8-7v7" />
          </g>
          <g
            id="bootMark"
            fill="none"
            stroke="#74f8d5"
            stroke-linejoin="round"
            stroke-linecap="round"
            stroke-width="3"
          >
            <path d="m-17 6 9-16h16l9 16-9 5H-8Z M-8 11 0-3 8 11" />
          </g>
          <marker
            v-for="marker in markers"
            :id="'head-' + marker.dir"
            :key="marker.dir"
            viewBox="0 0 9 9"
            markerWidth="9"
            markerHeight="9"
            refX="9"
            refY="4.5"
            markerUnits="userSpaceOnUse"
            orient="auto"
          >
            <path d="M0 0L9 4.5 0 9Z" :fill="marker.color" />
          </marker>
        </defs>

        <g aria-hidden="true">
          <path v-for="track in tracks" :key="'track-' + track.id" class="wire" :d="track.d" />
          <g
            v-for="flow in flows"
            :key="'flow-' + flow.key"
            :color="flow.color"
            :data-direction="flow.dir"
          >
            <path class="path" :d="flow.d" :marker-end="`url(#head-${flow.dir})`" />
            <path class="pulse" :d="flow.d" />
          </g>
          <text
            v-for="caption in captions"
            :key="'caption-' + caption.id"
            class="cable-label"
            :class="caption.cls"
            :x="caption.x"
            :y="caption.y"
          >
            {{ caption.label }}
          </text>
        </g>

        <g
          data-node="btn"
          class="node"
          :class="nodeClass('btn')"
          role="button"
          tabindex="0"
          :style="{ color: powerColor }"
          :aria-label="powerBtnAria"
          @click="togglePower"
          @keydown.enter.prevent="togglePower"
          @keydown.space.prevent="togglePower"
        >
          <rect class="case" x="20" y="16" width="180" height="78" rx="11" />
          <g
            transform="translate(54 55)"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle r="22" fill="#122232" stroke="currentColor" opacity=".85" />
            <path d="M-7-9a12 12 0 1 0 14 0M0-14V0" stroke-width="2.6" />
          </g>
          <text x="133" y="52" class="name">{{ labels.powerBtn }}</text>
          <text x="133" y="74" class="small em">{{ idle ? labels.pressOn : labels.pressOff }}</text>
        </g>

        <g data-node="ctrl" class="node" :class="nodeClass('ctrl')">
          <rect class="case" x="318" y="16" width="188" height="78" rx="11" />
          <text x="412" y="37" class="board-cn">{{ labels.ctrlTitle }}</text>
          <text x="412" y="58" class="board-en">{{ labels.ctrlEn }}</text>
          <text x="412" y="79" class="board-opt">{{ labels.ctrlSub }}</text>
        </g>

        <g data-node="psu" class="node" :class="nodeClass('psu')">
          <rect class="case" x="20" y="184" width="180" height="76" rx="11" />
          <g
            transform="translate(48 222)"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle r="16" />
            <path d="M2-12-8 2h7l-1 10L8-2H1Z" fill="currentColor" stroke-width="1" />
          </g>
          <text x="131" y="219" class="name">{{ labels.psuTitle }}</text>
          <text x="131" y="241" class="small">{{ step < 2 ? labels.psuIdle : labels.psuOn }}</text>
        </g>

        <g data-node="vrm" class="node" :class="nodeClass('vrm')">
          <rect class="case" x="318" y="184" width="188" height="76" rx="11" />
          <g
            transform="translate(346 222)"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M-15 9h5V-8h6V9h6V-8h6V9h7" />
            <path opacity=".55" d="M-15-14h30m-30 29h30" />
          </g>
          <text x="433" y="219" class="name">{{ labels.vrmTitle }}</text>
          <text x="433" y="241" class="small">{{ labels.vrmSub }}</text>
        </g>

        <g data-node="flash" class="node" :class="nodeClass('flash')">
          <rect class="case" x="20" y="306" width="180" height="77" rx="11" />
          <g
            transform="translate(48 344.5)"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <use href="#pinRow" />
            <use href="#pinRow" transform="rotate(180)" />
            <rect x="-16" y="-9" width="32" height="18" rx="2" fill="#122437" />
            <circle cx="-10" cy="-3" r="1.3" fill="currentColor" />
          </g>
          <text x="131" y="341.5" class="name">{{ labels.flashTitle }}</text>
          <text x="131" y="363.5" class="small">{{ labels.flashSub }}</text>
        </g>

        <g data-node="pch" class="node" :class="nodeClass('pch')">
          <rect class="case" x="318" y="306" width="188" height="77" rx="11" />
          <text x="412" y="327" class="board-cn">{{ labels.pchTitle }}</text>
          <text x="412" y="348" class="board-en">{{ labels.pchEn }}</text>
          <text x="412" y="369" class="board-opt">{{ labels.pchSub }}</text>
        </g>

        <g data-node="cpu" class="node" :class="nodeClass('cpu')">
          <rect class="case" x="604" y="16" width="204" height="244" rx="11" />
          <g transform="translate(706 74)">
            <use
              v-for="deg in [0, 90, 180, 270]"
              :key="deg"
              href="#chipPins"
              :transform="`rotate(${deg})`"
            />
            <rect
              x="-36"
              y="-36"
              width="72"
              height="72"
              rx="7"
              fill="url(#chipFace)"
              stroke="currentColor"
              stroke-width="1.8"
            />
            <rect x="-29" y="-29" width="58" height="58" rx="3" fill="#0b1a2a" />
            <rect
              v-for="(core, index) in cores"
              :key="index"
              :x="core.x"
              :y="core.y"
              width="14"
              height="16"
              rx="1.8"
              fill="currentColor"
              :opacity="core.opacity"
            />
            <path d="M-24 16h48v8h-48Z" fill="currentColor" opacity=".7" />
          </g>
          <text x="706" y="143" class="name">{{ labels.cpuTitle }}</text>
          <text x="706" y="165" class="small">{{ labels.cpuSub }}</text>
          <rect x="616" y="181" width="180" height="66" rx="8" fill="#091729" opacity=".88" />
          <text x="706" y="204" class="mini">{{ cpuStateText }}</text>
          <text
            x="706"
            y="229"
            class="dynamic"
            :class="{ mono: stepInfo.cpu.includes('.efi') }"
          >
            {{ stepInfo.cpu }}
          </text>
        </g>

        <g data-node="ram" class="node" :class="nodeClass('ram')">
          <rect class="case" x="604" y="330" width="204" height="174" rx="11" />
          <text x="706" y="357" class="name">{{ labels.ramTitle }}</text>
          <text x="706" y="379" class="small dynamic">{{ ramStatusText }}</text>
          <path d="M618 390h176" stroke="#345067" />
          <g v-for="row in ramRows" :key="row.key" :data-status="row.key" :class="row.flag">
            <circle class="state-dot" cx="622" :cy="row.y - 5" r="3.2" />
            <text x="632" :y="row.y" class="small left">{{ row.name }}</text>
            <text x="794" :y="row.y" class="memory right">{{ row.value }}</text>
          </g>
        </g>

        <g data-node="ssd" class="node" :class="nodeClass('ssd')">
          <rect class="case" x="20" y="428" width="486" height="76" rx="11" />
          <text x="88" y="462" class="name">{{ labels.ssdTitle }}</text>
          <text x="88" y="484" class="mini">{{ labels.ssdSub }}</text>
          <g
            v-for="part in partitions"
            :key="part.key"
            :data-part="part.key"
            :class="{ reading: part.reading }"
          >
            <rect class="partition" :x="part.x" y="437" :width="part.w" height="58" rx="7" />
            <text :x="part.x + part.w / 2" y="459" class="small">{{ part.name }}</text>
            <text :x="part.x + part.w / 2" y="481" class="mini mono">{{ part.file }}</text>
          </g>
        </g>

        <g data-node="gpu" class="node" :class="nodeClass('gpu')">
          <rect class="case" x="906" y="16" width="194" height="130" rx="11" />
          <g transform="translate(1003 56)">
            <rect
              x="-67"
              y="-24"
              width="134"
              height="48"
              rx="6"
              fill="#0c1a2a"
              stroke="currentColor"
              stroke-width="1.3"
            />
            <path d="M-73-28V28m-4-56h4M-53 28h21m4 0h55" stroke="currentColor" stroke-width="3" />
            <use href="#fan" x="-31" />
            <use href="#fan" x="28" />
            <path d="M55-13V13m5-26V13" stroke="currentColor" opacity=".6" />
          </g>
          <text x="1003" y="108" class="name">{{ labels.gpuTitle }}</text>
          <text x="1003" y="129" class="small">{{ labels.gpuSub }}</text>
        </g>

        <g data-node="monitor" class="node" :class="nodeClass('monitor')">
          <rect class="case" x="854" y="211" width="246" height="146" rx="11" />
          <rect x="866" y="221" width="222" height="123" rx="4" fill="#030811" />
          <g clip-path="url(#displayClip)" :data-screen="screen">
            <template v-if="screen === 'logo'">
              <use href="#bootMark" x="977" y="270" />
              <text x="977" y="309" class="mono">UEFI</text>
            </template>
            <g v-else-if="screen === 'loading'" class="spin">
              <circle
                cx="977"
                cy="281"
                r="14"
                fill="none"
                stroke="#93d3ff"
                stroke-width="3.4"
                stroke-dasharray="56 33"
                stroke-linecap="round"
              />
            </g>
            <template v-else-if="screen === 'login'">
              <rect x="866" y="221" width="222" height="123" fill="url(#wall)" opacity=".72" />
              <circle cx="977" cy="272" r="24" fill="#0f355c" />
              <circle cx="977" cy="265" r="8" fill="#dff2ff" />
              <path d="M963 285q14-25 28 0" fill="#dff2ff" />
              <text x="977" y="319" class="small">{{ labels.signIn }}</text>
            </template>
            <template v-else-if="screen === 'desktop'">
              <rect x="866" y="221" width="222" height="123" fill="url(#wall)" />
              <path d="M866 310Q971 264 1017 304T1110 231V350H866Z" fill="#1b4d97" opacity=".8" />
              <path d="M973 350q73-101 129-75v78" fill="#37a5cb" />
              <path d="M878 234h12v11h-12Zm0 22h12v11h-12Z" fill="#bffcee" />
              <rect x="927" y="244" width="109" height="71" rx="5" fill="#eaf3ff" />
              <path d="M927 259h109" stroke="#c5d2de" />
              <circle cx="1028" cy="252" r="2" fill="#ed8686" />
              <path d="M938 270h24v34h-24Z" fill="#c2d9f0" />
              <path d="M971 273h53m-53 9h41m-41 9h48m-48 9h24" stroke="#568dc0" stroke-width="3" />
              <rect x="866" y="328" width="222" height="16" fill="#092440" opacity=".91" />
              <path d="M950 332h8v8h-8Z" fill="#80c8ff" />
              <path d="M966 332h8v8h-8Z" fill="#f1c468" />
              <circle cx="986" cy="336" r="4" fill="#49badf" />
              <circle cx="1002" cy="336" r="4" fill="#70dfc3" />
              <path d="M1047 295v16l5-5 6-1Z" stroke="#162a48" fill="white" />
            </template>
          </g>
          <circle cx="1080" cy="350" r="2" :fill="screen === 'off' ? '#70829d' : '#51e4bd'" />
          <path d="M959 357H995L1001 387H953Z" fill="#2d4763" />
          <rect x="929" y="385" width="96" height="6" rx="3" fill="#526b88" />
          <text x="977" y="426" class="name">{{ labels.monitorTitle }}</text>
          <text x="977" y="451" class="small dynamic">{{ screenLabel }}</text>
        </g>
      </svg>
    </div>

    <div class="caption" aria-live="polite">
      <div class="trace-chain">
        <span class="trace-label">{{ t('bootArchitecture.traceLabel') }}</span>
        <template v-for="(part, index) in stepInfo.trace" :key="index">
          <span v-if="index" class="trace-arrow" aria-hidden="true">→</span>
          <span class="trace-step">{{ part }}</span>
        </template>
      </div>
      <h4 class="caption-title">{{ stepInfo.title }}</h4>
      <p class="caption-note" v-html="stepInfo.desc"></p>
    </div>

    <div class="info-box">
      <span class="icon" aria-hidden="true">💡</span>
      <span>{{ t('bootArchitecture.helper') }}</span>
    </div>
  </div>
</template>

<style scoped>
.boot-arch-demo {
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

.step-chips {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.35rem;
  margin-bottom: 0.6rem;
}

.step-chip {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.28rem 0.45rem;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-2);
  font-size: 0.76rem;
  line-height: 1.3;
  text-align: left;
  cursor: pointer;
  transition: all 0.15s;
}

.step-chip:hover {
  border-color: var(--vp-c-brand-1);
  color: var(--vp-c-text-1);
}

.step-chip.active {
  background: var(--vp-c-brand-1);
  border-color: var(--vp-c-brand-1);
  color: #fff;
  font-weight: 600;
}

.chip-index {
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 0.7rem;
  opacity: 0.75;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.control-buttons {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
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

.step-badge {
  margin-left: auto;
  font-size: 0.8rem;
  color: var(--vp-c-text-2);
  font-variant-numeric: tabular-nums;
}

.meta-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem 1rem;
  margin-bottom: 0.6rem;
}

.legend {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem 0.9rem;
  font-size: 0.75rem;
  color: var(--vp-c-text-2);
}

.key {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  white-space: nowrap;
}

.line {
  position: relative;
  display: inline-block;
  width: 18px;
  height: 2px;
  border-radius: 1px;
}

.line::after {
  content: '';
  position: absolute;
  right: -2px;
  top: -3px;
  width: 0;
  height: 0;
  border-left: 5px solid currentColor;
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
}

.line.wire {
  background: #7589a4;
  color: #7589a4;
}

.line.signal {
  background: #ffbf6a;
  color: #ffbf6a;
}

.line.request {
  background: #79b5ff;
  color: #79b5ff;
}

.line.data {
  background: #5aebc9;
  color: #5aebc9;
}

.route {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.75rem;
  color: var(--vp-c-text-2);
  white-space: nowrap;
}

.route-options {
  display: inline-flex;
  gap: 2px;
  padding: 2px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
}

.route-options button {
  border: 0;
  background: transparent;
  color: var(--vp-c-text-2);
  font-size: 0.74rem;
  padding: 0.12rem 0.5rem;
  border-radius: 4px;
  cursor: pointer;
}

.route-options button.active {
  background: var(--vp-c-brand-1);
  color: #fff;
}

.schematic {
  overflow-x: auto;
  background-color: #0b1626;
  background-image: radial-gradient(#223045 0.8px, transparent 0.9px);
  background-size: 18px 18px;
  border-radius: 8px;
  margin-bottom: 0.6rem;
}

.schematic:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 2px;
}

.arch-canvas {
  width: 100%;
  height: auto;
  display: block;
  min-width: 846px;
  font-family: 'Segoe UI', 'Microsoft YaHei', 'PingFang SC', sans-serif;
}

.arch-canvas text {
  text-anchor: middle;
  fill: #d7e5f6;
  font-size: 16px;
  font-weight: 600;
  pointer-events: none;
}

.arch-canvas .small {
  fill: #a5bad1;
  font-size: 14px;
  font-weight: 400;
}

.arch-canvas .mini {
  font-size: 13px;
  fill: #9eb6ce;
  font-weight: 400;
}

.arch-canvas .left {
  text-anchor: start;
}

.arch-canvas .right {
  text-anchor: end;
}

.arch-canvas .mono {
  font-family: Consolas, monospace;
}

.arch-canvas .node {
  color: #86a1bf;
}

.arch-canvas .node.active {
  color: #5aebc9;
}

.arch-canvas .node.powered {
  color: #ffbf6a;
}

.arch-canvas .case {
  stroke: #38516d;
  stroke-width: 1.35;
  fill: url(#steel);
}

.arch-canvas .node.active > .case {
  stroke: currentColor;
  stroke-width: 2;
  fill: #103032;
}

.arch-canvas .node.powered > .case {
  fill: #2a2929;
}

.arch-canvas .node.active .dynamic,
.arch-canvas .em {
  fill: currentColor;
}

.arch-canvas .node.active .name {
  fill: #fff;
}

.arch-canvas [data-node='ctrl'] > .case {
  stroke-dasharray: 5 3;
}

.arch-canvas .board-cn {
  font-size: 15px;
  fill: #ebf5ff;
  font-weight: 600;
}

.arch-canvas .board-en {
  font-size: 13px;
  fill: #b2cce4;
  font-weight: 400;
}

.arch-canvas .board-opt {
  font-size: 13px;
  fill: #89dacd;
  font-weight: 500;
}

.arch-canvas .cable-label {
  fill: #a4bad2;
  font-size: 13.5px;
  font-weight: 500;
  stroke: #0b1626;
  stroke-width: 5px;
  stroke-linejoin: round;
  paint-order: stroke;
}

.arch-canvas .cable-label.signal {
  fill: #ffbf6a;
}

.arch-canvas .cable-label.data {
  fill: #5aebc9;
}

.arch-canvas .cable-label.request {
  fill: #79b5ff;
}

.arch-canvas .wire {
  fill: none;
  stroke: #475f79;
  stroke-width: 1.7;
  stroke-linejoin: round;
}

.arch-canvas .path {
  fill: none;
  stroke: currentColor;
  stroke-width: 2.4;
  stroke-linejoin: round;
}

.arch-canvas .pulse {
  fill: none;
  stroke: #fff;
  stroke-width: 2.3;
  opacity: 0.9;
  stroke-dasharray: 3 27;
  stroke-linecap: round;
  animation: boot-arch-flow 1.05s linear infinite;
}

.arch-canvas .spin {
  animation: boot-arch-spin 1.1s linear infinite;
  transform-origin: 977px 281px;
}

.arch-canvas .partition {
  fill: #0a1727;
  stroke: #324b65;
  stroke-width: 1.25;
}

.arch-canvas .reading > .partition {
  stroke: #70e7cb;
  fill: #123a3d;
}

.arch-canvas .reading .small {
  fill: #a5fae5;
}

.arch-canvas .memory {
  fill: #daebfa;
  font-size: 14px;
}

.arch-canvas .state-dot {
  fill: #546982;
}

.arch-canvas .ready .state-dot {
  fill: #5aebc9;
}

.arch-canvas .waiting .state-dot {
  fill: #ffbf6a;
}

.arch-canvas [data-node='btn'] {
  cursor: pointer;
  outline: none;
}

.arch-canvas [data-node='btn']:hover .case,
.arch-canvas [data-node='btn']:focus-visible .case {
  stroke: #fff;
  stroke-width: 2.5;
}

@keyframes boot-arch-flow {
  to {
    stroke-dashoffset: -30;
  }
}

@keyframes boot-arch-spin {
  to {
    transform: rotate(360deg);
  }
}

.caption {
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  padding: 0.5rem 0.75rem;
  margin-bottom: 0.6rem;
}

.trace-chain {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.25rem 0.35rem;
  margin-bottom: 0.35rem;
  font-size: 0.78rem;
  color: var(--vp-c-text-2);
}

.trace-label {
  font-size: 0.72rem;
  color: var(--vp-c-text-3);
  margin-right: 0.15rem;
}

.trace-arrow {
  color: var(--vp-c-text-3);
}

.trace-step {
  display: inline-flex;
  padding: 0.06rem 0.42rem;
  border-radius: 999px;
  background: var(--vp-c-bg-alt);
  border: 1px solid var(--vp-c-divider);
  white-space: nowrap;
}

.caption-title {
  margin: 0 0 0.25rem;
  font-size: 0.92rem;
  line-height: 1.5;
  color: var(--vp-c-text-1);
}

.caption-note {
  margin: 0;
  font-size: 0.83rem;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

.caption-note :deep(strong) {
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
  .step-chips {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .step-badge {
    margin-left: 0;
    flex-basis: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .arch-canvas .pulse {
    animation: none;
    display: none;
  }

  .arch-canvas .spin {
    animation: none;
  }
}
</style>
