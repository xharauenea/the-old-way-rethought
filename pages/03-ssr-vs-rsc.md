---
layout: two-cols
layoutClass: gap-8
---

# SSR Renders Twice. RSC Renders Right.

**Server-Side Rendering**

<v-clicks>

1. Server renders components to HTML
2. Browser downloads all the JS
3. React re-executes everything
4. Hydration attaches event handlers

</v-clicks>

<v-click>
<div class="mt-4 p-3 bg-red-500/10 border border-red-500/20 rounded">
Rendering twice. Full bundle shipped.
</div>
</v-click>

::right::

<div class="mt-12"></div>

**React Server Components**

<v-clicks>

1. Server renders server components as data
2. Browser receives a stream
3. Client assembles the tree
4. Only interactive components hydrate

</v-clicks>

<v-click>
<div class="mt-4 p-3 bg-green-500/10 border border-green-500/20 rounded">
Rendering in the right place. Minimal bundle.
</div>
</v-click>

<!--
[~5 min] This is the foundational comparison. SSR was always a performance hack — render early, then redo it. RSC is architecturally different: some components ONLY run on the server. The title says it all — let the two columns do the work.
-->
