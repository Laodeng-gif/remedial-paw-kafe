<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();
  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>

  <h3>{menu.nama}</h3>

  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  /* Kartu dibuat seperti struk pesanan: tepi bawah bergerigi */
  .kartu-menu {
    --takik: 8px;
    background: var(--struk);
    padding: 1.1rem 1.15rem 1.5rem;
    border-top: 6px solid var(--daun);
    display: flex;
    flex-direction: column;
    gap: 0.9rem;
    mask: conic-gradient(from -45deg at bottom, #0000, #000 1deg 89deg, #0000 90deg)
      50% / calc(2 * var(--takik)) 100%;
  }
  .atas, .bawah { display: flex; justify-content: space-between; align-items: center; gap: 0.5rem; }
  .kategori, .badge, .ket { font-family: var(--mono); font-size: 0.72rem; }
  .kategori { text-transform: uppercase; }
  .badge { display: inline-flex; align-items: center; gap: 0.35rem; padding: 0.15rem 0.5rem; border: 1.5px solid currentColor; color: var(--daun); }
  .indikator { width: 7px; height: 7px; background: currentColor; }
  h3 { margin: 0; font-size: 1.35rem; line-height: 1.15; }
  .bawah { border-top: 2px dashed var(--garis); padding-top: 0.75rem; }
  .harga { margin: 0; font-family: var(--mono); font-weight: 600; font-size: 1.05rem; }

  .habis { border-top-color: var(--cabai); background: var(--struk-pudar); }
  .habis h3, .habis .harga { color: var(--redup); text-decoration: line-through; text-decoration-thickness: 2px; }
  .habis .badge { color: #fff; background: var(--cabai); border-color: var(--cabai); transform: rotate(-4deg); text-transform: uppercase; }
  .habis .indikator { background: #fff; }
</style>
