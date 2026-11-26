<script setup>
import { computed } from 'vue'
import { t } from '../i18n'

const props = defineProps({
  template: { type: Object, required: true },
  selected: { type: Boolean, default: false },
})

const emit = defineEmits(['select'])

const previewStyle = computed(() => {
  const [a, b, c] = props.template.colors
  return {
    background: `linear-gradient(160deg, ${a} 0%, ${a} 42%, ${b} 100%)`,
    '--preview-ink': c,
    '--preview-accent': b,
  }
})
</script>

<template>
  <button
    class="template-card"
    :class="{ selected }"
    type="button"
    :aria-pressed="selected"
    @click="emit('select', template)"
  >
    <span class="card-media">
      <span class="html-thumb" :style="previewStyle">
        <span class="scaled-preview">
          <span class="preview-frame">
            <span class="preview-mark">E-invitation</span>
            <span class="preview-eyebrow">WEDDING INVITATION</span>
            <span class="preview-names">Sophea <i>&amp;</i> Visoth</span>
            <span class="preview-rule"></span>
            <span class="preview-date">28 AUGUST 2026</span>
          </span>
        </span>
      </span>
    </span>

    <span class="card-meta">
      <span class="card-name">{{ template.name }}</span>
      <span class="card-family">{{ t(`templates.${template.family}`) }}</span>
    </span>
  </button>
</template>

<style scoped>
.template-card {
  position: relative;
  display: block;
  width: 100%;
  padding: 0;
  border: 0;
  background: none;
  text-align: left;
}

.card-media {
  position: relative;
  display: block;
  overflow: hidden;
  border: 1px solid var(--mk-hair);
  border-radius: 8px;
  transition: border-color 0.18s ease;
}

.template-card:hover .card-media,
.template-card.selected .card-media {
  border-color: var(--mk-ink);
}

.html-thumb {
  position: relative;
  display: block;
  width: 100%;
  height: 208px;
  overflow: hidden;
  user-select: none;
  pointer-events: none;
}

.scaled-preview {
  position: absolute;
  top: 0;
  left: 0;
  display: grid;
  place-items: center;
  width: 200%;
  height: 200%;
  transform: scale(0.5);
  transform-origin: top left;
}

.preview-frame {
  display: grid;
  justify-items: center;
  gap: 0.45rem;
  width: 76%;
  padding: 1.5rem 0.7rem;
  border: 1px solid color-mix(in srgb, var(--preview-accent) 45%, transparent);
  background: color-mix(in srgb, #fff 6%, transparent);
  color: var(--preview-ink);
  text-align: center;
}

.preview-mark {
  font-family: var(--mk-font-body);
  font-size: 0.62rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--preview-accent);
}

.preview-eyebrow,
.preview-date {
  font-size: 0.58rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  opacity: 0.72;
}

.preview-names {
  font-family: var(--mk-font-display);
  font-size: 1.6rem;
  line-height: 1.1;
}

.preview-names i {
  font-size: 0.9rem;
  font-style: italic;
  opacity: 0.7;
}

.preview-rule {
  width: 44px;
  height: 1px;
  background: var(--preview-accent);
}

.card-meta {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.5rem;
  margin-top: 0.75rem;
  padding-inline: 0.25rem;
}

.card-name {
  overflow: hidden;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--mk-ink);
  text-overflow: ellipsis;
  white-space: nowrap;
}

.card-family {
  flex: none;
  font-size: 0.75rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--mk-ink-softer);
}

.template-card.selected .card-name {
  color: var(--mk-wine);
  font-weight: 700;
}
</style>
