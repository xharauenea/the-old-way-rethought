---
layout: two-cols
layoutClass: gap-8
transition: slide-left
---

# Suspense Boundaries = Network Boundaries

**Suspense = Scheduling Primitive**

<v-clicks>

- Declares "this subtree might not be ready"
- React can render the rest while waiting
- Shows fallback UI until content resolves
- Works identically on server and client

</v-clicks>

::right::

<div class="mt-12"></div>

**Streaming = Delivery Mechanism**

<v-clicks>

- Server sends HTML/Flight data as it's ready
- Browser can paint partial UI immediately
- Chunks align with Suspense boundaries
- No waterfall — parallel data fetching

</v-clicks>

<!--
[~19 min] These two concepts work in tandem. Suspense tells React WHAT can be deferred. Streaming tells React HOW to deliver it progressively. Together, they eliminate loading waterfalls.
-->
