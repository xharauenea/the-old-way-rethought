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
[~22 min] Tell this as a story. The server is writing a letter, but doesn't have all the answers yet. It sends what it can and promises to fill in the blanks. The client reads the letter and waits for the updates.
-->
