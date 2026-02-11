---
layout: two-cols
layoutClass: gap-8
---

# Different Capabilities, One Tree

**Server Components can:**

<v-clicks>

- `async/await` directly in the component
- Access databases, filesystem, secrets
- Zero bundle size cost
- **Cannot:** `useState`, `useEffect`, event handlers, browser APIs

</v-clicks>

::right::

<div class="mt-12"></div>

**Client Components can:**

<v-clicks>

- `useState`, `useEffect`, refs
- Event handlers, browser APIs
- Full interactivity
- **Cannot:** async component functions, direct server resources

</v-clicks>

<v-click>
<div class="mt-12 text-lg font-semibold text-center">
"`use client` is not a penalty. It's a declaration of intent."
</div>
</v-click>

<!--
[~9 min] Developers often feel guilty adding 'use client'. Don't. It's not an escape hatch — it's how you tell React that this component needs the browser runtime.
-->
