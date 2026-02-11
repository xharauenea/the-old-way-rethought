# Server Orchestrates, Client Interacts

```tsx {all|3|5-13|9-11|10|all}
// This is a Server Component (default)
async function Dashboard() {
  const promise = fetchAnalytics() // -> Promise
  return (
    <main>
      <SideBar />
      <Content>
        <h1>Dashboard</h1>
        <Suspense fallback={<div>Loading...</div>}>
          <AnalyticsChart promise={promise} /> // Passing the promise to the client component ??
        </Suspense>
      </Content>
    </main>
  )
}
```

```tsx {0|1|9|10|12|all}
'use client'
const ranges = {
  '7d': '7 days',
  '30d': '30 days',
  '90d': '90 days',
  '365d': '365 days',
} as const

function AnalyticsChart({ promise }) {
  const data = use(promise) // -> Promise gets resolved on the client -> This could be called conditionally
  // Can use hooks, event handlers, browser APIs
  const [range, setRange] = useState<keyof typeof ranges>('7d') // -> '7d' | '30d' | '90d' | '365d'
  return <InteractiveChart data={data} range={range} />
}
```


<style scoped>
/* h1 { font-size: 1.5rem !important; margin-bottom: 0.2rem !important; } */
:deep(.slidev-code) { font-size: 0.57rem !important; line-height: 1.3 !important; }
:deep(.slidev-code-wrapper) { margin-top: 0.2rem !important; margin-bottom: 0.2rem !important; }
</style>

<!--
[~17 min] Notice line 7 and 8. AnalyticsChart is a client component — it needs hooks for interactivity. RecentActivity is a server component — it just displays data. The Dashboard orchestrates both. The title says it all.
-->
