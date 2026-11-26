<script setup>
import { computed, ref } from 'vue'
import TemplateCard from '../components/TemplateCard.vue'
import {
  ceremonyFilters,
  colourFilters,
  siteTemplates,
  styleFilters,
} from '../data/siteTemplates'
import { isAuthenticated } from '../stores/auth'
import { applyTheme } from '../stores/theme'
import { t } from '../i18n'

const ceremony = ref('all')
const style = ref('all')
const colour = ref('all')

const filtered = computed(() =>
  siteTemplates.filter(
    (item) =>
      (ceremony.value === 'all' || item.ceremony === ceremony.value) &&
      (style.value === 'all' || item.family === style.value) &&
      (colour.value === 'all' || item.colour === colour.value),
  ),
)

function useTemplate(template) {
  if (isAuthenticated.value) {
    applyTheme(template.theme)
    window.location.hash = '#/edit'
    return
  }
  window.location.hash = '#/register'
}
</script>

<template>
  <div class="mk-page templates-page">
    <div class="mk-container">
      <header class="page-head">
        <p class="mk-eyebrow">{{ t('templates.eyebrow') }}</p>

        <nav class="ceremony-nav" :aria-label="t('templates.byCeremony')">
          <p class="filter-label">{{ t('templates.byCeremony') }}</p>
          <ul>
            <li v-for="id in ['birthday', 'house', 'memorial', 'ordination', 'opening']" :key="id">
              <button
                type="button"
                class="pill"
                :class="{ active: ceremony === id }"
                @click="ceremony = ceremony === id ? 'all' : id"
              >
                {{ t(`templates.${id}`) }}
              </button>
            </li>
          </ul>
        </nav>
      </header>

      <section class="filters" :aria-label="t('templates.filterBy')">
        <div class="filter-row">
          <span class="filter-name">{{ t('templates.ceremony') }}</span>
          <button
            v-for="filter in ceremonyFilters"
            :key="filter.id"
            type="button"
            class="chip"
            :class="{ active: ceremony === filter.id }"
            @click="ceremony = filter.id"
          >
            {{ t(`templates.${filter.id === 'all' ? 'all' : filter.id}`) }}
          </button>
        </div>

        <div class="filter-row">
          <span class="filter-name">{{ t('templates.style') }}</span>
          <button
            v-for="filter in styleFilters"
            :key="filter.id"
            type="button"
            class="chip"
            :class="{ active: style === filter.id }"
            @click="style = filter.id"
          >
            {{ t(`templates.${filter.id}`) }}
          </button>
        </div>

        <div class="filter-row">
          <span class="filter-name">{{ t('templates.colour') }}</span>
          <button
            v-for="filter in colourFilters"
            :key="filter.id"
            type="button"
            class="chip"
            :class="{ active: colour === filter.id }"
            @click="colour = filter.id"
          >
            {{ t(`templates.${filter.id}`) }}
          </button>
        </div>
      </section>

      <p class="result-count">{{ t('templates.results', { n: filtered.length }) }}</p>

      <div v-if="filtered.length" class="template-grid">
        <TemplateCard
          v-for="template in filtered"
          :key="template.id"
          :template="template"
          @select="useTemplate"
        />
      </div>
      <p v-else class="empty">{{ t('templates.results', { n: 0 }) }}</p>
    </div>
  </div>
</template>

<style scoped>
.page-head {
  max-width: 1152px;
  margin-inline: auto;
  padding: 4rem 0 0;
}

.ceremony-nav {
  margin-top: 1.5rem;
}

.filter-label {
  margin-bottom: 0.75rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--mk-wine);
}

.ceremony-nav ul {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.pill {
  display: inline-block;
  padding: 0.5rem 1rem;
  border: 1px solid var(--mk-hair);
  border-radius: 999px;
  background: transparent;
  font-family: var(--mk-font-body);
  font-size: 0.875rem;
  color: var(--mk-ink-soft);
  transition: border-color 0.18s ease, color 0.18s ease, background 0.18s ease;
}

.pill:hover,
.pill.active {
  border-color: var(--mk-ink);
  color: var(--mk-ink);
}

.pill.active {
  background: var(--mk-wine);
  color: #fff;
}

.filters {
  display: grid;
  gap: 0.6rem;
  margin-top: 2.5rem;
  padding: 1.25rem 0;
  border-top: 1px solid var(--mk-hair);
  border-bottom: 1px solid var(--mk-hair);
}

.filter-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
}

.filter-name {
  min-width: 84px;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--mk-ink-softer);
}

.chip {
  padding: 0.35rem 0.75rem;
  border: 1px solid var(--mk-hair);
  border-radius: 999px;
  background: var(--mk-surface);
  font-family: var(--mk-font-body);
  font-size: 0.75rem;
  color: var(--mk-ink-soft);
}

.chip:hover,
.chip.active {
  border-color: var(--mk-wine);
  color: var(--mk-wine);
}

.chip.active {
  background: var(--mk-wine);
  color: #fff;
}

.result-count {
  margin: 1.5rem 0 1rem;
  font-size: 0.8rem;
  color: var(--mk-ink-softer);
}

.template-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem 1.5rem;
  padding-bottom: 5rem;
}

.empty {
  padding: 4rem 0;
  text-align: center;
  color: var(--mk-ink-softer);
}

@media (min-width: 768px) {
  .template-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.5rem;
  }
}

@media (max-width: 640px) {
  .page-head {
    padding-top: 2.5rem;
  }

  .intro {
    font-size: 1rem;
  }

  .mk-container {
    width: calc(100% - 1.5rem);
  }
}
</style>
