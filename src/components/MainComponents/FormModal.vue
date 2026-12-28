<template>
  <Teleport to="body">
    <TransitionRoot as="template" :show="show" appear>
      <Dialog class="relative z-50" :aria-label="title" @close="close">
        <TransitionChild
          as="template"
          enter="linear duration-150"
          enter-from="opacity-0"
          enter-to="opacity-100"
          leave="linear duration-150"
          leave-from="opacity-100"
          leave-to="opacity-0"
        >
          <div class="fixed inset-0 bg-black/45 backdrop-blur-[1px]" />
        </TransitionChild>

        <div class="fixed inset-0 overflow-y-auto p-4 sm:p-6">
          <div class="flex min-h-full items-center justify-center">
            <TransitionChild
              as="template"
              enter="ease-out duration-300"
              enter-from="opacity-0 -translate-y-[50px]"
              enter-to="opacity-100 translate-y-0"
              leave="ease-in duration-300"
              leave-from="opacity-100 translate-y-0"
              leave-to="opacity-0 -translate-y-[50px]"
            >
              <DialogPanel
                :class="[
                  'w-full overflow-hidden rounded-2xl bg-white text-left shadow-2xl transition-all',
                  widthClass,
                ]"
              >
                <header class="flex min-h-[72px] items-center justify-between gap-4 border-b border-[var(--system-color-border)] bg-[var(--system-color-faint)] px-6 py-4">
                  <DialogTitle class="flex items-center gap-2 text-[1.1rem] font-bold text-gray-900">
                    <slot name="icon" />
                    {{ title }}
                  </DialogTitle>
                  <slot name="close" :close="close">
                    <button
                      type="button"
                      class="grid h-8 w-8 place-items-center rounded-full text-gray-500 transition hover:bg-[var(--system-color-soft)] hover:text-[var(--system-color)] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--system-color)]"
                      aria-label="Close"
                      title="Close"
                      @click="close"
                    >
                      <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2.25" aria-hidden="true">
                        <path stroke-linecap="round" d="M6 6l12 12M18 6 6 18" />
                      </svg>
                    </button>
                  </slot>
                </header>

                <div class="max-h-[calc(100vh-8rem)] overflow-y-auto">
                  <slot />
                </div>

                <footer v-if="$slots.footer" class="border-t border-[var(--system-color-border)] bg-[var(--system-color-faint)] px-6 py-4">
                  <slot name="footer" />
                </footer>
              </DialogPanel>
            </TransitionChild>
          </div>
        </div>
      </Dialog>
    </TransitionRoot>
  </Teleport>
</template>

<script setup>
import { computed } from "vue";
import {
  Dialog,
  DialogPanel,
  DialogTitle,
  TransitionChild,
  TransitionRoot,
} from "@headlessui/vue";

const props = defineProps({
  show: { type: Boolean, default: false },
  title: { type: String, required: true },
  maxWidth: { type: String, default: "4xl" },
  closeable: { type: Boolean, default: true },
});

const emit = defineEmits(["close"]);
const widthClass = computed(
  () =>
    ({
      lg: "max-w-lg",
      xl: "max-w-xl",
      "2xl": "max-w-2xl",
      "3xl": "max-w-3xl",
      "4xl": "max-w-[800px]",
      "5xl": "max-w-5xl",
    })[props.maxWidth] || "max-w-4xl",
);

const close = () => {
  if (props.closeable) emit("close");
};
</script>
