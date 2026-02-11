---
layout: two-cols
layoutClass: gap-4
---

# Less Ceremony, New Debugging Challenges

<v-clicks>

- **You can't pass functions** across the server/client boundary — they aren't serializable

- **Server Actions** become the new "function passing" — RPC-style mutations

- **Debugging crosses runtimes** — stack traces split between server and browser

</v-clicks>

::right::

<div class="mt-12"></div>

<v-click>

**API Route (old)**

```tsx
// app/api/like/route.ts
export async function POST(req) {
  const { postId } = await req.json()
  await db.likes.create({ postId })
  return Response.json({ ok: true })
}
```

</v-click>

<v-click>

**Server Action (new)**

```tsx
async function likePost(postId: string) {
  'use server'
  await db.likes.create({ postId })
}
```

</v-click>

<v-click>
<div class="mt-4 text-sm font-semibold">
Same mutation. Less ceremony.
</div>
</v-click>

<!--
[~26 min] Be honest about the tradeoffs. RSC isn't free — there's a learning curve and new debugging challenges. But the DX wins, like Server Actions replacing boilerplate API routes, are real.
-->
