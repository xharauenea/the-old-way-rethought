# We've Been Thinking About Rendering Wrong

<div class="mt-8"></div>

<v-click>
<div class="text-xl mb-8 p-4 border border-gray-700 rounded text-gray-300 italic">
Quick show of hands, who wrote a useEffect to fetch data this week?
</div>
</v-click>

<v-clicks>

- **The SPA era** - everything runs in the browser. Ship a blank HTML page, load JS, render.

- **The SSR era** — render on the server for speed, then re-render in the browser to make it interactive.

- **The RSC question** — what if the server didn't just pre-render... but actually *owned* parts of the tree?

</v-clicks>

<!--
[~3 min] Start with the show of hands. Almost everyone will raise their hand — that shared experience primes them for the "old way" framing. Then set up the tension. The audience has lived through all three eras. The key insight is that each era changed WHERE rendering happens, but RSC changes WHO OWNS the rendering.
-->
