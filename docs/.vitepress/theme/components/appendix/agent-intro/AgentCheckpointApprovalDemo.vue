<script setup>
import { computed, ref } from 'vue'
import { useI18n } from '../../../composables/useI18n.js'
import { agentIntroLocale } from '../../../locales/agent-intro/index.js'

const { t, messages } = useI18n(agentIntroLocale)

const PATHS = [
  {
    states: [
      { entries: 0, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'draft' },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'approval' },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'interrupt', focus: 'approval', waiting: true },
      { entries: 1, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'human' },
      { entries: 2, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'approval' },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'write', focus: 'write' }
    ]
  },
  {
    states: [
      { entries: 0, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'draft' },
      { entries: 1, writes: 1, approved: false, attempts: 1, phase: 'write', focus: 'approval' },
      { entries: 1, writes: 1, approved: false, attempts: 1, phase: 'write', focus: 'approval', waiting: true },
      { entries: 1, writes: 1, approved: true, attempts: 1, phase: 'write', focus: 'human' },
      { entries: 2, writes: 2, approved: true, attempts: 2, phase: 'write', focus: 'approval' },
      { entries: 2, writes: 2, approved: true, attempts: 2, phase: 'write', focus: 'write' }
    ]
  },
  {
    states: [
      { entries: 0, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'draft', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'approval', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'interrupt', focus: 'approval', waiting: true, operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'human', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 2, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'approval', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'write', focus: 'write', operationId: 'save-note-42', saveEntries: 1, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'crash', focus: 'write', operationId: 'save-note-42', saveEntries: 1, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'resume', focus: 'write', operationId: 'save-note-42', saveEntries: 2, deduplicated: false },
      { entries: 2, writes: 2, approved: true, attempts: 2, phase: 'write', focus: 'write', operationId: 'save-note-42', saveEntries: 2, deduplicated: false }
    ]
  },
  {
    states: [
      { entries: 0, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'draft', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'prepare', focus: 'approval', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: false, attempts: 0, phase: 'interrupt', focus: 'approval', waiting: true, operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 1, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'human', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 2, writes: 0, approved: true, attempts: 0, phase: 'resume', focus: 'approval', operationId: 'save-note-42', saveEntries: 0, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'write', focus: 'write', operationId: 'save-note-42', saveEntries: 1, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'crash', focus: 'write', operationId: 'save-note-42', saveEntries: 1, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 1, phase: 'resume', focus: 'write', operationId: 'save-note-42', saveEntries: 2, deduplicated: false },
      { entries: 2, writes: 1, approved: true, attempts: 2, phase: 'write', focus: 'write', operationId: 'save-note-42', saveEntries: 2, deduplicated: true }
    ]
  }
]

const pathIndex = ref(0)
const step = ref(0)

const paths = computed(() => messages.value.checkpointApproval.paths)
const steps = computed(() => paths.value[pathIndex.value].steps)
const atFirst = computed(() => step.value === 0)
const atLast = computed(() => step.value >= steps.value.length - 1)
const state = computed(() => PATHS[pathIndex.value].states[step.value])
const stepTitle = computed(() => steps.value[step.value].title)
const stepNote = computed(() => steps.value[step.value].why)

const humanText = computed(() => {
  if (state.value.approved) return t('checkpointApproval.cards.human.approved')
  if (state.value.waiting) return t('checkpointApproval.cards.human.waiting')
  return t('checkpointApproval.cards.human.idle')
})

function selectPath(index) {
  pathIndex.value = index
  step.value = 0
}

function go(delta) {
  step.value = Math.min(
    steps.value.length - 1,
    Math.max(0, step.value + delta)
  )
}

function reset() {
  step.value = 0
}
</script>

