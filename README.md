# Stained-glass panel geometry, material area and SVG/DXF export

Keep piece IDs and material assignments visible across SVG and DXF. The shared-seam workflow takes two adjacent rectangular pieces in millimetres.

## Can I split a piece without changing glass quantities?

Two rectangles total 6,000 mm². Three pieces of 1,500, 2,100 and 2,400 mm² keep both material totals. This example uses synthetic inputs.

[panel.svg](examples/verified/stained-glass/sample/panel.svg) · [panel.dxf](examples/verified/stained-glass/sample/panel.dxf) · [How to keep a new seam position after a material limit fails](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/skills-v0.1.4/examples/decisions/stained-glass) · [Check results](examples/verified/stained-glass/sample/workflow-result.json) · [How it works](examples/verified/stained-glass/README.md)

Inspect straight PDF paths for open ends, closed contours and scale discrepancies. Split a rectangular piece vertically and track the resulting three pieces.

agent-domain-stained-glass 0.1.0a5 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/stained-glass/README.md) · [Agent guide](skills/stained-glass-panels/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/stained-glass/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/result/version` is missing or differs from
`0.1.0a5`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/pdf-preflight.py](packages/stained-glass/examples/pdf-preflight.py) → my-pattern.pdf. With approval, run the Python generator and its built-in check in the installed environment with a fresh directory argument. Copy the resulting straight-vector synthetic-panel.pdf as my-pattern.pdf for inspect-pdf.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py stained-glass --plan
python tools/try_workflow.py stained-glass --verify examples/verified/stained-glass/sample
```

### Repeat the workflow with the release archive

Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py stained-glass --out trial-stained-glass
python tools/try_workflow.py stained-glass --verify trial-stained-glass
python tools/try_workflow.py stained-glass --summary trial-stained-glass
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Existing-tool integration example

[Native ezdxf entity and material-area readback](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/ezdxf-stained-glass/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/ezdxf-stained-glass) separately from this release snapshot.

## Supported inputs

- Structured JSON with explicit mm units, two tiling rectangular pieces, one full-height vertical shared seam, and declared material IDs
- Vector PDF page or area for inspection only, or a two-piece design for splitting

## Compose operations

- Inspect straight PDF paths for open ends, closed contours and scale discrepancies.
- Experimental — Split a rectangular piece vertically and track the resulting three pieces.
- Move the seam, inspect material area overages, and reassign an existing material on the candidate before validating and committing.
- Export to SVG and DXF, check delivery status, and retry the original export operation to recover a missing or altered file.
- Derive an SVG shared-seam cut guide from the committed design, verify the requested gap, and recover its immutable receipt and file.

The [CLI reference and worked examples](packages/stained-glass/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/stained-glass/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/4b6ef1711a040f9af9815b120792714997d471dc/docs/platforms/stained-glass.md) describes release verification.

### Choose another workflow in these cases

- PDF-to-model conversion, unrestricted multi-piece editing or arbitrary SVG and DXF import
- Implicit units, curved panel pieces, holes, voids or shapes outside the specified rectangular profiles
- New material registration, stock nesting, process-specific gap recommendations, or DXF cut guides
- Physical fabrication or safety verification

## Install a verified release

Use Python 3.11 or newer with the geometry and DXF dependencies.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_stained_glass-0.1.0a5-py3-none-any.whl
adp-stained-glass capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_stained_glass-0.1.0a5-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/agent_domain_stained_glass-0.1.0a5-py3-none-any.whl) | `0fd5d700a181850cebec62444ec64e83c804634e857a3e81f4f08ed0a7f916a6` |
| [agent_domain_stained_glass-0.1.0a5.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/agent_domain_stained_glass-0.1.0a5.tar.gz) | `d9a90c05e4fb2dcceddbc8a1e28fdc843924bc9253141e902cce63717003dd44` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.9)

## Test this checkout

Use Python 3.11 or newer with the geometry and DXF dependencies. Start at the root of the checkout.

```sh
cd packages/stained-glass
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/stained-glass/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/stained-glass. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain stained-glass --output new-output-directory
```

The generated checkout is under stained-glass-design in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/stained-glass/THIRD_PARTY_NOTICES.md)
