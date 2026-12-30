<div align="center">

### An End-to-End Multimodal GUI Agent for Real Mobile Environments

*Trained and evaluated in a **real-device closed loop** — closing the benchmark-to-reality gap.*

<p>
  <a href="https://seerray-lab.github.io/Xiaomi-GUI-0-Blog/"><img src="https://img.shields.io/badge/🌐_Project_Page-Xiaomi--GUI-ff6700?style=flat-square" alt="Project Page"/></a>
  <a href="https://huggingface.co/collections/SeerRay-Lab/xiaomi-gui-0"><img src="https://img.shields.io/badge/🤗_HuggingFace-Xiaomi--GUI--0-FFD21E?style=flat-square" alt="HuggingFace"/></a>
</p>

</div>

## Xiaomi-GUI Series

This repository hosts the Xiaomi-GUI series of GUI agents for real mobile environments. Each generation lives in its own top-level directory, with its own README, code, benchmarks, and results.

| Generation | Report | Model | Code | RealMobile<br>Success / Progress | AndroidWorld |
|---|---|---|---|:---:|:---:|
| **Xiaomi-GUI-0** | [arXiv 2606.31410](https://arxiv.org/abs/2606.31410) | [HuggingFace](https://huggingface.co/collections/SeerRay-Lab/xiaomi-gui-0) (coming soon) | [`xiaomi-gui-0/`](xiaomi-gui-0/) | 72.0% / 85.8% | 78.9% |

Results are for Xiaomi-GUI-0-30B-A3B, as reported in the technical report. RealMobile is a real-device benchmark of 100 tasks across 14 live apps, scored by fine-grained sub-goals. See [`xiaomi-gui-0/README.md`](xiaomi-gui-0/README.md) for the full comparison against other models.

## Repository Layout

```
xiaomi-gui/
├── xiaomi-gui-0/            # Xiaomi-GUI-0: agent runtime, benchmarks, sample trajectories
│   ├── guiness/             #   Desktop client (PySide6) + Android companion app
│   ├── android_world_eval/  #   Emulator benchmark: AndroidWorld with a screenshot-only agent
│   ├── realmobile/          #   Real-device benchmark: 100 tasks, sub-goal scoring
│   └── demo/                #   Sample AndroidWorld trajectories
├── LICENSE
└── THIRD_PARTY.md
```

Each generation directory is self-contained; start from its README. New generations are added as sibling directories.

## License

Apache License 2.0 — see [LICENSE](LICENSE). Third-party components and their licenses are listed in [THIRD_PARTY.md](THIRD_PARTY.md).

## Citation

Each generation has its own citation; see the Reference section of [`xiaomi-gui-0/README.md`](xiaomi-gui-0/README.md).
