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
[~21 min] Pose the question to the audience. Pause 3 full seconds — let them think. This is where the mental model snaps into place. People get confused because they think actual Promise objects cross the network. They don't. React serializes a reference, streams the resolution later, and the client runtime handles the reconstitution. It's like a future/channel pattern over HTTP.
-->