<template>
  <div class="approval-demo">
    <div class="demo-header">
      <span class="icon" aria-hidden="true">⏸️</span>
      <span class="title">{{ t('checkpointApproval.title') }}</span>
      <span class="subtitle">{{ t('checkpointApproval.subtitle') }}</span>
    </div>

    <div
      class="path-tabs"
      role="group"
      :aria-label="t('checkpointApproval.pathTabsLabel')"
    >
      <button
        v-for="(path, index) in paths"
        :key="index"
        type="button"
        class="path-tab"
        :class="{ active: pathIndex === index }"
        :aria-pressed="pathIndex === index"
        @click="selectPath(index)"
      >
        {{ path.name }}
      </button>
    </div>

    <div class="flow">
      <div class="stage-card" :class="{ active: state.focus === 'draft' }">
        <div class="stage-head">
          <span aria-hidden="true">📝</span>
          <span class="stage-name">{{
            t('checkpointApproval.cards.draft.title')
          }}</span>
        </div>
        <p class="stage-line">
          {{ t('checkpointApproval.cards.draft.hint') }}
        </p>
      </div>

      <span class="stage-arrow" aria-hidden="true">→</span>

      <div class="stage-card" :class="{ active: state.focus === 'approval' }">
        <div class="stage-head">
          <span aria-hidden="true">🚦</span>
          <span class="stage-name">{{
            t('checkpointApproval.cards.approval.title')
          }}</span>
        </div>
        <p class="stage-line">
          {{
            t('checkpointApproval.cards.approval.entries', {
              count: state.entries
            })
          }}
        </p>
        <p v-if="state.waiting && !state.approved" class="stage-chip paused">
          {{ t('checkpointApproval.cards.approval.paused') }}
        </p>
        <p v-else-if="state.approved" class="stage-chip ok">
          ▶ {{ t('checkpointApproval.cards.approval.resumed') }}
        </p>
      </div>

      <span class="stage-arrow" aria-hidden="true">→</span>

      <div class="stage-card" :class="{ active: state.focus === 'human' }">
        <div class="stage-head">
          <span aria-hidden="true">👤</span>
          <span class="stage-name">{{
            t('checkpointApproval.cards.human.title')
          }}</span>
        </div>
        <p class="stage-line">{{ humanText }}</p>
      </div>

      <span class="stage-arrow" aria-hidden="true">→</span>

      <div class="stage-card" :class="{ active: state.focus === 'write' }">
        <div class="stage-head">
          <span aria-hidden="true">💾</span>
          <span class="stage-name">{{
            t('checkpointApproval.cards.write.title')
          }}</span>
        </div>
        <p v-if="state.saveEntries !== undefined" class="stage-line">
          {{
            t('checkpointApproval.cards.write.saveEntries', {
              count: state.saveEntries
            })
          }}
        </p>
        <p class="stage-line">
          {{
            t('checkpointApproval.cards.write.writes', {
              count: state.writes
            })
          }}
        </p>
        <p class="stage-line">
          {{
            t('checkpointApproval.cards.write.attempts', {
              count: state.attempts
            })
          }}
        </p>
        <p v-if="state.operationId" class="stage-line mono">
          {{
            t('checkpointApproval.cards.write.operationId', {
              id: state.operationId
            })
          }}
        </p>
        <p
          v-if="state.operationId"
          class="stage-chip"
          :class="state.deduplicated ? 'ok' : 'plain'"
        >
          {{
            state.deduplicated
              ? t('checkpointApproval.cards.write.deduplicated')
              : t('checkpointApproval.cards.write.notDeduplicated')
          }}
        </p>
        <p v-if="state.phase === 'crash'" class="stage-chip warn">
          {{ t('checkpointApproval.cards.write.crashed') }}
        </p>
      </div>
    </div>

    <div class="controls">
      <button
        type="button"
        class="ctrl-btn"
        :disabled="atFirst"
        @click="go(-1)"
      >
        ← {{ t('checkpointApproval.controls.prev') }}
      </button>
      <button
        type="button"
        class="ctrl-btn"
        :disabled="atLast"
        @click="go(1)"
      >
        {{ t('checkpointApproval.controls.next') }} →
      </button>
      <button
        type="button"
        class="ctrl-btn"
        :disabled="atFirst"
        @click="reset"
      >
        {{ t('checkpointApproval.controls.reset') }}
      </button>
      <label class="step-picker">
        <span class="step-counter">{{
          t('checkpointApproval.stepCounter', {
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
          :aria-label="t('checkpointApproval.sliderLabel')"
        />
      </label>
    </div>

    <div class="caption" aria-live="polite">
      <strong class="caption-title">{{ stepTitle }}</strong>
      <p class="caption-note">{{ stepNote }}</p>
    </div>

    <div class="info-box">
      <span class="icon" aria-hidden="true">💡</span>
      <span>{{ t('checkpointApproval.helper') }}</span>
    </div>
  </div>
</template>

<style scoped>
.approval-demo {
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

.path-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-bottom: 0.75rem;
}

.path-tab {
  padding: 0.3rem 0.65rem;
  border-radius: 6px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 0.78rem;
  cursor: pointer;
  transition: all 0.2s;
  text-align: left;
}

.path-tab:hover {
  border-color: var(--vp-c-brand-1);
}

.path-tab.active {
  background: var(--vp-c-brand-1);
  border-color: var(--vp-c-brand-1);
  color: #fff;
}

.flow {
  display: grid;
  grid-template-columns: 1fr auto 1fr auto 1fr auto 1.3fr;
  align-items: stretch;
  gap: 0.35rem;
  margin-bottom: 0.75rem;
}

.stage-arrow {
  align-self: center;
  color: var(--vp-c-text-3);
  font-size: 0.9rem;
}

.stage-card {
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  padding: 0.5rem 0.55rem;
  font-size: 0.78rem;
  line-height: 1.45;
  transition:
    border-color 0.2s,
    background-color 0.2s;
}

.stage-card.active {
  border-color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
}

.stage-head {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.stage-line {
  margin: 0.25rem 0 0;
  color: var(--vp-c-text-2);
}

.stage-line.mono {
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 0.72rem;
}

.stage-chip {
  display: inline-block;
  margin: 0.3rem 0 0;
  padding: 0.08rem 0.4rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 600;
}

.stage-chip.ok {
  background: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-1);
}

.stage-chip.paused {
  background: var(--vp-c-bg-alt);
  color: var(--vp-c-text-2);
  white-space: nowrap;
}

.stage-chip.warn {
  background: #fee2e2;
  color: #b91c1c;
}

.stage-chip.plain {
  background: var(--vp-c-bg-alt);
  color: var(--vp-c-text-2);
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
  .flow {
    grid-template-columns: 1fr;
  }

  .stage-arrow {
    justify-self: center;
    transform: rotate(90deg);
  }

  .step-picker {
    flex-basis: 100%;
  }
}
</style>
