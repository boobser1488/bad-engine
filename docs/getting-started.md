# Your first world in Bad Engine

[Русская версия](getting-started.ru.md) · [Architecture](architecture.md)

The `cubes` example lets you move a lamp around a wall and see how far its light reaches. It runs in a terminal without a GPU. You need Git and [stable Rust with Cargo](https://rustup.rs/). On Windows with the MSVC toolchain, install the **Desktop development with C++** workload from Visual Studio Build Tools for the linker.

```sh
git clone https://github.com/boobser1488/bad-engine.git
cd bad-engine
cargo run --locked -p cubes
```

Cargo downloads dependencies on the first run. The example prints a 16-row map: `@` is the lamp, `#` is a wall, and the hexadecimal digits `0` through `f` show the light from blocks, from darkest to brightest.

Type `d` and press Enter. A new map appears below the old one: the lamp has moved one cell to the right, and the light levels have changed around it. Use `a` for left, `w` for up and `s` for down. You can enter several moves at once (`wwd`). The lamp cannot pass through the wall. Type `q` and press Enter to quit.

## Try a dimmer lamp

Open [`examples/cubes/src/main.rs`](../examples/cubes/src/main.rs). The example builds a table of material properties, lays a floor at `y = 0`, and places the wall and lamp one cell above it. After you move, `compute_isolated` recalculates the light in this chunk. The map shows a horizontal slice at the lamp's height.

In the `LAMP` entry, change `with_emission(15)` to `with_emission(6)` and run the example again. The lamp still appears as `@`, but the light fades to `0` closer to it. You changed how far the light spreads, not how the lamp is drawn.

## Use the libraries in your own game

From the directory **containing** your `bad-engine` checkout, run `cargo new my-game`. Add these lines under the existing `[dependencies]` heading in `my-game/Cargo.toml`:

```toml
bad_engine_core = { path = "../bad-engine/bad_engine_core" }
bad_engine_voxel = { path = "../bad-engine/bad_engine_voxel" }
```

Copy [`cubes`'s `main.rs`](../examples/cubes/src/main.rs) to `my-game/src/main.rs` and run `cargo run` from `my-game`. These two libraries are all the terminal example needs. See the [architecture guide](architecture.md) when you want to add a window, sound or networking.
