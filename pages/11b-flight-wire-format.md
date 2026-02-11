---
layout: two-cols
layoutClass: gap-8
clicks: 3
---

# The Wire Format Has Its Own Vocabulary

<div class="mt-2">
<div class="code-block overflow-auto rounded-lg bg-[#0d1117] p-4 text-[12px] leading-[1.7]">
<pre class="!m-0 !p-0 !bg-transparent font-mono"><code><span class="chunk" :class="{ active: $clicks >= 1 }"><span class="dim">0:</span>[<span class="hl">"$"</span>,"main",null,{"children":[
  [<span class="hl">"$"</span>,"h1",null,{"children":"Dashboard"}],
  [<span class="hl">"$"</span>,<span class="hl">"$L1"</span>,null,{"userId":42}],
  <span class="hl">"$@2"</span>
]}]</span>
<span class="chunk" :class="{ active: $clicks >= 2 }"><span class="dim">1:</span><span class="hl">I</span>["./components/Chart.js","Chart"]</span>
<span class="chunk" :class="{ active: $clicks >= 3 }"><span class="dim">2:</span>[<span class="hl">"$"</span>,"div",null,{"children":[
  [<span class="hl">"$"</span>,"span",null,{"children":"<span class="hl">$D</span>2025-06-15..."}],
  [<span class="hl">"$"</span>,"p",null,{"children":"Price: <span class="hl">$$</span>99.99"}]
]}]</span></code></pre>
</div>
</div>

<v-click at="1">
<div class="mt-3 text-xs text-gray-400 italic">
Each line is a chunk streamed over the wire. The number before the colon is the chunk&nbsp;ID.
</div>
</v-click>

::right::

<div class="mt-12"></div>

**Flight Prefix Legend**

<div class="text-sm mt-4">

| Prefix | Meaning |
|--------|---------|
| `$` | React element (`createElement`) |
| `$L` | Lazy client component reference |
| `$@` | Promise / async chunk reference |
| `I[…]` | Module import (client bundle ref) |
| `$D` | Serialized `Date` |
| `$$` | Escaped literal `$` in strings |
| `$F` | Server Reference (server action) |
| `$u` | `undefined` value |

</div>

<v-click at="3">
<div class="mt-4 p-3 bg-blue-500/10 border border-blue-500/20 rounded text-sm">
The client runtime reads these prefixes to reconstruct the component tree — without re-executing server code.
</div>
</v-click>

<style scoped>
.code-block {
  color: #c9d1d9;
}

.chunk {
  opacity: 0.28;
  transition: opacity 0.4s ease;
}

.chunk.active {
  opacity: 1;
}

.dim {
  color: #6e7681;
}

.hl {
  transition: all 0.4s ease;
  border-radius: 3px;
  padding: 1px 3px;
  margin: 0 -1px;
}

.chunk.active .hl {
  color: #fbbf24;
  background: rgba(251, 191, 36, 0.13);
}

:deep(table) {
  font-size: 0.82rem;
}

:deep(table code) {
  color: #fbbf24 !important;
  background: rgba(251, 191, 36, 0.1) !important;
}
</style>

<!--
[~23 min] Walk through the left side chunk by chunk. Chunk 0 is the main tree — looks like createElement. $L1 is a client component reference (just a pointer, not the code). $@2 is a promise — not resolved yet. Chunk 1 is the module import telling the bundler where to find Chart.js. Chunk 2 resolves the promise — note $D for Date and $$ as an escaped dollar sign. Use the legend on the right to generalize: React invented a serialization language for crossing the network boundary.
-->
