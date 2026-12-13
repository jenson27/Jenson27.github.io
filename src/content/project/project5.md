---
title: "AstralEngine"
description: "A JavaScript browser-based 3D game engine built while learning game development, with an ECS, WebGPU renderer, editor, and physics systems."
pubDate: "Dec 13 2026"
thumbnail: "/project5/engine-editor.png"
tags: ["project"]
---

My game development course got me curious about how game engines work under the hood. I started AstralEngine to apply what I’m learning and understand how scenes, physics, rendering, and gameplay systems fit together. I also hope to use it to build a game of my own.

<h2 class="card-title">🧩 Scenes and ECS</h2>

Scenes are JSON documents made from entities and components. Entities represent game objects, components hold their data, and systems update behavior such as physics, animation, rendering, and audio.

<h2 class="card-title">🛠️ Editor and Inspector</h2>

The Hierarchy lists the scene’s entities and lets me select one to edit. Viewport gizmos move, rotate, and scale entities, with optional snapping. The Inspector shows the selected entity’s components and lets me edit settings such as its transform, renderer, and physics body. Play mode runs a temporary scene copy.

<h2 class="card-title">📁 Assets and Animation</h2>

The Asset Browser organizes project files. The sprite animation editor lets me select frames, build clips, preview playback, and connect gameplay events to animations.

<img src="/project5/sprite-animation-editor.png" alt="Sprite animation editor with clips, frame timeline, preview, and event routing" class="w-full mb-6" />

<h2 class="card-title">⚙️ Physics</h2>

The engine has separate 2D and 3D physics systems. Parts of the 2D collision, shape, and solver code are ported from Box2D. Box3D is a reference for the 3D physics work, which I’m implementing in JavaScript. The systems support rigid bodies, colliders, collision events, and physics queries.

<h2 class="card-title">🎮 Rendering and Audio</h2>

The WebGPU renderer draws meshes, models, and sprites. Runtime systems also support 2D and 3D physics, plus browser audio through Web Audio.

<h2 class="card-title">📊 Profiling and Memory</h2>

The Profiler shows frame timings and system scopes. The Memory Tracker shows tracked resources and allocation changes.

<img src="/project5/profiler.png" alt="Profiler showing frame timings and system scopes" class="w-full mb-6" />

<img src="/project5/memory-tracker.png" alt="Memory tracker showing live resources and frame changes" class="w-full mb-6" />

<h2 class="card-title">💬 Development Challenges</h2>

<ul>
  <li><strong>Physics performance:</strong> Keeping physics responsive in JavaScript means watching the work done in each fixed update. I built CPU benchmarks to measure that work and compare 3D broadphase approaches.</li>
  <li><strong>Engine architecture:</strong> I had to organize scenes, assets, rendering, and gameplay systems while letting the editor and game share the runtime.</li>
  <li><strong>Editor experience:</strong> I worked on making the workflow clear, from selecting an entity in the Hierarchy to changing it with gizmos and editing its components in the Inspector.</li>
</ul>

<h2 class="card-title">🧰 Technology Stack</h2>

<ul>
  <li><strong>Language:</strong> JavaScript</li>
  <li><strong>Rendering:</strong> WebGPU and WGSL</li>
  <li><strong>Scene and asset data:</strong> JSON</li>
  <li><strong>Audio:</strong> Web Audio</li>
</ul>

<p>View the source on <a href="https://github.com/jenson27/AstralEngine">GitHub</a>.</p>
