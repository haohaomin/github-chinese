<template>
  <dialog ref="dialog" class="donate-dialog" :aria-labelledby="titleId" data-test="donate-dialog" @close="close">
    <h3 :id="titleId" class="donate-dialog-title">{{ t('donateTitle') }}</h3>
    <p class="donate-dialog-message">{{ t('donateMessage') }}</p>
    <img class="donate-dialog-image" :src="PAY_IMAGE_URL" :alt="t('donateImageAlt')" data-test="donate-image" />
    <div class="donate-dialog-actions">
      <UiButton autofocus data-test="donate-close" @click="close">{{ t('close') }}</UiButton>
    </div>
  </dialog>
</template>

<script setup lang="ts">
  import { onMounted, useId, useTemplateRef, watch } from 'vue'
  import UiButton from './ui/UiButton.vue'
  import { useI18n } from './ui-preferences'

  const PAY_IMAGE_URL = new URL('../../assets/pay.png', import.meta.url).href

  const open = defineModel<boolean>('open', { default: false })
  const { t } = useI18n()
  const titleId = useId()
  const dialog = useTemplateRef<HTMLDialogElement>('dialog')

  function sync(): void {
    const element = dialog.value
    if (!element || element.open === open.value) return
    if (open.value) element.showModal()
    else element.close()
  }

  function close(): void {
    open.value = false
  }

  watch(open, sync, { flush: 'post' })
  onMounted(sync)
</script>

<style scoped>
  .donate-dialog {
    width: min(420px, calc(100vw - 32px));
    padding: 16px;
    color: var(--gcn-fg);
    overflow-wrap: anywhere;
    background: var(--gcn-overlay-bg);
    border: 1px solid var(--gcn-overlay-border);
    border-radius: var(--gcn-radius-overlay);
    box-shadow: var(--gcn-shadow-overlay);
  }

  .donate-dialog[open] {
    animation: donate-dialog-in var(--gcn-duration-base) var(--gcn-ease-out);
  }

  .donate-dialog::backdrop {
    background: var(--gcn-backdrop);
  }

  .donate-dialog-title {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
    line-height: 24px;
  }

  .donate-dialog-message {
    margin: 12px 0 0;
    color: var(--gcn-fg-muted);
    font-size: 14px;
    line-height: 1.6;
  }

  .donate-dialog-image {
    display: block;
    width: min(100%, 320px);
    max-height: min(60vh, 420px);
    margin: 16px auto 0;
    object-fit: contain;
  }

  .donate-dialog-actions {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 16px;
  }

  @keyframes donate-dialog-in {
    from {
      opacity: 0;
      transform: scale(0.96);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .donate-dialog[open] {
      animation: none;
    }
  }
</style>
