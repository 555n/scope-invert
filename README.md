# Scope Invert

Color inversion with mix control for [Daydream Scope](https://daydream.live).

Simple but effective — especially when sequenced with the beat-synced step sequencer for rhythmic negative flashes.

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Mix | 0-1 | 1.0 | Inversion amount (0=original, 1=fully inverted) |

## Install

In Scope **Settings > Nodes**, paste:
```
git+https://github.com/555n/scope-invert.git
```

## Notes

- Works as preprocessor or postprocessor
- Sequenceable via the 16-step parameter sequencer
- Zero overhead — single tensor operation
- MPS-safe

MIT License
