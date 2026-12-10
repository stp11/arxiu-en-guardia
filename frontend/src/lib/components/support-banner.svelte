<script lang="ts">
  import { slide } from "svelte/transition";

  import { SUPPORT_URL } from "#lib/constants.js";
  import { XIcon } from "@lucide/svelte";

  const KEY = "support-banner";

  // Without storage it couldn't stay closed, so it isn't shown at all.
  const closed = () => {
    try {
      return localStorage.getItem(KEY) !== null;
    } catch {
      return true;
    }
  };

  let open = $state(!closed());

  // Following the link counts as having seen it.
  const close = () => {
    open = false;
    try {
      localStorage.setItem(KEY, "closed");
    } catch {
      // Closed for this visit only.
    }
  };
</script>

{#if open}
  <aside aria-label="Suport" out:slide={{ duration: 200 }} class="border-b border-rule bg-paper-2">
    <!-- Side padding keeps the centred text clear of the close button -->
    <div
      class="relative mx-auto flex w-full max-w-screen-xl justify-center px-12 py-2 font-mono text-[10px] uppercase tracking-[0.1em] text-ink-2"
    >
      <a
        href={SUPPORT_URL}
        target="_blank"
        rel="noopener noreferrer"
        onclick={close}
        class="group flex flex-wrap items-center justify-center gap-x-3 gap-y-1.5 text-center hover:text-ink"
      >
        Ajuda a mantenir l'arxiu en línia
        <!-- The episode list's category badge, inverted -->
        <span
          class="rounded-sm border border-vermillion-deep bg-vermillion-deep px-2 py-0.5 leading-snug tracking-[0.05em] whitespace-nowrap text-paper transition-colors group-hover:border-ink group-hover:bg-ink"
        >
          Col·labora
        </span>
      </a>
      <!-- Lined up with the theme toggle below -->
      <button
        type="button"
        onclick={close}
        aria-label="Tanca l'avís"
        class="absolute top-1/2 right-6 -translate-y-1/2 p-1 text-ink-3 hover:text-vermillion-deep md:right-10"
      >
        <XIcon class="size-3.5" />
      </button>
    </div>
  </aside>
{/if}
