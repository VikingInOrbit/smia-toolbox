# Toolbox

One folder per language. Each holds:

- the formatting rules for that language, which smia copies into projects,
- a page with links to repositories worth depending on, and to the code to copy,
- `snippets`, common code to copy into a project, once there is any.

A language gets a folder when it has something to hold.

## Change a formatting rule

1. Change it here, for example in `python/ruff.toml`.
2. Run `smia update` in a project, and then `smia format`.

The rules are the same in every project, whichever visual style it uses.

## License

MIT, in `LICENSE`. In projects made with smia, it can be used under the project's own
license, without the MIT notice.
