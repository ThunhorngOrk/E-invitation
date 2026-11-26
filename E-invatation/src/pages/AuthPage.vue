<script setup>
import { computed, reactive, ref, watch } from 'vue'
import { login, register } from '../stores/auth'
import { loadInvitation } from '../stores/invitation'
import { hasChosenTheme } from '../stores/theme'
import { locale, setLocale, t } from '../i18n'

const props = defineProps({
  mode: { type: String, default: 'register' },
})

const isLogin = computed(() => props.mode === 'login')

const form = reactive({
  name: '',
  email: '',
  password: '',
  agree: false,
})

const showPassword = ref(false)
const error = ref('')
const loading = ref(false)

watch(
  () => props.mode,
  () => {
    error.value = ''
    loading.value = false
    form.password = ''
    form.agree = false
  },
)

function switchMode(mode) {
  window.location.hash = mode === 'login' ? '#/login' : '#/register'
}

async function submit() {
  if (loading.value) return

  error.value = ''

  if (!isLogin.value) {
    if (form.password.length < 8) {
      error.value = t('auth.shortError')
      return
    }
    if (!form.agree) {
      error.value = t('auth.agreeError')
      return
    }
  }

  loading.value = true
  try {
    if (isLogin.value) {
      await login({ email: form.email, password: form.password })
    } else {
      await register({ name: form.name, email: form.email, password: form.password })
    }
    await loadInvitation()
    window.location.hash = hasChosenTheme.value ? '#/edit' : '#/styles'
  } catch (err) {
    error.value = err?.message || t('auth.genericError')
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="mk-page auth-page">
    <div class="auth-grid">
      <section class="auth-left">
        <div class="auth-topbar">
          <a class="auth-home" href="#/">{{ t('nav.tagline') }}</a>
          <div class="locale-switch" aria-label="Language">
            <button type="button" :class="{ active: locale === 'km' }" @click="setLocale('km')">
              ខ្មែរ
            </button>
            <button type="button" :class="{ active: locale === 'en' }" @click="setLocale('en')">
              EN
            </button>
          </div>
        </div>

        <div class="auth-content">
          <h1>{{ isLogin ? t('auth.loginHeading') : t('auth.signUpTitle') }}</h1>
          <p class="auth-sub">{{ isLogin ? t('auth.loginSub') : t('auth.signUpSub') }}</p>

          <form class="auth-form" novalidate @submit.prevent="submit">
            <div v-if="!isLogin">
              <label class="auth-label" for="auth-name">
                {{ t('auth.fullName') }}<span class="auth-required">*</span>
              </label>
              <input
                id="auth-name"
                v-model.trim="form.name"
                class="auth-input"
                type="text"
                autocomplete="name"
                placeholder="Your name"
                required
              />
            </div>

            <div>
              <label class="auth-label" for="auth-email">
                {{ t('auth.email') }}<span class="auth-required">*</span>
              </label>
              <input
                id="auth-email"
                v-model.trim="form.email"
                class="auth-input"
                type="email"
                autocomplete="email"
                placeholder="you@example.com"
                required
              />
            </div>

            <div>
              <label class="auth-label" for="auth-password">
                {{ t('auth.password') }}<span class="auth-required">*</span>
              </label>
              <div class="password-wrap">
                <input
                  id="auth-password"
                  v-model="form.password"
                  class="auth-input password-input"
                  :type="showPassword ? 'text' : 'password'"
                  :autocomplete="isLogin ? 'current-password' : 'new-password'"
                  :placeholder="isLogin ? 'Enter your password' : 'Create a password'"
                  spellcheck="false"
                  autocapitalize="none"
                  autocorrect="off"
                  required
                />
                <button
                  class="eye-btn"
                  type="button"
                  :aria-label="showPassword ? t('auth.hidePassword') : t('auth.showPassword')"
                  :aria-pressed="showPassword"
                  @click="showPassword = !showPassword"
                >
                  <svg
                    v-if="!showPassword"
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"
                    />
                    <circle cx="12" cy="12" r="3" />
                  </svg>
                  <svg
                    v-else
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path d="M9.9 4.24A9.12 9.12 0 0 1 12 4c5 0 9.27 3.11 11 8a12.38 12.38 0 0 1-2.16 3.19m-6.72-1.67a3 3 0 1 1-4.24-4.24" />
                    <path d="m2 2 20 20" />
                  </svg>
                </button>
              </div>
              <p v-if="!isLogin" class="password-rule">{{ t('auth.atLeast8') }}</p>
            </div>

            <div v-if="!isLogin" class="terms-row">
              <input id="auth-terms" v-model="form.agree" type="checkbox" required />
              <label for="auth-terms">
                {{ t('auth.terms') }}
                <a href="#/help">{{ t('auth.termsLink') }}</a>
                {{ t('common.and') }}
                <a href="#/help">{{ t('auth.privacyLink') }}</a>.
              </label>
            </div>

            <p v-if="error" class="mk-error" role="alert">{{ error }}</p>

            <button class="submit-btn" type="submit" :disabled="loading">
              {{ loading ? t('auth.waiting') : isLogin ? t('auth.loginButton') : t('auth.createAccount') }}
            </button>
          </form>

          <div class="divider">
            <span></span>
            <small>{{ t('auth.or') }}</small>
            <span></span>
          </div>

          <button class="google-btn" type="button">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5 5 0 0 1-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09Z" fill="#4285F4" />
              <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84A11 11 0 0 0 12 23Z" fill="#34A853" />
              <path d="M5.84 14.09a6.6 6.6 0 0 1 0-4.18V7.07H2.18a11 11 0 0 0 0 9.86l3.66-2.84Z" fill="#FBBC05" />
              <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15A11 11 0 0 0 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53Z" fill="#EA4335" />
            </svg>
            Google
          </button>

          <p class="switch">
            {{ isLogin ? t('auth.noAccount') : t('auth.haveAccount') }}
            <button type="button" @click="switchMode(isLogin ? 'register' : 'login')">
              {{ isLogin ? t('auth.registerNow') : t('auth.loginNow') }}
            </button>
          </p>
        </div>
      </section>

      <aside class="promo-panel">
        <span class="corner corner-tl" aria-hidden="true"></span>
        <span class="corner corner-tr" aria-hidden="true"></span>
        <span class="corner corner-bl" aria-hidden="true"></span>
        <span class="corner corner-br" aria-hidden="true"></span>

        <div class="promo-inner">
          <div class="phone-wrap">
            <div class="phone-shell">
              <div class="phone-notch"></div>
              <div class="phone-screen">
                <span class="phone-mark">E</span>
                <p class="phone-eyebrow">{{ t('auth.sideNew') }}</p>
                <p class="phone-small">{{ t('auth.sideGetStarted') }}</p>
                <strong>Sophea</strong>
                <span class="phone-amp">&amp;</span>
                <strong>Visoth</strong>
                <span class="phone-button">{{ t('auth.sideCreate') }}</span>
                <span class="phone-button outline">{{ t('auth.sideChoose') }}</span>
                <span class="phone-bar"></span>
              </div>
            </div>
            <div class="float float-a">
              <strong>{{ t('auth.sideFree') }}</strong>
              <small>{{ t('auth.sideNoCard') }}</small>
            </div>
            <div class="float float-b">
              <strong>{{ t('auth.sideMin') }}</strong>
              <small>{{ t('auth.sideLive') }}</small>
            </div>
          </div>

          <h2>{{ t('auth.sideTitle') }}</h2>
          <div class="chips">
            <span>{{ t('auth.chip1') }}</span>
            <span>{{ t('auth.chip2') }}</span>
            <span>{{ t('auth.chip3') }}</span>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>

<style scoped>
.auth-page {
  background: var(--mk-paper);
}

.auth-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: calc(100vh - 58px);
}

.auth-left {
  display: flex;
  flex-direction: column;
  background: var(--mk-paper);
}

.auth-topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  width: 100%;
  min-height: 60px;
  padding: 0 1.5rem;
  border-bottom: 1px solid color-mix(in srgb, var(--mk-hair) 50%, transparent);
}

