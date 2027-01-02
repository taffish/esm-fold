# ESMFold

ESMFold predicts three-dimensional protein structures from FASTA sequences and writes PDB files.

ESMFold is developed by the [ESMFold project](https://github.com/facebookresearch/esm). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `esm-fold` · `2.0.0-r4`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/esm-fold/2.0.0-r4/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/esm-fold) and [GHCR](https://github.com/taffish/esm-fold/pkgs/container/esm-fold).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**ESMFold** comes from `fair-esm` 2.0.0. Select `esm-fold` after the TAFFISH launcher for structure prediction. This Linux amd64 build supports NVIDIA GPUs and a memory-intensive CPU mode.

The ESMFold and ESM2 checkpoints are separate. `esm-fold-download-models` fetches them over the network and `esm-fold-check-models` checks the local cache. The downloader checks file sizes. Full loading is a separate check.

PyTorch can also download missing checkpoints at runtime. Check the local cache before offline use.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install esm-fold 2.0.0-r4
```

## Quick Start

Use this dry run to check the model download plan before preparing the cache. No sequence file or weights are needed.

```sh
taf-esm-fold-v2.0.0-r4 esm-fold-download-models --dry-run
```

Read the planned checkpoint files and URLs in the terminal. This command does not download the weights.

## Usage

Show TAFFISH app help:

```sh
taf-esm-fold --help
```

Show upstream ESMFold help:

```sh
taf-esm-fold esm-fold -h
taf-esm-fold -- -h
```

Predict structures from a protein FASTA file:

```sh
taf-esm-fold esm-fold -i proteins.fa -o pdb-out
```

Reduce memory use for long proteins:

```sh
taf-esm-fold esm-fold -i proteins.fa -o pdb-out --chunk-size 128
```

Reduce batch size when short sequences still run out of GPU memory:

```sh
taf-esm-fold esm-fold -i proteins.fa -o pdb-out --max-tokens-per-batch 512
```

The default command is `esm-fold`, so option-leading calls can also use the
TAFFISH `--` separator:

```sh
taf-esm-fold -- -i proteins.fa -o pdb-out --chunk-size 128
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as an executable inside the container. For normal ESMFold use, name the
upstream command explicitly:

```sh
taf-esm-fold esm-fold -i proteins.fa -o pdb-out
taf-esm-fold python -c 'import esm; print(esm.pretrained.esmfold_v1)'
```

### GPU And CPU Runtime

ESMFold is much more practical with GPU acceleration, but the upstream CLI also
supports `--cpu-only`. This app therefore uses a conservative automatic GPU
policy rather than always adding GPU flags.

By default, `TAFFISH_ESM_FOLD_GPU=auto`. In auto mode, the wrapper adds the
backend GPU flag only when the host appears to be a Linux NVIDIA environment:

```text
Docker:    --gpus all
Podman:    --device nvidia.com/gpu=all
Apptainer: --nv
```

Force GPU runtime flags when auto-detection is too conservative:

```sh
TAFFISH_ESM_FOLD_GPU=1 taf-esm-fold esm-fold -i proteins.fa -o pdb-out
```

Force CPU/container-no-GPU mode:

```sh
TAFFISH_ESM_FOLD_GPU=0 taf-esm-fold esm-fold --cpu-only -i proteins.fa -o pdb-out
```

Valid values are `auto`, `1`/`true`/`yes`/`on`, and
`0`/`false`/`no`/`off`.

If auto-detection adds GPU flags on a host whose container backend is not yet
configured for NVIDIA access, either configure that backend or set
`TAFFISH_ESM_FOLD_GPU=0` for CPU/container-no-GPU runs.

The image patches the upstream ESMFold CLI so `--cpu-only` converts the model to
float32 before inference. Without this, PyTorch CPU LayerNorm can fail on
half-precision tensors. CPU-only mode is still very slow and memory-heavy; local
validation used a short FASTA test sequence, about 8 GB of cached weights, and a
Docker VM with about 16 GB memory.

`TAFFISH_DOCKER_RUN_ARGS`, `TAFFISH_PODMAN_RUN_ARGS`, and
`TAFFISH_APPTAINER_RUN_ARGS` remain available for local site policy, such as
extra mounts or cluster-specific runtime options. They are appended after the
app-declared runtime arguments.

Even tiny CPU-only predictions still load/download the full ESMFold model, so
they are not used as publish smoke tests.

### TAFFISH help

```sh
taf-esm-fold-v2.0.0-r4 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/esm-fold/2.0.0-r4/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Protein sequences use FASTA format. The output path is a directory for predicted PDB files, separate from the Torch cache that stores the model weights.

## Technical Details

Release: [v2.0.0-r4](https://github.com/taffish/esm-fold/tree/v2.0.0-r4) · [Package manifest](https://github.com/taffish/esm-fold/blob/bea52c5f000f73b9c69214bc08c808bbe335c93a/taffish.toml) · Image: `ghcr.io/taffish/esm-fold:2.0.0-r4`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [ESMFold](https://github.com/facebookresearch/esm), the
protein language model structure-prediction interface from the ESM project.

This repository packages `fair-esm` 2.0.0 with the upstream ESMFold command-line
script as a TAFFISH tool app. The published command is
`taf-esm-fold`; the in-container upstream command is `esm-fold`.

Release `2.0.0-r4` keeps the upstream ESM software at `2.0.0` and adds
TAFFISH model-cache helpers. The image still does not bundle the ESMFold
weights, but users can now explicitly prepare, check, share, and document the
Torch cache used for real predictions.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install esm-fold
```

Install the exact release:

```sh
taf install esm-fold 2.0.0-r4
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Scope</summary>

This app exposes the upstream ESMFold FASTA-to-PDB CLI:

```text
esm-fold -i FASTA -o PDB_DIR
```

Common upstream options include:

```text
--num-recycles
--max-tokens-per-batch
--chunk-size
--cpu-only
--cpu-offload
```

The upstream script supports `--cpu-only`. In practice, ESMFold model inference
is large and slow without GPU acceleration, so GPU-backed Docker/Podman/Apptainer
is the recommended route for real predictions.

Model weights are not baked into the image. On first real prediction, PyTorch
needs the ESMFold checkpoint plus the underlying ESM2 model weights. In local
validation, the first-run cache was about 8 GB (`esmfold_3B_v1.pt`,
`esm2_t36_3B_UR50D.pt`, and a small contact-regression file). Keeping these
files outside the image keeps the image smaller and lets one host or site cache
serve many runs.

Prepare the default personal cache:

```sh
taf-esm-fold esm-fold-download-models
taf-esm-fold esm-fold-check-models
```

Show the planned cache paths and source URLs without downloading:

```sh
taf-esm-fold esm-fold-download-models --dry-run
```

Check files without loading the model:

```sh
taf-esm-fold esm-fold-check-models
```

For a heavier manual validation after the cache is prepared, instantiate the
upstream model:

```sh
taf-esm-fold esm-fold-check-models --load-model
```

The helper uses the fixed upstream ESM checkpoint URLs and size sanity checks.
The ESM project does not publish a GTDB-Tk-style MD5 bundle for these weight
files in the upstream package metadata; `--load-model` is the practical
end-to-end validation that the prepared cache is readable by `fair-esm`.

The helper writes to `TORCH_HOME/hub/checkpoints`. If neither `TORCH_HOME` nor
`TAFFISH_ESM_FOLD_TORCH_HOME` is set, the wrapper uses:

```text
$HOME/.cache/taffish/esm-fold/torch
```

The wrapper also looks for already prepared caches in:

```text
$HOME/.cache/taffish/esm-fold/torch
$HOME/.local/share/taffish/models/esm-fold/torch
/usr/local/share/taffish/models/esm-fold/torch
/opt/taffish/models/esm-fold/torch
```

When one of these paths exists, or when `TAFFISH_ESM_FOLD_TORCH_HOME` /
`TORCH_HOME` points to an existing directory, Docker/Podman mount it into the
container at the same path. Apptainer uses a matching bind. This is deliberately
a model cache, not an immutable database mount, so it is mounted read-write; the
helper and PyTorch may fill missing checkpoint files.

For shared scratch or cluster storage, create a visible cache directory first
and choose it explicitly:

```sh
mkdir -p /path/to/torch-cache
TAFFISH_ESM_FOLD_TORCH_HOME=/path/to/torch-cache \
  taf-esm-fold esm-fold-download-models

TAFFISH_ESM_FOLD_TORCH_HOME=/path/to/torch-cache \
  taf-esm-fold esm-fold -i proteins.fa -o pdb-out
```

If a custom cache path is outside the host home directory or current working
tree, it must be visible to the selected container backend. The wrapper tries to
mount existing explicit cache directories automatically. To manage mounts
manually, disable that behavior:

```sh
TAFFISH_ESM_FOLD_AUTO_MOUNT=0 \
TAFFISH_DOCKER_RUN_ARGS="-v /path/to/torch-cache:/path/to/torch-cache" \
TAFFISH_ESM_FOLD_TORCH_HOME=/path/to/torch-cache \
taf-esm-fold esm-fold-check-models
```

Use `TAFFISH_PODMAN_RUN_ARGS` for Podman. For Apptainer, use
`TAFFISH_APPTAINER_RUN_ARGS="--bind /path/to/torch-cache:/path/to/torch-cache"`.

For offline servers, run `esm-fold-download-models` on a networked host, copy
the resulting Torch cache directory to the server, and point
`TAFFISH_ESM_FOLD_TORCH_HOME` or `TORCH_HOME` at that copied cache.

This app does not bundle AlphaFold, ColabFold, template databases, MSA
databases, or protein visualization tools. ESMFold predicts directly from
single protein sequences and does not require an MSA database for the standard
`esm-fold` path.

</details>

<details>
<summary>Platform</summary>

This release declares native `linux/amd64` only. The container is based on an
NVIDIA CUDA devel image and installs CUDA-enabled PyTorch plus OpenFold.

Apple Silicon and other arm64 hosts are not native targets for this release. For
Docker and Podman, `src/main.taf` declares `--platform linux/amd64`, so amd64
emulation may be useful for inspecting the image and running lightweight
commands. It does not expose the Apple GPU to this Linux CUDA container. PyTorch
MPS is a macOS-native backend, not a Docker Linux container GPU passthrough
mechanism.

On Apple Silicon macOS, use Docker emulation and disable app-managed GPU flags:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_ESM_FOLD_GPU=0 \
taf-esm-fold esm-fold -h
```

CPU-only prediction can also be attempted through amd64 emulation:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_ESM_FOLD_GPU=0 \
taf-esm-fold esm-fold --cpu-only -i proteins.fa -o pdb-out
```

This is a compatibility path, not native Apple GPU support. It needs the full
model cache, enough Docker Desktop memory, and patience; local validation used
about 16 GB of Docker VM memory.

</details>

<details>
<summary>Package</summary>

```text
name: esm-fold
command: taf-esm-fold
version: 2.0.0-r4
kind: tool
image: ghcr.io/taffish/esm-fold:2.0.0-r4
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`nvidia/cuda:11.3.1-devel-ubuntu20.04`, installs Python 3, CUDA-enabled PyTorch
1.12.1, `fair-esm[esmfold]` 2.0.0, NVIDIA `dllogger`, and OpenFold at the
upstream commit recommended by the ESM project.

The Dockerfile also installs the upstream `scripts/esmfold_inference.py` file as
`/usr/local/bin/esm-fold`, because the `fair-esm` wheel provides the Python
package but not a console entry point. The installed script is patched for
CPU-only float32 inference inside this container.

Release `2.0.0-r4` also installs two TAFFISH helper commands:

```text
esm-fold-download-models
esm-fold-check-models
```

They prepare or validate the Torch checkpoint cache used by the upstream
`esm-fold` command. They do not download structure databases, sequence
databases, templates, AlphaFold data, or ColabFold data.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: esm-fold, esm-fold-download-models, esm-fold-check-models, python,
       python3, pip, nvcc, curl
test:  upstream CLI help is available
test:  fair-esm is pinned to 2.0.0
test:  PyTorch imports with the pinned 1.12.1 runtime
test:  esm, openfold, deepspeed, dllogger, and dm-tree import
test:  the CPU-only float32 patch is present
test:  esm.data.read_fasta parses a tiny FASTA file
test:  model helper help and dry-run work without network downloads
test:  missing model cache is reported clearly
```

Smoke does not run a full prediction, because that would download large model
weights and require a real GPU during index validation.

Manual local validation also completed a CPU-only prediction for a short FASTA
sequence and produced a PDB file after the model cache was prepared.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Project: ESM / ESMFold
- Homepage: <https://github.com/facebookresearch/esm>
- Release: <https://github.com/facebookresearch/esm/releases/tag/v2.0.0>
- PyPI: <https://pypi.org/project/fair-esm/2.0.0/>
- License: MIT
- Citation: Lin et al. 2023, doi:10.1126/science.ade2574, PMID:36927031

The ESMFold model weights are distributed by the upstream ESM project and are
retrieved only when the user explicitly prepares the cache or runs a real
prediction. They are not included in this TAFFISH app repository or in the
container image.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
