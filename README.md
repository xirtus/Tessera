<h1 align="center">Tessera</h1>

<p align="center"><b>Draw a million small things with Rust and wgpu, each at exactly the detail you can see.</b></p>

<p align="center"><img src="docs/media/forest.webp" alt="A camera rises from mushrooms in the moss until a whole forest clearing with boulders, ferns and fallen leaves is in view" width="100%"></p>

<p align="center"><i>One million separate objects: every cushion of moss, every fallen leaf, every fern.<br>449 million triangles if you drew them all. Tessera draws about 9 million of them for the wide view, and picks which ones again for every frame.</i></p>

---

Real ground is never a flat picture of ground. It is moss, leaves, twigs and stones, thousands to the square metre. Tessera makes that affordable.

You hand it your meshes and a list of where they stand. The GPU throws away what the camera can't see, picks the right level of detail for every single object, and draws the rest. The CPU never loops over your objects.

## Look inside

<table>
<tr>
<td width="50%"><img src="docs/media/detail.webp" alt="A line sweeps across the forest, showing the detail level of each object as a colour"></td>
<td width="50%"><img src="docs/media/objects.webp" alt="A line sweeps across the forest, showing each separate object in its own colour"></td>
</tr>
<tr>
<td><b>Detail where it counts.</b> Red is full detail, then yellow, green and blue. Each object is judged by how large it is on your screen, in pixels.</td>
<td><b>Every colour is its own object.</b> Nothing here is a texture pretending to be leaves. Each one can have its own place, tilt, size, age and wetness.</td>
</tr>
</table>

