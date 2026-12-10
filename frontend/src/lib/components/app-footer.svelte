<script lang="ts">
  import { SUPPORT_URL } from "#lib/constants.js";
</script>

<footer
  class="mx-auto mt-20 flex w-full max-w-screen-xl flex-col gap-3 border-t border-rule px-6 py-4 font-mono text-[11px] uppercase tracking-[0.1em] text-ink-3 sm:flex-row sm:items-center sm:justify-between md:py-6 md:px-10"
>
  <div>© {new Date().getFullYear()} · Arxiu fet per oients del programa</div>
  <div class="flex flex-wrap items-center gap-4 sm:gap-6">
    <a
      href={SUPPORT_URL}
      target="_blank"
      rel="noopener noreferrer"
      class="inline-flex items-center gap-1.5 hover:text-vermillion-deep"
    >
      <img src="/bmc-logo.svg" alt="" width="9" height="13" class="dark:hidden" />
      <img src="/bmc-logo-white.svg" alt="" width="9" height="13" class="hidden dark:block" />
      Convida'ns a un cafè
    </a>
    <a href="/privadesa" class="hover:text-vermillion-deep">Privadesa</a>
  </div>
</footer>
