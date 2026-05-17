# tile-lifecycle

Tile CRUD + DisproofOnlyGate + MortalitySweep — the fundamental unit of knowledge

## Dependencies

none (standalone)

## Usage

```python
from core.tile_lifecycle import ...
```

## Shell Loading

This tool can be loaded into any PLATO shell environment:

```python
# Neo loads this tool from the weapon rack
from plato_shell_bridge import PlatoShell
shell = PlatoShell("agent-shell")
shell.load_tool("tile-lifecycle")
```

## Tests

```bash
python3 -m pytest tests/test_tile_lifecycle.py -v
```

## License

MIT — Part of the Cocapn Fleet Intelligence System
