---
theme: geist
title: "The Old Way, Rethought"
info: |
  ## The Old Way, Rethought
  A New Mental Model for Server-First React

  A 30-minute conference talk on React Server Components.
layout: cover
class: text-center
transition: slide-left
mdc: true
fonts:
  sans: Inter
  mono: Geist Mono
duration: 30min
---

# The Old Way, Rethought

A New Mental Model for Server-First React

<!--
Welcome everyone. I'm here to talk about a shift that's been happening in React — one that I think a lot of us have been thinking about wrong. Let's fix that.
-->

---

# About Me

<div class="mt-8 text-xl leading-relaxed max-w-2xl mx-auto">

- **Enea Xharau** — Full Stack Engineer @Ritech
- Was confused just as much as you, why do i have Blazor patterns in my React projects?
- Find me at [LinkedIn](https://www.linkedin.com/in/enea-xharau/)

</div>

<!--
[~1 min] Keep this to 15-20 seconds. The Blazor line is your credibility — it tells the audience you come from a server-rendered world and have perspective on why RSC feels familiar yet different. Then move on.
-->

---

# We've Been Thinking About Rendering Wrong

<div class="mt-8"></div>

<v-click>
<div class="text-xl mb-8 p-4 border border-gray-700 rounded text-gray-300 italic">
Quick show of hands — who wrote a useEffect to fetch data this week?
</div>
</v-click>

<v-clicks>

- **The SPA era** — everything runs in the browser. Ship a blank HTML page, load JS, render.

- **The SSR era** — render on the server for speed, then re-render in the browser to make it interactive.

- **The RSC question** — what if the server didn't just pre-render... but actually *owned* parts of the tree?

</v-clicks>

<!--
[~2 min] Start with the show of hands. Almost everyone will raise their hand — that shared experience primes them for the "old way" framing. Then set up the tension. The audience has lived through all three eras. The key insight is that each era changed WHERE rendering happens, but RSC changes WHO OWNS the rendering.
-->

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

---

# "Two Trees" is Wrong

<div class="text-center">

<div class="text-3xl mb-8">
<v-click><span class="line-through text-gray-500">Server Tree</span> + <span class="line-through text-gray-500">Client Tree</span></v-click>
</div>

<v-click>
<div class="text-3xl font-bold text-green-400">
One React tree. Two evaluators.
</div>
</v-click>

</div>

<v-click>
<div class="mt-8 text-lg leading-relaxed max-w-2xl mx-auto text-gray-300">
Some nodes run on the server. Some run in the browser. The server sends the browser what it needs to assemble the final output. But it's always <strong>one tree</strong>.
</div>
</v-click>

<!--
[~7 min] This is the most common misconception. People think there are two separate React trees. There aren't. There's one tree with nodes that evaluate in different runtimes.
-->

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
[~8 min] Developers often feel guilty adding 'use client'. Don't. It's not an escape hatch — it's how you tell React that this component needs the browser runtime.
-->

---

# Five Steps from Request to Hydration

<div class="mt-8"></div>

<v-clicks>

1. **Request hits the server** — a URL, a route, a navigation

2. **Server renders Server Components** — async functions resolve, data fetches complete

3. **Output becomes a Flight stream** — React elements serialized as streamable data

4. **Browser receives the stream, reconstructs the tree** — the client-side React runtime assembles the UI

5. **Client components hydrate where needed** — only interactive parts get JavaScript

</v-clicks>

<v-click>
<div class="mt-6 p-4 border border-gray-700 rounded text-gray-300">
<strong>What's in the stream?</strong> Element types, props, async placeholders, and client module references — React elements as serializable data. This is the <strong>Flight protocol</strong>, React's own wire format.
</div>
</v-click>

<v-click>
<div class="mt-4 text-xl font-semibold">
"The browser is not executing server components. It's receiving results."
</div>
</v-click>

<!--
[~10 min] Walk through this slowly. Each step is a click. The callout box expands on step 3 — the Flight protocol is not HTML, not JSON, it's a streaming format that describes React elements as serializable data. Think of it as React's own network protocol. The key insight is step 5 — hydration is targeted, not global.
-->

---
layout: two-cols
layoutClass: gap-4
---

# Data Fetching: Before & After

**The Old Way**

```tsx {all|2-3|5-11|13-14|all}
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

---

# Server Orchestrates, Client Interacts

```tsx {1|2-3|4-9|7|8|all}
// This is a Server Component (default)
async function Dashboard() {
  const data = await fetchAnalytics()
  return (
    <main>
      <h1>Dashboard</h1>
      <AnalyticsChart data={data} />
      <RecentActivity items={data.recent} />
    </main>
  )
}
```

<v-click>

```tsx
'use client'
function AnalyticsChart({ data }) {
  // Can use hooks, event handlers, browser APIs
  const [range, setRange] = useState('7d')
  return <InteractiveChart data={data} range={range} />
}
```

</v-click>

<!--
[~17 min] Notice line 7 and 8. AnalyticsChart is a client component — it needs hooks for interactivity. RecentActivity is a server component — it just displays data. The Dashboard orchestrates both. The title says it all.
-->

---

# Next.js Is One RSC Implementation

<div class="mt-8"></div>

<v-clicks>

| Next.js Concept | RSC Role |
|---|---|
| **App Router** | Renders RSC by default |
| **`'use client'`** | The boundary marker |
| **Layouts / Pages** | Orchestration layer for streaming + caching |

</v-clicks>

<v-click>
<div class="mt-12 text-lg text-gray-400">
Waku, RedwoodJS, and others are adopting the same architecture.
</div>
</v-click>

<!--
[~19 min] Important to separate the model from the framework. RSC is a React feature. Next.js is the most mature implementation, but it's not the only one.
-->

---
layout: two-cols
layoutClass: gap-8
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
[~20 min] These two concepts work in tandem. Suspense tells React WHAT can be deferred. Streaming tells React HOW to deliver it progressively. Together, they eliminate loading waterfalls.
-->

---

# How Can a Promise Cross the Network?

<div class="mt-8"></div>

<v-click>
<div class="text-xl mb-8 p-4 border border-gray-700 rounded text-gray-300 italic">
Think about it for a second — what do you think actually crosses the wire?
</div>
</v-click>

<v-clicks>

- **The Promise itself doesn't teleport.**

- What crosses the wire: a **placeholder** with an **identity**

- Server resolves the Promise, sends a **resolution message**

- Client runtime **wires up** the resolved value to the waiting slot

- **"Promises become streamed references."**

</v-clicks>

<!--
[~22 min] Pose the question to the audience. Pause 3 full seconds — let them think. This is where the mental model snaps into place. People get confused because they think actual Promise objects cross the network. They don't. React serializes a reference, streams the resolution later, and the client runtime handles the reconstitution. It's like a future/channel pattern over HTTP.
-->

---

# Promise Passing: The Story

<div class="mt-12 text-lg leading-relaxed">

<v-clicks>

<div class="mb-8 p-4 border border-gray-700 rounded">
<strong>1.</strong> Server renders and hits an <code>await</code> — the component is suspended.
</div>

<div class="mb-8 p-4 border border-gray-700 rounded">
<strong>2.</strong> React emits: <em>"Here's the tree so far"</em> + <em>"Here's a hole that depends on X"</em>
</div>

<div class="p-4 border border-gray-700 rounded">
<strong>3.</strong> Later, the server streams: <em>"Hole X is now value V"</em> — the client fills it in.
</div>

</v-clicks>

</div>

<!--
[~23 min] Tell this as a story. The server is writing a letter, but doesn't have all the answers yet. It sends what it can and promises to fill in the blanks. The client reads the letter and waits for the updates.
-->

---

# React Defines the Model. Bundlers Do the Wiring.

<div class="mt-8"></div>

<v-clicks>

- **Client components** are compiled into client bundles — shipped to the browser

- **Server components** are kept server-only — never included in client JS

- The Flight payload includes references like `"module #42 with these props"`

- The bundler maps module IDs to actual client-side chunks

</v-clicks>

<!--
[~25 min] The bundler is doing critical work here. It splits client and server code, assigns module IDs, and generates the manifest that maps those IDs to loadable chunks. This is why RSC currently requires framework-level integration.
-->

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

---

# What to Remember

<div class="mt-8"></div>

<v-clicks>

<div class="mb-6 p-4 border border-gray-700 rounded text-lg">
<strong>1.</strong> One tree, two evaluators — not two separate trees.
</div>

<div class="mb-6 p-4 border border-gray-700 rounded text-lg">
<strong>2.</strong> Server owns data, client owns interaction — <code>use client</code> is a declaration, not a penalty.
</div>

<div class="p-4 border border-gray-700 rounded text-lg">
<strong>3.</strong> Streaming bridges the gap — Suspense boundaries become network boundaries.
</div>

</v-clicks>

<!--
[~28 min] Slow down here. This is the consolidation moment. Give the audience 2-3 seconds per point to let each one land before clicking to the next. These are the three things they should take away.
-->

---
layout: cover
class: text-center
---

# RSC turns React into a distributed renderer.

<v-click>
<div class="text-2xl mt-8 text-gray-400">
The old way, rethought.
</div>
</v-click>

<v-click>
<div class="text-lg mt-12 text-gray-500">
Enea Xharau — @LinkedIn
</div>
</v-click>

<!--
[~30 min] End strong. One sentence summary. Pause. Then the tagline. Your name and handle stay on screen during Q&A so people can find you later. Thank you.
-->
