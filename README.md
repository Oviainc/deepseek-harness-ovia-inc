> **Ovia Inc fork reference:** This repository is a fork of [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness), kept by Ovia Inc Studio Lab. Upstream credit: DeepSeek Harness is a DeepSeek AI project, released under the MIT License, preserved in this fork. Ovia modifications at the fork point: this reference note and the Ovia section below only; the code stands unchanged from the fork point until a later commit says otherwise.

# DeepSeek Harness, on the OVIA shelf

![Ovia Inc — DeepSeek Harness brand artwork, from the upstream desktop installer assets](apps/desktop/installer/assets/brand.png)

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

DeepSeek Harness sits on the OVIA harness shelf: an open-source agent harness from DeepSeek AI where everything is a plugin, built on the Cordis component framework, shipping a command line, a web UI and a desktop application around the same core. The seat is the architecture. A harness decides what an agent can perceive, which tools it can reach, and how its work is supervised, so a plugin-first harness from a frontier lab is a reference design the OVIA agent evaluations have to reckon with, beside the other harnesses on this shelf. It is in developer preview and moving fast, with breaking changes promised; the fork is therefore held as a dated snapshot of the design at the fork point, not a base to build on.

## Story

The fork enters the collection from a conviction the shelf keeps testing: the harness is the product, more often than the model is. The same model behaves like a different worker inside a different harness, and DeepSeek publishing its own harness, plugin by plugin on a composability framework with a research paper behind it, gives the collection the frontier-lab version of that argument in runnable form. We evaluate its plugin boundaries, its safety notice and session model, and how its desktop and web surfaces present agent work to the person supervising it. Upstream has moved thousands of commits past the fork point since; any adoption starts from a reviewed refresh, and the snapshot stands as the record of the design as first published.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines. DeepSeek Harness figure sur l'étagère des harnais d'OVIA : un harnais d'agent open source de DeepSeek AI où tout est un plugin, bâti sur le cadre Cordis, avec interface en ligne de commande, interface web et application de bureau autour du même noyau.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio. DeepSeek Harness está en el estante de arneses de OVIA: un arnés de agente de código abierto de DeepSeek AI donde todo es un complemento, construido sobre el marco Cordis, con línea de comandos, interfaz web y aplicación de escritorio alrededor del mismo núcleo.

# DeepSeek Harness

English | [中文](README.zh.md)

DeepSeek Harness (`dsh`) is an open-source agent harness developed by [DeepSeek AI](https://deepseek.com).

It is built on an **everything-is-a-plugin** architecture and powered by [Cordis](https://github.com/cordiverse/cordis), whose design is described in [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Documentation: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## Developer preview

DeepSeek Harness is in _developer preview_ and iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**

Review the [safety notice](SAFETY.md) before running the project.

## Run

### Run from `npm`

Install `Node.js`, then run:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. An SSH launch only prints the host URL because the SSH client or editor owns the local forwarded address. Pass `--no-open` to run the server without opening a browser. See [Web UI guide](docs/user/guide/index.md).

### Run from source

To run from a repository checkout:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepares the repository artifacts. `pnpm dsh web` uses those built artifacts without rebuilding.

## Community and support

- Submit feedback or bug reports through [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Add the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic to your plugin repository for discoverability.
- Join <a href="https://discord.gg/4MrtZUhpxg">DeepSeek Harness Discord community</a>.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

Start with the [development guide](docs/development.md) and [architecture documentation](docs/architecture.md).

`pnpm run dev:web` builds, serves, and rebuilds client bundles on source edits in one terminal, and `make help` lists the matching Make targets for Web and Desktop; the guide's application commands section owns the full table.

For agents, follow [AGENTS.md](AGENTS.md).

## Citation

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## License

[MIT](LICENSE)

Third-party dependencies and their licenses are disclosed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
