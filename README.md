# sim2d

A WebGPU playground of generated cellular automata. The update rule for each RGB channel is a WGSL function assembled from a seed (`src/SeededRandom.ts`); the rule is applied to a grid the size of the window in ping-pong buffers, and the result is drawn as a full-screen image. One seed gives drops, another waves or mould-like growth.

Earlier commits hold hand-written rules, among them a Sierpinski triangle (`src/triangle.glsl.ts`).

```sh
pnpm install
pnpm dev
```

Needs a browser with WebGPU. Made in February 2026; a playground, not a library.

README written with AI assistance.
