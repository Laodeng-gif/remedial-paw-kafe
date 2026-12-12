<script lang="ts">
  import type { Snippet } from "svelte";
  import { sesi } from "#lib/auth.svelte.ts";
  import "@fontsource/bricolage-grotesque/400.css";
  import "@fontsource/bricolage-grotesque/700.css";
  import "@fontsource/bricolage-grotesque/800.css";
  import "@fontsource/ibm-plex-mono/400.css";
  import "@fontsource/ibm-plex-mono/600.css";
  import "./app.css";

  let { children }: { children: Snippet } = $props();
</script>

<svelte:head><title>Kafe Kampus</title></svelte:head>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      Kafe Kampus
    </a>

    <nav class="nav-links">
      <a href="/">Beranda</a>
      <a href="/menu">Katalog Menu</a>
      <a href="/admin/menu">Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="kaki">Remedial Praktikum PAW 2026 · Sindu Adji Laondeng Putra</footer>
