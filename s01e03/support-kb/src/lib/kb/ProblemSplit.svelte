<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { groupByCause, readAs, uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === 4471));
  const groups = $derived(groupByCause(merged, tenantOf));
</script>

<p><strong>{merged.length}</strong> unique reports in #4471, <strong>{groups.length}</strong> problems.</p>

<table>
  <thead><tr><th>problem</th><th>reports</th><th>tenants</th><th>seen</th></tr></thead>
  <tbody>
    {#each groups as g (g.cause)}
      <tr><td><code>{g.cause}</code></td><td>{g.reports.length}</td><td>{g.tenants}</td><td>{g.firstSeen} → {g.lastSeen}</td></tr>
    {/each}
  </tbody>
</table>

{#each groups as g (g.cause)}
  {@const moved = readAs(g, notes.oneDayMove)}
  {#if moved}
    <p><small>{moved} of the {g.reports.length} <code>{g.cause}</code> reports read as a one-day move.</small></p>
  {/if}
{/each}
