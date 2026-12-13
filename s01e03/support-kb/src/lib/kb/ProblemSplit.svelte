<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  type Problem = 'parser' | 'hint' | 'one-day';

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === 4471));

  function problemOf(r: Report): Problem {
    if (notes.oneDayMove.includes(r.id)) return 'one-day';
    return r.channel === 'form' && tenantOf(r)?.form === 'booking-v3' ? 'hint' : 'parser';
  }

  const rows = $derived(
    (['parser', 'hint', 'one-day'] as Problem[]).map((p) => {
      const rs = merged.filter((r) => problemOf(r) === p);
      const days = rs.map((r) => r.receivedAt.slice(0, 10)).sort();
      return { p, n: rs.length, tenants: new Set(rs.map((r) => r.tenant)).size, first: days[0], last: days[days.length - 1] };
    }),
  );
</script>

<p><strong>{merged.length}</strong> unique reports in #4471, <strong>{rows.length}</strong> problems.</p>

<table>
  <thead><tr><th>problem</th><th>reports</th><th>tenants</th><th>seen</th></tr></thead>
  <tbody>
    {#each rows as r (r.p)}
      <tr><td><code>{r.p}</code></td><td>{r.n}</td><td>{r.tenants}</td><td>{r.first} → {r.last}</td></tr>
    {/each}
  </tbody>
</table>
