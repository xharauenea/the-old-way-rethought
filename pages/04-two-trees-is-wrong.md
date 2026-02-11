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
