# ISPD27 Contest: Containers and Submission Information

## Container

The intention of this container is to provide a consistent interactive environment for development and evaluation. It is based on Ubuntu 24.04 and contains:
- OpenROAD - Binary installation with sources at `/OpenROAD` (Commit `8443f6f`).
- OpenROAD-Flow-Scripts (commit `a12d469`)
- Conda (Miniconda)
- Miscellaneous tools including Yosys and Kepler-formal.

See the [Dockerfile here](./dockerfile). A precompiled image can be retrieved from the Docker Hub [`udxs/ispd27:v2`](https://hub.docker.com/repository/docker/udxs/ispd27/tags/v2/sha256:44e13208c5fd225b5809b01d706e24a001f503387c142299c5426d8e124d6c2b). This image is also compatbile with Apptainer (formerly Singularity) - see below.


Compacted versions, without included sources/build data, are available under `udxs/ispd27:v2a`. An Apptainer-specific SIF image is also available under `oras://docker.io/udxs/ispd27:v2ea`.

## Submission Format (`.sif`)

All submissions must be packaged as a single **Singularity / Apptainer `.sif` image** (maximum size: **64 GiB**). Basing your image on `udxs/ispd27:v2` is recommended, though custom Linux base images are permitted.

### Required Entrypoint: `/opt/run.sh`

Your container must provide an executable `/opt/run.sh` (`chmod +x /opt/run.sh`) that accepts three directory flags:

```bash
/opt/run.sh --design <design_dir> --platform <platform_dir> --output <output_dir>
```

- `--design <design_dir>`:  Read-only directory containing a single benchmark with a `benchmark.json` manifest file (see `benchmarks/` in this repo for examples of this format). Paths referenced in `benchmark.json` are relative to `<design_dir>`.
- `--platform <platform_dir>`: Read-only directory containing the ASAP7 PDK platform files and libraries.
- `--output <output_dir>`: Writable directory where your tool must write **`output.def`** and **`output.v`**.
- No network access is available during evaluation; all binaries and dependencies must be self-contained inside your `.sif`. There is no separate time allowance for compilation.
- For GPU submissions, **CUDA 13.1.0 or earlier** is required.

### Example `/opt/run.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

DESIGN=""
PLATFORM=""
OUTPUT=""

while [[ $# -gt 0 ]]; do
  case "$1" in
    --design)   DESIGN="$2"; shift 2 ;;
    --platform) PLATFORM="$2"; shift 2 ;;
    --output)   OUTPUT="$2"; shift 2 ;;
    *) echo "Unknown argument: $1" >&2; exit 2 ;;
  esac
done

/opt/my_solver --design "${DESIGN}" --platform "${PLATFORM}" --output "${OUTPUT}"
```

### Using Apptainer (Singularity) Interactively 

For users with supercomputing environments, including contestants granted access to the Purdue Anvil system, it is possible to use Apptainer/Singularity instead of Docker. Unlike Docker, Apptainer (in `fakeroot` mode) will make your container directories read-only.

Thus, to support package installation, you need to create a writable "overlay" layer first, where Apptainer will store all changes. The process to do this and run the container is as follows:
```sh
# You only need to do this once but may create multiple overlays to represent multiple isolated instances.
# This example creates a 20 GB overlay but you may change this amount.
singularity overlay create --fakeroot -S -s 20480 my_overlay.img 

# For CPU only operation
singularity run -o my_overlay.img --fakeroot docker://udxs/ispd27:v2
# For CUDA-capable NVIDIA GPUs:
singularity run -o my_overlay.img --fakeroot --nv docker://udxs/ispd27:v2
```

