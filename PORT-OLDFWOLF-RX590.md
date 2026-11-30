# VIctory Polaris — port selectivo Old Wolf para RX 590

## Estado

Port de código fuente **experimental y sin compilar ni probar en GPU**. Está hecho sobre los dos ZIP de código fuente aportados en esta conversación:

- Base: `victory-polaris-main`.
- Referencia: `victory-rx580-rx580-main-fps` (Old Wolf / RX 580).

## Cambio incluido

Solo se modifica `crates/victory-shader/src/emit/lower.rs`.

Se adapta la emulación de wave32 de Old Wolf para hosts D3D12 cuyo mínimo de wave es 64 (caso GCN4/Polaris): un wave físico de 64 lanes se trata como dos waves lógicos de 32 lanes. El cambio mantiene las operaciones entre lanes dentro de la mitad correspondiente, y adapta:

- reducción y prefijo wave (`waveActiveOp`, `wavePrefixOp`),
- reducción de 16 bits (`Shape::Half`),
- extracción de máscaras/ballots,
- índice de lane y `thread_id`,
- `waveReadLaneFirst` / `v_readfirstlane_b32`,
- `waveReadLaneAt` / `v_readlane_b32`,
- `ds_bpermute_b32`.

La activación es automática solo cuando el programa fuente usa wave32 y Polaris fuerza la recompilación del shader como wave64 (`!native.wave64 && x.wave64`). Los shaders nativos wave64 no cambian.

## Deliberadamente no portado

No se copiaron `mesh_indirect.rs`, el nuevo `MeshFallback`, `ei_merge`, `ei_flat`, ni los reemplazos grandes de `draw.rs`, `pipeline/host.rs`, `shader_cache.rs` y `host.rs`.

Motivo: Old Wolf usa otro contrato de fallback (tres UAV/SRV separados, firmas indirectas y conversión/batching de registros). Polaris usa `MeshEmu`, un buffer de salida empaquetado, prep/slot-map y sus propios root signatures. Copiar archivos completos mezclaría layouts, parámetros y firmas incompatibles y podría hacer que el juego deje de crear pipelines o dibujar.

La optimización `ei_merge` / `ei_flat` es la mayor mejora de FPS publicada por Old Wolf, pero para Polaris requiere una adaptación de arquitectura, no un trasplante textual. Este paquete no la implementa ni promete un salto de FPS.

## Validación pendiente

No había `cargo`, `rustc` ni `rustfmt` instalados en el entorno de preparación; por eso no se pudo ejecutar `cargo fmt`, `cargo test` ni compilar el binario. El ZIP contiene **código fuente**, no un ejecutable listo para Americas Launcher.

En Windows, con Rust 1.98.1 (según `rust-toolchain.toml`) y MSVC C++ Build Tools instalados, la secuencia inicial recomendada es:

```powershell
cargo fmt --all -- --check
cargo test -p victory-shader --lib --locked -- --test-threads=1
cargo build --release -p victory --features victory-gpu/diagnostics --locked
```

Si falla alguna prueba o compilación, no se debe reemplazar el runner que ya funciona. Primero hay que corregir el error con el log completo. Después de compilar, hay que regenerar/calentar la caché de shaders porque cambió el traductor.