.auth-home {
  font-family: var(--mk-font-display);
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--mk-wine);
  text-decoration: none;
}

.locale-switch {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  padding: 2px;
  border: 1px solid color-mix(in srgb, var(--mk-hair) 60%, transparent);
  border-radius: 999px;
}

.locale-switch button {
  padding: 0.25rem 0.625rem;
  border: 0;
  border-radius: 999px;
  background: transparent;
  font-family: var(--mk-font-body);
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--mk-ink-soft);
}

.locale-switch button.active {
  background: var(--mk-wine);
  color: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.12);
}

.auth-content {
  display: flex;
  flex: 1;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  max-width: 375px;
  margin: 0 auto;
  padding: 3rem 1.5rem 4rem;
}

.auth-content h1 {
  margin-bottom: 0.5rem;
  font-size: 1.875rem;
  font-weight: 700;
  line-height: 2.25rem;
  color: var(--mk-ink);
}

.auth-sub {
  margin-bottom: 1.5rem;
  font-size: 1rem;
  color: var(--mk-ink-soft);
}

.auth-form {
  display: grid;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.password-wrap {
  position: relative;
}

.password-input {
  padding-right: 3rem;
}

.eye-btn {
  position: absolute;
  top: 50%;
  right: 4px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: var(--mk-ink-softer);
  transform: translateY(-50%);
}

.eye-btn:hover {
  color: var(--mk-ink);
}

.eye-btn svg {
  width: 18px;
  height: 18px;
}

.password-rule {
  display: flex;
  align-items: center;
  margin-top: 0.375rem;
  font-size: 0.75rem;
  color: var(--mk-ink-softer);
}

.terms-row {
  display: flex;
  align-items: flex-start;
  gap: 0.625rem;
}

.terms-row input {
  flex: none;
  width: 18px;
  height: 18px;
  margin-top: 0.125rem;
  accent-color: var(--mk-wine);
}

.terms-row label {
  font-family: var(--mk-font-body);
  font-size: 0.875rem;
  line-height: 1.5;
  color: var(--mk-ink-soft);
}

.terms-row a {
  font-weight: 600;
  color: var(--mk-wine);
  text-decoration: underline;
  text-underline-offset: 2px;
}

.submit-btn {
  width: 100%;
  height: 48px;
  border: 0;
  border-radius: 8px;
  background: var(--mk-wine);
  color: #fff;
  font-family: var(--mk-font-body);
  font-size: 0.875rem;
  font-weight: 600;
  transition: opacity 0.18s ease;
}

.submit-btn:hover {
  opacity: 0.9;
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: wait;
}

.divider {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.divider span {
  flex: 1;
  height: 1px;
  background: var(--mk-hair);
}

.divider small {
  font-size: 0.625rem;
  color: var(--mk-ink-softer);
}

.google-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.625rem;
  width: 100%;
  height: 40px;
  margin-bottom: 2rem;
  border: 1px solid var(--mk-hair);
  border-radius: 8px;
  background: var(--mk-surface);
  font-family: var(--mk-font-body);
  font-size: 0.625rem;
  font-weight: 700;
  color: var(--mk-ink);
}

.google-btn:hover {
  background: var(--mk-paper-deep);
}

.google-btn svg {
  width: 18px;
  height: 18px;
}

.switch {
  text-align: center;
  font-size: 0.875rem;
  color: var(--mk-ink-softer);
}

.switch button {
  padding: 0;
  border: 0;
  background: none;
  font-family: var(--mk-font-body);
  font-size: inherit;
  font-weight: 600;
  color: var(--mk-wine);
}

.promo-panel {
  position: relative;
  display: none;
  overflow: hidden;
  padding: 3.5rem 2.5rem;
  background: linear-gradient(158deg, #2a0a10 0%, #6b1f2a 45%, #3d1018 100%);
}

.promo-panel::before {
  content: '';
  position: absolute;
  top: 33%;
  left: 50%;
  width: 480px;
  height: 480px;
  border-radius: 50%;
  background: rgba(201, 151, 58, 0.12);
  filter: blur(130px);
  transform: translate(-50%, -50%);
}

.promo-panel::after {
  content: '';
  position: absolute;
  right: 0;
  bottom: 0;
  left: 0;
  height: 200px;
  background: rgba(107, 31, 42, 0.4);
  filter: blur(60px);
}

.corner {
  position: absolute;
  width: 24px;
  height: 24px;
  border-color: rgba(201, 151, 58, 0.3);
  border-style: solid;
  pointer-events: none;
}

.corner-tl {
  top: 1.5rem;
  left: 1.5rem;
  border-width: 1px 0 0 1px;
}

.corner-tr {
  top: 1.5rem;
  right: 1.5rem;
  border-width: 1px 1px 0 0;
  transform: rotate(90deg);
}

.corner-bl {
  bottom: 1.5rem;
  left: 1.5rem;
  border-width: 0 0 1px 1px;
  transform: rotate(-90deg);
}

.corner-br {
  right: 1.5rem;
  bottom: 1.5rem;
  border-width: 0 1px 1px 0;
}

.promo-inner {
  position: relative;
  z-index: 1;
  display: flex;
  flex: 1;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.phone-wrap {
  position: relative;
  margin-bottom: 2.5rem;
}

.phone-shell {
  width: 190px;
  padding: 5px;
  border-radius: 30px;
  background: #0d0d0d;
  box-shadow: 0 40px 80px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(201, 151, 58, 0.25);
}

.phone-notch {
  width: 60px;
  height: 12px;
  margin: 0 auto 6px;
  border-radius: 0 0 6px 6px;
  background: #0d0d0d;
}

.phone-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 360px;
  padding: 1.25rem 1rem;
  border-radius: 24px;
  background: linear-gradient(160deg, #2a0a0f, #1a0408 50%, #0d0203);
  color: #fff;
  text-align: center;
}

.phone-mark {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  margin-bottom: 1rem;
  border-radius: 50%;
  background: rgba(201, 151, 58, 0.15);
  box-shadow: 0 0 0 1px rgba(201, 151, 58, 0.3);
  font-family: var(--mk-font-display);
  font-size: 1rem;
  color: var(--mk-gold-light);
}

.phone-eyebrow,
.phone-small {
  margin-bottom: 0.25rem;
  font-family: var(--mk-font-body);
  font-size: 0.55rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--mk-gold-light);
}

.phone-small {
  margin-bottom: 1.25rem;
  color: rgba(255, 255, 255, 0.25);
}

.phone-screen strong {
  margin-bottom: 0.25rem;
  font-family: var(--mk-font-display);
  font-size: 1.25rem;
  font-weight: 400;
  line-height: 1;
}

.phone-amp {
  margin-bottom: 0.25rem;
  font-family: var(--mk-font-display);
  font-size: 0.875rem;
  color: rgba(255, 255, 255, 0.4);
}

.phone-button {
  width: 100%;
  margin-top: 1.5rem;
  padding: 0.625rem 0;
  border-radius: 6px;
  background: var(--mk-gold);
  font-family: var(--mk-font-body);
  font-size: 0.5rem;
  font-weight: 600;
  color: #fff;
}

.phone-button.outline {
  margin-top: 0.5rem;
  border: 1px solid rgba(201, 151, 58, 0.25);
  background: transparent;
  color: rgba(255, 255, 255, 0.4);
}

.phone-bar {
  width: 60px;
  height: 3px;
  margin-top: 1.25rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
}

.float {
  position: absolute;
  display: grid;
  gap: 0.125rem;
  padding: 0.625rem 0.75rem;
  border: 1px solid rgba(201, 151, 58, 0.28);
  border-radius: 8px;
  background: rgba(201, 151, 58, 0.1);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
  backdrop-filter: blur(16px);
}

.float strong {
  font-size: 0.75rem;
  color: #fff;
}

.float small {
  font-size: 0.625rem;
  color: rgba(255, 255, 255, 0.45);
}

.float-a {
  top: 2.5rem;
  right: -3.25rem;
  width: 130px;
}

.float-b {
  bottom: 4rem;
  left: -3.25rem;
  width: 120px;
  border-color: rgba(201, 151, 58, 0.2);
  background: rgba(107, 31, 42, 0.6);
}

.promo-inner h2 {
  max-width: 260px;
  margin-bottom: 1.25rem;
  font-family: var(--mk-font-display);
  font-size: 1.75rem;
  font-weight: 400;
  line-height: 1.35;
  color: #fff;
  text-align: center;
}

.chips {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
}

.chips span {
  padding: 0.25rem 0.625rem;
  border: 1px solid rgba(201, 151, 58, 0.25);
  border-radius: 999px;
  background: rgba(201, 151, 58, 0.1);
  font-family: var(--mk-font-body);
  font-size: 0.625rem;
  color: rgba(201, 151, 58, 0.75);
}

@media (min-width: 1024px) {
  .promo-panel {
    display: flex;
  }
}

@media (max-width: 640px) {
  .auth-topbar {
    padding-inline: 1rem;
  }

  .auth-content {
    padding: 2.5rem 1.25rem 3rem;
  }
}
</style>
