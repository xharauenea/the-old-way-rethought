# React Defines the Model. Bundlers Do the Wiring.

<div class="mt-8"></div>

<v-clicks>

- **Client components** are compiled into client bundles — shipped to the browser

- **Server components** are kept server-only — never included in client JS

- The Flight payload includes references like `"module #42 with these props"`

- The bundler maps module IDs to actual client-side chunks

</v-clicks>

<!--
[~24 min] The bundler is doing critical work here. It splits client and server code, assigns module IDs, and generates the manifest that maps those IDs to loadable chunks. This is why RSC currently requires framework-level integration.
-->
