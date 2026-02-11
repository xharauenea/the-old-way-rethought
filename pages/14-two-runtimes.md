---
layout: two-cols
layoutClass: gap-8
---

# Two Runtimes, One Tree, Streaming Between

**Server Runtime**

<div class="mt-4 p-4 border border-blue-500/30 bg-blue-500/5 rounded">

<v-clicks>

- Executes server components
- Produces Flight stream
- Streams async holes as they resolve
- Owns data access & secrets

</v-clicks>

</div>

::right::

<div class="mt-12"></div>

**Client Runtime**

<div class="mt-4 p-4 border border-green-500/30 bg-green-500/5 rounded">

<v-clicks>

- Reconstructs the tree from stream
- Loads referenced client modules
- Hydrates interactive islands
- Suspends/resumes as holes resolve

</v-clicks>

</div>

<!--
[~27 min] This is the mental map to take home. Left box is the server, right box is the browser, and between them is a streaming protocol. Everything else is implementation detail.
-->
