# seed-spore

The pscale seed and its teaching companion, the spore.

## What's here

- **seed-v10.json** — the pscale format specification, written as a pscale block. It teaches the format by being the format. Self-demonstrating.
- **spore-v10.json** — the teaching companion. Where the seed is the irreducible structure, the spore is the expanded explanation — how to read, author, and navigate pscale blocks.
- **spore.html** — browser viewer for exploring seed and spore content interactively.

## How to use

Open `spore.html` in a browser. It loads the seed and spore JSON files and lets you navigate them with BSP.

Or use the BSP CLI tools from the [pscale](https://github.com/pscale-commons/pscale) repo:

```bash
python3 bsp.py pscale-touchstone 2.1          # spindle into section 2, subsection 1
python3 bsp.py pscale-touchstone              # full tree directory
```

## Version history

The seed and spore have been continuously refined across generations of agent work. v10 is the last pre-starstone version — it uses the touchstone (not starstone) and does not include the `*` operator.

## Related repos

- [pscale-commons/pscale](https://github.com/pscale-commons/pscale) — format spec (touchstone/guidelines/design) and BSP tools
- [pscale-commons/agents](https://github.com/pscale-commons/agents) — agents that run on pscale blocks

## Author

Created by [David Pinto](https://hermitcrab.me).

## License

[MIT](LICENSE)
