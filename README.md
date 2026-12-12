# Stained-glass panel geometry, material area and SVG/DXF export

Edit a two-piece rectangular stained-glass panel in millimetres. Scale the panel, move its full-height vertical seam, reassign an existing material, and check coverage and material areas before exporting SVG/DXF designs or deriving a separate SVG cut guide with an explicit shared-seam gap.

agent-domain-stained-glass 0.1.0a4 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Existing-tool integration example

[Native ezdxf entity and material-area readback](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/ezdxf-stained-glass/) provides runnable source, tested versions and explicit interoperability limits. [Example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/ezdxf-stained-glass) is maintained in the canonical repository separately from this unchanged release snapshot. This is a maintainer-authored integration, not an official upstream extension or endorsement.

## Supported inputs

- Structured JSON with explicit mm units, two tiling rectangular pieces, one full-height vertical shared seam, and declared material IDs

## Compose operations

- Move the seam, inspect material area overages, and reassign an existing material on the candidate before validating and committing.
- Export to SVG and DXF, check delivery status, and retry the original export operation to recover a missing or altered file.
- Derive an SVG shared-seam cut guide from the committed design, verify the requested gap, and recover its immutable receipt and file.

The [CLI reference and worked examples](packages/stained-glass/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/stained-glass/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/5048ebf195ebd95cb10a65c9ea8b3ff9e309d1bb/docs/platforms/stained-glass.md) describes release verification.

### Profile limits

- Native PDF or generic SVG/DXF input
- Implicit units, curves, holes, voids, or layouts outside the two-rectangle profile
- New material registration, stock nesting, process-specific gap recommendations, or DXF cut guides
- Physical fabrication or safety verification

## Install a verified release

Use Python 3.11 or newer with the geometry and DXF dependencies. The bundled optional skills-v0.1.1 guide selects the same glass0.1.0a4 archive and describes export-cut-guide.

Download the wheel or npm archive and compare its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.5/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.5/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_stained_glass-0.1.0a4-py3-none-any.whl
adp-stained-glass capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_stained_glass-0.1.0a4-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.5/agent_domain_stained_glass-0.1.0a4-py3-none-any.whl) | `6301d84664eb999dc47c11d0fb87de25cc53589044f175f6d89f5f20866fa0f0` |
| [agent_domain_stained_glass-0.1.0a4.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.5/agent_domain_stained_glass-0.1.0a4.tar.gz) | `79e354616bca778c0f9024cba9121ba342e3acd0ceba69ea75241f81507adf19` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.5)

## Test this checkout

Use Python 3.11 or newer with the geometry and DXF dependencies. The bundled optional skills-v0.1.1 guide selects the same glass0.1.0a4 archive and describes export-cut-guide.

```sh
cd packages/stained-glass
python -m pip install .
python -m unittest discover -s tests -v
```

See the [package README](packages/stained-glass/README.md) for setup, the [domain index](capabilities.json) for machine-readable release information, and the [optional Skill](skills/stained-glass-panels/SKILL.md) for agent guidance.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/stained-glass. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain stained-glass --output new-output-directory
```

The generated checkout is under stained-glass-design in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/stained-glass/THIRD_PARTY_NOTICES.md)