| | |
| --- | --- |
| **A million objects** | One small compute pass picks them, then one draw call per mesh and detail level |
| **Sun shadows** | The same objects, picked a second time from the sun's side. The dappled light above is cast by real leaves overhead |
| **Light through leaves** | Thin things glow when the sun is behind them |
| **Wet things shine** | Each object carries its own wetness |
| **Your materials** | Write one small WGSL function and decide how everything looks |
| **Fits your engine** | Use the built-in light, or write into your own G-buffer and shadow maps, or join a render pass you already have, with any sample count and reversed depth |
| **Plants included** | Moss, ferns, clover, grass, fallen leaves, twigs and mushrooms are ready to plant (`tessera::undergrowth`), colours too. All of it is made by code, no asset files |
| **Shares its shadows** | Other renderers can draw into the same shadow map or read it, which is how the demo makes its light shafts |
| **Lean** | 64 bytes per object. All 16 meshes of the forest fit in 45 MB, rocks included |
| **Real rocks** | The boulders and pebbles come from [RockForge](quarry), which splits a block along its joints, then weathers, chips and cracks it. It is in this repository, and you can use it on its own |
| **Real earth** | The forest soil is [MapSynth](https://github.com/xirtus/mapsynth)'s: crumbs, clods and pebbles worked out from math, wherever the moss lets you see it. Dig, and it knows how deep you are |

<p align="center"><img src="docs/media/forest.jpg" alt="The clearing at eye level: mossy boulders, ferns, mushrooms and autumn leaves in hazy sunlight" width="100%"></p>

## Walk through it, dig in it

<p align="center"><img src="docs/media/visit.webp" alt="A path is trodden through a bed of clover, then a hole opens at its end and a heap of soil grows beside it" width="100%"></p>

Tell Tessera what happened to the ground, and everything standing on it answers. Clover lies flat where feet have been, stem by stem, each at its full length. Where you dig, the plants are gone and their neighbours lean over the edge. Where you pile up soil, they disappear under it.

It costs next to nothing to say so. You keep a small map of the ground, and only the tiles that changed travel to the GPU. In the film above a step costs 49 to 197 KB, a moment of digging 246 KB, and standing still nothing at all. **Not one of the million objects is sent again.**

```rust
let mut map = GroundMap::new([448, 448], 0.01, [-2.24, -1.9]);          // 1 cm per cell
forest.set_ground(&device, &queue, &map, &how_each_mesh_answers)?;      // floor, plants, leaves, stones

map.update(|cell, ground| { /* lower it, wear it, heap soil on it */ });
forest.update_ground(&queue, &map);                                     // only what changed
```

The map is a [small crate of its own](ground), so your soil, rain or footstep code can write it and your terrain shader can read it too.

<p align="center"><img src="docs/media/dig.webp" alt="Soil flies from a hole to a heap in the clover, one spadeful at a time, with its shadow travelling over the leaves" width="100%"></p>

The flying soil is [Iguazu](https://github.com/xirtus/iguazu), our particle system. It draws into Tessera's shadow map and reads it back, so it shades the clover on its way and is shaded by the trees.

## Feel the wind

<p align="center"><img src="docs/media/wind.webp" alt="Gusts pass through clover, grass and ferns between mossy boulders, while a trodden path lies still" width="100%"></p>

Gusts travel across the clearing, and you can watch each one arrive. Every stem bends from its own root and keeps its length, the shadows sway along, and what has been trodden down stays down. Say how each mesh moves once, then give the wind every frame. That is 32 bytes, for however many plants there are.

```rust
forest.set_sway(&queue, &how_each_mesh_sways)?;                         // grass bends, leaves tremble, stones do nothing

wind.velocity = [3.6, -2.7];                                            // metres per second, change it whenever you like
wind.advance(dt);                                                       // each frame: the gusts travel on
forest.set_wind(wind);
```

The gusts are a few lines of shader code and the same rule in plain Rust. Let your trees, flags or falling leaves read them, and one gust moves everything it passes.

## Walk on the rug

<p align="center"><img src="docs/media/rug.jpg" alt="A red rug with small blue and gold diamonds. Two bare feet have pressed prints into its pile, and a hand has brushed one lighter stroke across it" width="100%"></p>

The same meshes, map and shader make a rug. Every tuft here is geometry. Where a foot has been, each one leans over along the nap at its full length, and the print shows because the light falls on it differently, as it does at home. The pale stroke is pile brushed the other way.

```sh
cargo run --release --example rug -- rug.png
```

## Try it

You need [Rust](https://rustup.rs) and nothing else. The whole forest is grown by code, so there are no asset files to download. wgpu supports Metal, Vulkan and DirectX 12. So far we have tested Tessera on Vulkan.

```sh
git clone https://github.com/xirtus/tessera
cd tessera
cargo run --release --features demo
```

Growing the forest takes about half a minute, most of it for the rocks. The picture and a small report land in `tessera-out/`. Things to play with:

```sh
# close to the moss (0) or the whole clearing (1)
cargo run --release --features demo -- --at 0.2

# see the detail levels, or each object in its own colour
cargo run --release --features demo -- --view detail
cargo run --release --features demo -- --view objects

# tread a path and dig a hole
cargo run --release --features demo -- --visit 8 --look -0.70,0.95,1.62,-0.92,0.0,0.72

# dig the hole one spadeful at a time, and watch the soil fly
cargo run --release --features demo -- --dig 4 --wind 3 --frames 66 --look -0.78,0.60,0.88,-1.16,0.05,0.24

# a gusty wind, 60 pictures of it
cargo run --release --features demo -- --wind 4.5 --frames 60 --look -0.62,0.42,1.55,-0.85,0.05,0.62

# the whole flight, as numbered pictures
cargo run --release --features demo -- --frames 60
```

## Use it

```rust
// Once: your meshes (each with its detail levels), then where everything stands.
let mut forest = ScatterRenderer::with_sun_shadows(&device, &meshes, my_material, color_format, depth_format, 4096)?;
forest.set_instances(&device, &objects)?;

// Every frame: let the GPU choose, then draw what it chose.
forest.encode_cull_with_sun(&queue, &mut encoder, &camera, &light, &sun_shadow);
forest.draw(&mut render_pass);
```

## How it works

```mermaid
flowchart LR
    A[A million objects] --> B{Can the camera see it?}
    B -->|no| X[Skipped]
    B -->|yes| C{How many pixels across?}
    C -->|large| D[Full detail]
    C -->|medium| E[Simpler mesh]
    C -->|tiny| F[A few triangles]
    C -->|too small to see| X
    D & E & F --> G[GPU draws exactly these]
```

## Checked, not promised

- **The GPU agrees with the CPU.** The rule that picks each object's detail also exists as plain Rust code. The demo compares the two on every frame it renders. Over the 60 frames of the flight above, 57 matched exactly. In the other three, rounding put one or two objects that sat right on a limit one detail level over. The 34 frames of the walk and the 60 frames of wind matched exactly.
- **Nothing grows out of a rock.** A test checks where every fern, sorrel and grass plant stands in a 60,000-object forest, against the actual triangles of the boulders.
- **A boot flattens what is under the boot, and stretches nothing.** One test tramples half a fence and checks that this half lies flat and the other still stands, then digs under it and checks that those boards are gone. Another digs, tramples and heaps in a 60,000-object forest and holds the GPU's choice of what is left against the CPU's.
- **The wind bends, it does not uproot.** A test blows on a fence and checks that its top leans downwind while its foot stays put, and that a trodden one does not move at all. Another asks the GPU and the CPU for the gust at 512 places and compares.
- **Shadows are where they belong.** A test puts a roof over a floor and checks that the floor goes dark under it and nowhere else.

**Speed so far:** the wide view above, at 1280 × 720 with four samples per pixel, shadows and all the finishing effects, takes about 7 seconds on a 4-core cloud processor *with no graphics card at all*, where the CPU does the GPU's job. Numbers from real graphics cards will appear here once we have measured them.

## Newer in Foreplay

In [Foreplay](https://github.com/xirtus/Foreplay)'s `crates/foreplay-tessera-scatter` (not yet copied back here):

- **`ScatterRenderer::reshape` (`#442`):** updates a prototype LOD's vertices in place without re-uploading all instances.
- **Isla island window (`#430`, `#439`, `#442`, `#448`, `#453`):** about 3,400 buildings and 20 landmarks across districts, with a drivable car, a breakable house, and up to 72 people and 28 cars from Eris's errands.

## Good to know

- You bring the detail levels for each mesh. Tessera picks between them, it does not make them yet.
- A material can tilt the surface for detail finer than the mesh, by setting `scatter_normal`.
- Trodden plants stay down until your map says otherwise. Growing back is up to you.
- Objects switch between detail levels in one step, without a fade.
- Objects hidden behind other objects are still drawn.
- This is version 0.1, and names may still change.

## The bigger Tessera

This repository holds the part that draws many small things. Its sibling draws *one huge* thing: it cuts a mesh of a million triangles or more into small clusters and picks the detail cluster by cluster. That part still lives inside [Foreplay](https://github.com/xirtus/foreplay), our game engine in Rust, under [`crates/foreplay-render`](https://github.com/xirtus/foreplay/tree/master/crates/foreplay-render/src). It has [made the same choice, cluster for cluster](https://github.com/xirtus/foreplay/tree/master/docs/design/tessera-second-backend-linux-vulkan-v1), on an NVIDIA RTX 3070, on an Intel graphics chip and on a plain CPU. Bringing it here is the next step.

Tessera pairs with [Iguazu](https://github.com/xirtus/iguazu), our GPU particles that touch the world and stay where they land. Tessera is the ground, and Iguazu is what falls on it.

A *tessera* is one small tile of a mosaic.

## The whole stack

Each of these does one thing well. They were made to work together, and they meet in Foreplay.

| | What it makes | |
| --- | --- | --- |
| **[Foreplay](https://github.com/xirtus/Foreplay)** | The game engine where all of these meet | **Start here** for a whole game |
| **[Genny](https://github.com/xirtus/genny)** | People, from bones to skin | The people in your world |
| **[Fauna](https://github.com/xirtus/fauna)** | Animals, from bones to fur and feathers | The animals around them |
| **[Uvea](https://github.com/xirtus/uvea)** | Eyes for people and animals, grown and lit by real optics | Looks back at you |
| **[Flora](https://github.com/xirtus/flora)** | Trees, plants and forests | Where both can hide |
| **[Instinct](https://github.com/xirtus/instinct)** | How bodies move: walking, swimming, flying, faces | Moves people and animals |
| **[Eris](https://github.com/xirtus/eris)** | What people and animals want, and what they decide to do | Makes a lion hunt |
| **[MapSynth](https://github.com/xirtus/mapsynth)** | Materials grown from math, no photo textures | Bark, soil, rock |
| **[Tessera](https://github.com/xirtus/Tessera)** | A million small things, each at the detail you can see | You are here |
| **[Iguazu](https://github.com/xirtus/iguazu)** | Particles that touch the world and stay where they land | Dust, spray, sparks |
| **[Neptune](https://github.com/xirtus/neptune)** | Water: oceans, rivers and waterfalls | Something to swim in |
| **[RockForge](https://github.com/xirtus/rockforge)** | Rocks that split, weather and crack | Something to climb |
| **[Miss Daisy](https://github.com/xirtus/missdaisy)** | Cars, suspension and driving | Something to drive |

If you want ground full of small things, you are in the right place. If you want someone to walk on it, start with [Foreplay](https://github.com/xirtus/Foreplay).

## Licence

[MPL-2.0](LICENSE). Use it in any project, open or closed. If you change Tessera's own files, share those changes.
