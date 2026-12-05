# How Bad Engine fits together

[Русская версия](architecture.ru.md) · [Getting started](getting-started.md)

Your application owns the entry point and defines its materials. The engine knows how light spreads between cells; your game decides which block is a lamp and how much light it emits. [`cubes`](../examples/cubes/src/main.rs) shows both sides of this boundary in one file.

| If you need to… | Start here |
|---|---|
| Store blocks, describe materials or convert world coordinates to local coordinates | [`bad_engine_core`](../bad_engine_core/src/lib.rs): `Chunk`, `ChunkPos`, `BlockTable`, `BlockFacts` |
| Calculate light, check collisions or merge faces into rectangles | [`bad_engine_voxel`](../bad_engine_voxel/src/lib.rs): `lighting`, `collide`, `faces`, `rectangles` |
| Open a window and handle keyboard, mouse or touch input | [`bad_engine_platform`](../bad_engine_platform/src/lib.rs) |
| Work with cameras, shadows, GPU resources or Blockbench models | [`bad_engine_render`](../bad_engine_render/src/lib.rs) |
| Lay out widgets, handle clicks or edit text | [`bad_engine_ui`](../bad_engine_ui/src/lib.rs) |
| Mix and play audio | [`bad_engine_audio`](../bad_engine_audio/src/lib.rs) |
| Establish a connection with a Noise handshake and exchange encrypted messages | [`bad_engine_net`](../bad_engine_net/src/lib.rs) |
| Accept connections, schedule ticks or generate chunks | [`bad_engine_server`](../bad_engine_server/src/lib.rs) |
| Compute a compatibility fingerprint for native mods from `build.rs` | [`bad_engine_build`](../bad_engine_build/src/lib.rs) |

## From a world coordinate to a light level

1. Build a `BlockTable`. `AIR` is reserved for an empty cell; your game supplies the properties of the other materials.
2. Call `ChunkPos::from_global(x, z)` to get the chunk position and the local `x` and `z`, including for negative world coordinates. A chunk measures 16 × 384 × 16 cells along X, Y and Z. Use the `CHUNK_SIZE_*` constants in code.
3. For a single chunk, pass `&chunk.blocks` and the block table to `lighting::compute_isolated`. Read the resulting byte at `Chunk::index(x, y, z)` using **local** coordinates. The high four bits hold light from blocks (`byte >> 4`); the low four hold skylight (`byte & 0x0f`).
4. When light needs to cross chunk boundaries, use [`BlockSource` and `LightMap`](../bad_engine_voxel/src/lighting.rs). Your `BlockSource` provides access to the world's blocks. `LightMap` stores the calculated light and updates affected cells when a block changes.

## Workspace commands

Run these from the repository root. `--locked` keeps dependency versions pinned to `Cargo.lock`.

| Command | What it does |
|---|---|
| `cargo run --locked -p cubes` | Runs the terminal lighting example |
| `cargo test --locked -p bad_engine_voxel --lib` | Tests voxel algorithms without opening a window |
| `cargo check --locked --workspace --all-targets` | Checks libraries, examples and test targets for the current platform without running them |
| `cargo test --locked --workspace` | Runs the workspace tests |
| `cargo doc --locked --workspace --no-deps --open` | Builds and opens the local API reference |

Use `cubes` to exercise voxel lighting. Its terminal output does not exercise the 3D renderer.
