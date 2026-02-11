---
layout: two-cols
layoutClass: gap-4
transition: slide-left
---

# Data Fetching: Before & After

**The Old Way**

```tsx {0|1|3-4|5-13|15|all}
'use client'
function UserProfile({ id }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch(`/api/users/${id}`)
      .then(res => res.json())
      .then(data => {
        setUser(data)
        setLoading(false)
      })
  }, [id])

  if (loading) return <Spinner />
  return <h1>{user.name}</h1>
}
```

::right::

<div class="mt-12"></div>

<v-click>

<div class="text-lg mb-4 text-gray-400 italic">
Take a guess — how many lines does this become with RSC?
</div>

</v-click>

<v-click>

**The New Way**

```tsx
async function UserProfile({ id }) {
  const user = await db.users.find(id)
  return <h1>{user.name}</h1>
}
```

</v-click>

<v-click>
<div class="mt-8 text-lg font-semibold">
"The loading state? Suspense handles it."
</div>
</v-click>

<!--
[~15 min — MIDPOINT] This is the slide that gets the biggest reaction. Let the old code sink in — step through the highlights. Then ask "how many lines?" — let them guess a number. Most will say 7-8. Pause 2-3 seconds. Then click to reveal 3. The gasp is the point. The loading state, error handling — it's all handled by Suspense boundaries higher in the tree.
-->
