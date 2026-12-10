# MEA Electrophysiology Pipeline: General Execution Guide

This guide explains how to run the modular MEA electrophysiology pipeline on laptops, workstations, Linux servers and HPC clusters.

The scientific workflow remains the same across environments. Only the container runtime, executor and computing resources change.

No modifications to the pipeline source code are required.

## Choose your setup

| Environment | Container runtime | Executor |
|---|---|---|
| macOS, Linux or Windows WSL2 workstation | Docker | Local |
| Linux server without Docker | Apptainer | Local |
| HPC cluster with Slurm | Apptainer | Slurm |
| HPC cluster with SingularityCE | SingularityCE | Local or Slurm |

SingularityCE is an alternative deployment option that requires separate validation.

## Choose your workflow

| Route | Starting input | Workflow |
|---|---|---|
| [Route 1](#route-1-run-the-complete-pipeline) | NWB | Run all scientific stages |
| [Route 2](#route-2-run-individual-stages) | NWB or previous stage bundle | Run individual stages |
| [Route 3](#route-3-maxwell-hdf5-conversion) | Maxwell HDF5 | Convert to NWB and run scientific stages |

New users should start with the synthetic preprocessing test before processing experimental data.

---

## 1. Prerequisites

| Software | Requirement |
|---|---|
| Git | Repository and submodule installation |
| Java | Java 17 or 21 |
| Nextflow | 26.04.6 |
| Docker, Apptainer or SingularityCE | Container execution |
| Slurm | Required only for Slurm execution |
| Python | Optional, for generating synthetic test data and preparing container images |

Apptainer 1.5.5 has been tested on Linux x86_64 with Slurm.

Python 3.9 and 3.12 have both been successfully used to generate the synthetic NWB fixture.

Windows users should execute commands through WSL2 with Docker integration.

### Check your environment

```bash
uname -sm
git --version

for cmd in java nextflow docker apptainer singularity sbatch python3; do
    command -v "$cmd" || echo "$cmd not available"
done

df -h .
```

On HPC systems, check available software modules before installing additional software:

```bash
module spider java
module spider nextflow
```

### SingularityCE compatibility

SingularityCE can be used as an alternative to Apptainer.

When using SingularityCE:

- Replace the `apptainer {}` configuration block with a `singularity {}` block.
- Replace `NXF_APPTAINER_CACHEDIR` with `NXF_SINGULARITY_CACHEDIR`.
- Replace `APPTAINER_CACHEDIR` with `SINGULARITY_CACHEDIR`.
- Replace `APPTAINER_TMPDIR` with `SINGULARITY_TMPDIR`.
- Use `singularity` instead of `apptainer` for container commands.
- Save the corresponding environment variables in `mea_env.sh`.
- Disable Docker and Apptainer in the execution configuration.

The equivalent SingularityCE configuration is described in Section 2.

### Computing resources

The default scientific configuration requests:

| Resource | Default per task |
|---|---|
| CPU | 2 cores |
| Memory | 8 GB |
| Runtime | 60 minutes |

These are starting defaults and may not be sufficient for experimental recordings.

Container images, intermediate data and cumulative stage bundles require substantial storage.

The five scientific container images occupied approximately 28 GB in the tested Apptainer environment.

Native Maxwell conversion requires an additional container image.

Additional storage is required for image caches, temporary extraction, input data, work directories and published results.

Use shared project or scratch storage on HPC systems.

---

## 2. Initial setup

### Step 1: Create a workspace

```bash
export MEA_ROOT="$HOME/mea_local_test"
export MEA_REPO="$MEA_ROOT/MEA-ephys-pipeline_UCD"

mkdir -p "$MEA_ROOT"
```

On HPC, replace `MEA_ROOT` with an appropriate shared project or scratch directory if home storage is limited.

Use an absolute path accessible from the required compute nodes.

### Step 2: Install Java if required

If Java is already available:

```bash
java -version
```

Prefer an existing Java module on HPC systems.

If Java is unavailable, Linux x86_64 users can install Java 21 without administrator privileges:

```bash
mkdir -p "$MEA_ROOT/tools/java21"

curl -fsSL -o "$MEA_ROOT/tools/jdk21.tar.gz" \
    "https://api.adoptium.net/v3/binary/latest/21/ga/linux/x64/jdk/hotspot/normal/eclipse"

tar -xzf "$MEA_ROOT/tools/jdk21.tar.gz" \
    -C "$MEA_ROOT/tools/java21" \
    --strip-components=1

export JAVA_HOME="$MEA_ROOT/tools/java21"
export PATH="$JAVA_HOME/bin:$PATH"

java -version
```

Use a fresh installation directory.

This installation example is specific to Linux x86_64.

### Step 3: Install Nextflow

Configure the Nextflow environment before installation:

```bash
export NXF_VER=26.04.6
export NXF_SYNTAX_PARSER=v1
export NXF_HOME="$MEA_ROOT/.nextflow-home"

mkdir -p "$NXF_HOME"
```

Setting `NXF_HOME` before installation ensures that the runtime is downloaded into the intended directory and can be reused in subsequent sessions.

If Nextflow is not already available:

```bash
mkdir -p "$MEA_ROOT/tools/bin"
cd "$MEA_ROOT/tools/bin"

curl -fsSL https://get.nextflow.io | bash

export PATH="$MEA_ROOT/tools/bin:$PATH"
```

Verify the installation:

```bash
nextflow -version
```

Use Nextflow 26.04.6 for this guide.

Initialize Nextflow on an internet-enabled machine before submitting jobs to offline compute nodes.

### Step 4: Clone the repository

```bash
cd "$MEA_ROOT"

git clone -b feature/modular-ks4 --recurse-submodules \
    https://github.com/Varda006/MEA-ephys-pipeline_UCD.git

cd "$MEA_REPO"

git rev-parse HEAD
git submodule status --recursive
```

For an existing repository:

```bash
git submodule update --init --recursive
```

Record the repository commit used for each analysis.

There is no need to install SpikeInterface, Kilosort4 or other scientific dependencies separately on the host. These are included in the pinned container images.

### Step 5: Configure your container runtime

Follow the appropriate Docker, Apptainer or SingularityCE setup below.

All scientific workflow commands use the `MEA_STAGE_CONFIG` variable.

#### Option A: Docker

Verify Docker:

```bash
docker version

docker info --format 'CPUs: {{.NCPU}} | Memory bytes: {{.MemTotal}}'
```

Docker should report both Client and Server information.

Select the existing Docker configuration:

```bash
export MEA_STAGE_CONFIG="$MEA_REPO/pipeline/nextflow_stage_docker.config"
```

Docker retrieves the required pinned container images as needed.

Follow the applicable Docker licensing requirements for your organization.

##### Apple Silicon users

If Docker Desktop is installed but the executable is unavailable:

```bash
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
```

The scientific containers target Linux AMD64.

Verify emulation:

```bash
docker run --rm --platform linux/amd64 alpine uname -m
```

Expected output:

```text
x86_64
```

Configure the default platform:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
```

AMD64 emulation may increase processing time.

Use CPU execution on macOS.

##### Docker CUDA execution

CUDA execution requires a compatible NVIDIA GPU, drivers and NVIDIA container runtime.

For GPU execution, configure the PyTorch allocator:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

The variable must also be passed into the container.

When using Docker, a user-created configuration outside the repository can extend the existing Docker configuration:

```groovy
includeConfig "${System.getenv('MEA_REPO')}/pipeline/nextflow_stage_docker.config"

docker.envWhitelist = [
    'CO_CPUS',
    'N_JOBS_EXT',
    'OMP_NUM_THREADS',
    'OPENBLAS_NUM_THREADS',
    'MKL_NUM_THREADS',
    'NUMBA_NUM_THREADS',
    'PYTORCH_CUDA_ALLOC_CONF'
]
```

Set `MEA_STAGE_CONFIG` to the absolute path of this configuration file.

Docker CUDA execution requires separate validation.

#### Option B: Apptainer

Apptainer is commonly used on Linux servers and HPC systems where Docker is unavailable.

```bash
apptainer --version

export NXF_APPTAINER_CACHEDIR="$MEA_ROOT/containers"
export APPTAINER_CACHEDIR="$MEA_ROOT/containers/.cache"

mkdir -p "$NXF_APPTAINER_CACHEDIR"
mkdir -p "$APPTAINER_CACHEDIR"
```

The container directory must be accessible from all compute nodes.

Use local temporary storage for container image extraction when permitted:

```bash
export APPTAINER_TMPDIR="$(mktemp -d "${TMPDIR:-/tmp}/mea-apptainer.XXXXXX")"

df -h "$APPTAINER_TMPDIR" "$NXF_APPTAINER_CACHEDIR"
```

Building containers on network storage may be substantially slower than using local temporary storage.

Check available disk space before pulling images.

Temporary directories are specific to the machine and session where they are created.

Create a new temporary directory when preparing images on another machine.

##### Prepare container images

The pinned scientific container images are defined in:

```text
pipeline/container_images.json
```

| Container | Purpose |
|---|---|
| Base | Preprocessing and supporting processes |
| Kilosort4 | Spike sorting |
| Analysis | Downstream analysis |
| NWB | NWB-related processes |
| Export verifier | Final export verification |

If compute nodes have internet access, Nextflow can retrieve images automatically.

If compute nodes do not have internet access, prepare the images on a permitted internet-enabled login, transfer or build node before submitting jobs.

From the repository root:

```bash
python3 -c 'import json,sys; print("\n".join(json.load(open(sys.argv[1])).values()))' \
    "$MEA_REPO/pipeline/container_images.json" \
    > "$MEA_ROOT/scientific-images.txt"
```

For users running native Maxwell HDF5 conversion, include the additional pinned converter worker image:

```bash
python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["pinned_reference"])' \
    "$MEA_REPO/pipeline/components/maxwell-native/image.json" \
    >> "$MEA_ROOT/scientific-images.txt"
```

The native Maxwell worker image is maintained separately from the scientific stage images.

Pull the required images:

```bash
while IFS= read -r ref; do
    name="$(printf '%s' "$ref" | sed 's#[:/]#-#g').img"
    image="$NXF_APPTAINER_CACHEDIR/$name"

    if [ -s "$image" ]; then
        apptainer inspect "$image" >/dev/null || {
            echo "Invalid cached image: $image"
            break
        }
    else
        apptainer pull --disable-cache "$image" "docker://$ref" || break
    fi
done < "$MEA_ROOT/scientific-images.txt"
```

Verify that every required image was downloaded successfully.

The `--disable-cache` option prevents Apptainer from retaining additional cached copies during manual image preparation.

The completed container images remain available for subsequent Nextflow runs.

The naming convention above was used with Nextflow 26.04.6.

If Nextflow requests a different cache filename, inspect its log before proceeding.

This is a one-time preparation step. Images can be reused for subsequent runs.

##### Prepare the conversion plugin for offline execution

Users running native Maxwell conversion on clusters without internet access from compute nodes must also prepare the required Nextflow plugin.

On an internet-enabled node, using the same `NXF_HOME` and Nextflow version:

```bash
NXF_OFFLINE=false nextflow plugin install nf-k8s@1.5.4
```

The plugin is required by the native conversion configuration, including when conversion uses the local executor.

Complete this step before enabling offline execution.

##### Create an Apptainer execution configuration

Create a user-specific configuration file outside the repository.

For a standalone Linux server:

```bash
export MEA_EXECUTOR=local
```

For an HPC cluster with Slurm:

```bash
export MEA_EXECUTOR=slurm
```

For CUDA execution:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

This setting helps reduce GPU memory fragmentation during Kilosort4 execution.

Create the configuration:

```bash
export MEA_STAGE_CONFIG="$MEA_ROOT/mea_hpc.config"

cat > "$MEA_STAGE_CONFIG" <<'GROOVY'
includeConfig "${System.getenv('MEA_REPO')}/pipeline/nextflow_stage_docker.config"

def e = { String k, String d = null ->
    System.getenv(k) ?: d
}

def ex = e('MEA_EXECUTOR', 'local')

params.executor = ex

docker.enabled = false

apptainer {
    enabled = true
    autoMounts = true
    pullTimeout = '3 h'
    cacheDir = e('NXF_APPTAINER_CACHEDIR')
    runOptions = "--no-home --env HOME=/tmp,MPLBACKEND=Agg"
    envWhitelist = [
        'CO_CPUS',
        'N_JOBS_EXT',
        'OMP_NUM_THREADS',
        'OPENBLAS_NUM_THREADS',
        'MKL_NUM_THREADS',
        'NUMBA_NUM_THREADS',
        'PYTORCH_CUDA_ALLOC_CONF'
    ]
}

process {
    executor = ex

    containerOptions = {
        (task.process.endsWith('spikesort_kilosort4') &&
         task_settings.torch_device == 'cuda') ? '--nv' : ''
    }

    if (ex == 'slurm') {
        queue = {
            (task.process.endsWith('spikesort_kilosort4') &&
             task_settings.torch_device == 'cuda' &&
             e('MEA_GPU_PARTITION')) ?
             e('MEA_GPU_PARTITION') :
             e('MEA_CPU_PARTITION')
        }

        clusterOptions = {
            def options = []

            if (e('MEA_SLURM_ACCOUNT')) {
                options << "--account=${e('MEA_SLURM_ACCOUNT')}"
            }

            if (task.process.endsWith('spikesort_kilosort4') &&
                task_settings.torch_device == 'cuda') {
                options << "--gres=${e('MEA_GPU_GRES','gpu:1')}"
            }

            options.join(' ')
        }
    }
}

trace {
    fields = 'task_id,hash,name,status,exit,submit,start,complete,duration,realtime,cpus,memory,time,%cpu,peak_rss,rchar,wchar,native_id'
}
GROOVY
```

This configuration:

- Reuses the existing scientific process configuration.
- Replaces Docker with Apptainer.
- Removes Docker-specific container options.
- Supports local or Slurm execution.
- Configures GPU access for CUDA Kilosort4.
- Passes the PyTorch CUDA allocator configuration into the container.
- Supports detailed execution tracing.
- Preserves scientific algorithms and validation checks.

Kilosort4 CUDA execution has been validated using Apptainer with Slurm.

GPU allocation flags may need adjustment according to the site's scheduler configuration.

Do not use this overlay for native Maxwell conversion, which has its own deployment interface described in Route 3.

#### Option C: SingularityCE adaptation

If your computing facility provides SingularityCE instead of Apptainer, configure the equivalent cache directories:

```bash
singularity --version

export NXF_SINGULARITY_CACHEDIR="$MEA_ROOT/containers"
export SINGULARITY_CACHEDIR="$MEA_ROOT/containers/.cache"

mkdir -p "$NXF_SINGULARITY_CACHEDIR"
mkdir -p "$SINGULARITY_CACHEDIR"

export SINGULARITY_TMPDIR="$(mktemp -d "${TMPDIR:-/tmp}/mea-singularity.XXXXXX")"
```

Use the Apptainer configuration above as a starting point.

Replace its `docker.enabled` setting and `apptainer` block with:

```groovy
docker.enabled = false
apptainer.enabled = false

singularity {
    enabled = true
    autoMounts = true
    pullTimeout = '3 h'
    cacheDir = e('NXF_SINGULARITY_CACHEDIR')
    runOptions = "--no-home --env HOME=/tmp,MPLBACKEND=Agg"
    envWhitelist = [
        'CO_CPUS',
        'N_JOBS_EXT',
        'OMP_NUM_THREADS',
        'OPENBLAS_NUM_THREADS',
        'MKL_NUM_THREADS',
        'NUMBA_NUM_THREADS',
        'PYTORCH_CUDA_ALLOC_CONF'
    ]
}
```

Keep the process executor, resource configuration and trace settings unchanged.

For manual image preparation, replace Apptainer commands and cache variables with their SingularityCE equivalents.

Confirm that your SingularityCE version supports the selected image preparation options.

Verify Nextflow's expected cache filenames before running on offline compute nodes.

SingularityCE execution has not yet been validated in this guide.

### Step 6: Configure Slurm if applicable

Skip this step for local execution.

Set your own cluster account and partition names:

```bash
export MEA_EXECUTOR=slurm

export MEA_SLURM_ACCOUNT="YOUR_ACCOUNT"
export MEA_CPU_PARTITION="YOUR_CPU_PARTITION"
```

For CUDA execution, configure the appropriate GPU partition and resource request:

```bash
export MEA_GPU_PARTITION="YOUR_GPU_PARTITION"
export MEA_GPU_GRES="gpu:1"

export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

Replace these example values with the settings provided by your computing facility.

The available GPU models and GPU request syntax depend on the computing facility.

Request a GPU with sufficient memory for the recording being processed.

GPU settings are not required for CPU execution.

If your site does not require an explicit account or partition, omit the corresponding environment variables and submission options.

If compute nodes do not have internet access, and Nextflow, required plugins and container images have already been prepared:

```bash
export NXF_OFFLINE=true
```

### Step 7: Save your environment

To avoid repeating the setup in each terminal, create a reusable environment file.

Run the following in Bash after completing the applicable setup steps:

```bash
{
    printf 'export MEA_ROOT=%q\n' "$MEA_ROOT"
    printf 'export MEA_REPO=%q\n' "$MEA_REPO"
    printf 'export MEA_STAGE_CONFIG=%q\n' "$MEA_STAGE_CONFIG"
    printf 'export PATH=%q\n' "$PATH"

    for key in JAVA_HOME NXF_VER NXF_HOME NXF_SYNTAX_PARSER \
        DOCKER_DEFAULT_PLATFORM MEA_EXECUTOR \
        NXF_APPTAINER_CACHEDIR APPTAINER_CACHEDIR \
        NXF_SINGULARITY_CACHEDIR SINGULARITY_CACHEDIR \
        MEA_SLURM_ACCOUNT MEA_CPU_PARTITION \
        MEA_GPU_PARTITION MEA_GPU_GRES NXF_OFFLINE \
        PYTORCH_CUDA_ALLOC_CONF; do

        if [[ -n "${!key:-}" ]]; then
            printf 'export %s=%q\n' "$key" "${!key}"
        fi
    done
} > "$MEA_ROOT/mea_env.sh"
```

In future sessions:

```bash
source "$MEA_ROOT/mea_env.sh"
cd "$MEA_REPO"
```

Use the actual absolute path to `mea_env.sh` if `MEA_ROOT` is not yet defined.

For example:

```bash
source /absolute/path/to/mea_local_test/mea_env.sh
```

If Java is provided through a software module, include the corresponding module load command in your environment file.

Temporary image preparation directories are intentionally not saved in this environment file because they may not exist on other compute nodes.

If GPU allocation settings or environment variables change, update the environment file before submitting additional workflows.

### Step 8: Submit workflows through Slurm

Skip this step for local execution.

If your computing facility permits job submission from compute nodes, run the Nextflow controller inside a small Slurm job rather than running a lengthy workflow directly on the login node.

Create a reusable launcher:

```bash
{
    printf '#!/usr/bin/env bash\n'
    printf 'set -e\n'
    printf 'source %q\n' "$MEA_ROOT/mea_env.sh"

    cat <<'BASH'

cd "$MEA_REPO"

PROJECT_DIR="${PROJECT_DIR:-$MEA_ROOT}"
mkdir -p "$PROJECT_DIR"

exec nextflow -log "$PROJECT_DIR/nextflow.log" "$@"
BASH

} > "$MEA_ROOT/launch_scientific.sh"
```

The launcher stores the absolute path to the environment file when it is created.

This allows the launcher to initialize the environment even when `MEA_ROOT` is not already defined at submission time.

Nextflow logs are written to the selected project directory rather than the repository directory.

For the synthetic test:

```bash
export PROJECT_DIR="$MEA_ROOT"
```

For experimental workflows, export the appropriate `PROJECT_DIR` before submission.

Use separate project directories or unique log filenames when running multiple workflows concurrently.

For Slurm execution, replace the initial `nextflow` in any scientific workflow command below with:

```bash
sbatch \
    --cpus-per-task=2 \
    --mem=8G \
    --time=4-00:00:00 \
    --account="$MEA_SLURM_ACCOUNT" \
    --partition="$MEA_CPU_PARTITION" \
    --output="$PROJECT_DIR/nextflow-%j.log" \
    "$MEA_ROOT/launch_scientific.sh"
```

Keep the remaining Nextflow arguments unchanged.

The controller runtime shown above is illustrative.

Choose a runtime permitted by your computing facility and appropriate for the complete workflow.

The controller runtime must accommodate individual task runtimes, multiple scientific stages and scheduler waiting times.

Omit account or partition submission options if they are not required by your computing facility.

The controller submits individual scientific processes as separate Slurm jobs.

Use `-ansi-log false` after the Nextflow `run` command for readable batch logs.

Monitor submitted jobs:

```bash
squeue -u "$USER"
```

A successfully submitted Slurm job does not indicate that the pipeline has completed.

---

## 3. Validated preprocessing test

This optional test verifies the installation using a small synthetic NWB recording.

It has passed in both Docker and Apptainer with Slurm environments.

### Step 1: Create a Python environment

From the repository root:

```bash
cd "$MEA_REPO"

python3 -m venv "$MEA_ROOT/venv"

source "$MEA_ROOT/venv/bin/activate"

python -m pip install numpy pynwb
```

This environment is only needed for generating the synthetic NWB recording and optional HDF5 inspection.

Python 3.9 with NumPy 2.0.2 and PyNWB 3.1.3 was successfully tested on Linux HPC.

The PyNWB installation also provides h5py for inspecting Maxwell HDF5 files.

### Step 2: Generate synthetic data

```bash
mkdir -p "$MEA_ROOT/data"

python tests/create_identity_nwb.py \
    "$MEA_ROOT/data/identity.nwb"
```

Expected output:

```text
VALIDATED_IDENTITY_FIXTURE .../identity.nwb (131251, 16)
```

| Parameter | Value |
|---|---|
| Channels | 16 |
| Sampling frequency | 10,000 Hz |
| Samples per channel | 131,251 |
| Duration | 13.13 seconds |
| Observed file size | Approximately 961 KB |

This recording is intended for workflow validation, not realistic spike sorting validation.

If the output file already exists, reuse it or choose a fresh test directory.

### Step 3: Configure test resources

```bash
cat > "$MEA_ROOT/resources.json" <<'EOF'
{
  "process_resources": {
    "job_dispatch": {
      "cpus": 1,
      "memory": "3 GB"
    },
    "preprocessing": {
      "cpus": 1,
      "memory": "3 GB"
    },
    "bundle_stage": {
      "cpus": 1,
      "memory": "3 GB"
    }
  }
}
EOF
```

These resource requests are intended for the small synthetic fixture.

### Step 4: Run preprocessing

Set the project directory:

```bash
export PROJECT_DIR="$MEA_ROOT"
```

For local execution:

```bash
nextflow -log "$PROJECT_DIR/nextflow.log" \
    -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    -params-file "$MEA_ROOT/resources.json" \
    --stage preprocessing \
    --unit_id local_test \
    --ecephys_path "$MEA_ROOT/data" \
    --results_path "$MEA_ROOT/results" \
    --preprocessing_args="--motion skip --denoising cmr --min-duration-for-preprocessing 5 --no-remove-bad-channels --no-remove-out-channels" \
    --n_jobs 1 \
    -work-dir "$MEA_ROOT/work"
```

For Slurm execution:

```bash
sbatch \
    --cpus-per-task=2 \
    --mem=8G \
    --time=02:00:00 \
    --account="$MEA_SLURM_ACCOUNT" \
    --partition="$MEA_CPU_PARTITION" \
    --output="$MEA_ROOT/nextflow-%j.log" \
    "$MEA_ROOT/launch_scientific.sh" \
    -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    -ansi-log false \
    -params-file "$MEA_ROOT/resources.json" \
    --stage preprocessing \
    --unit_id local_test \
    --ecephys_path "$MEA_ROOT/data" \
    --results_path "$MEA_ROOT/results" \
    --preprocessing_args="--motion skip --denoising cmr --min-duration-for-preprocessing 5 --no-remove-bad-channels --no-remove-out-channels" \
    --n_jobs 1 \
    -work-dir "$MEA_ROOT/work"
```

Adjust the controller submission time if necessary.

For this synthetic test only:

- Motion correction is disabled.
- Common median referencing is selected.
- Minimum duration is reduced to 5 seconds.
- Bad channel and outside channel removal are disabled.

Do not automatically apply these settings to experimental recordings.

### Step 5: Verify successful execution

The following processes should complete:

```text
MEA_PREPROCESSING:job_dispatch
MEA_PREPROCESSING:PACK_DISPATCH
MEA_PREPROCESSING:preprocessing
MEA_PREPROCESSING:PACK_PREPARED

Verified preprocessing unit local_test
```

Check the published bundle:

```bash
ls -lh "$MEA_ROOT/results/preprocessing/bundles/local_test.prepared/"
```

Expected structure:

```text
local_test.prepared/
├── bundle.json
└── data/
```

Preserve the complete bundle directory.

The published bundle, rather than an intermediate work directory, should be used as input to subsequent independent stages.

---

## 4. Prepare experimental data

Create a separate project for experimental recordings.

```bash
export PROJECT_DIR="$MEA_ROOT/experiments/recording_01"
export UNIT_ID="recording_01"

mkdir -p "$PROJECT_DIR/data" \
    "$PROJECT_DIR/results" \
    "$PROJECT_DIR/work"
```

Copy your recording:

```bash
cp /absolute/path/to/your_recording.nwb "$PROJECT_DIR/data/"
```

Replace the example path with the actual recording location.

For sessions with companion files, preserve the complete input session.

Use a distinct unit ID for each independent recording session.

Expected project structure:

```text
recording_01/
├── data/
│   └── your_recording.nwb
├── results/
└── work/
```

Configure appropriate resources using Section 5 before running experimental data.

The following scientific commands are shared across execution environments.

For Slurm, use the submission method in Section 2.

For local execution, add the global `-log` option to write Nextflow logs into the project directory:

```bash
nextflow -log "$PROJECT_DIR/nextflow.log" \
    -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf
```

Include the remaining scientific workflow arguments from the appropriate route below.

The Slurm launcher already configures the project-specific log location.

---

## Route 1: Run the complete pipeline

**Input:** NWB recording session

```text
NWB
  ↓
Preprocessing
  ↓
Kilosort4 spike sorting
  ↓
Analysis
  ↓
Reporting
  ↓
Final NWB export
```

Run:

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage all \
    --unit_id "$UNIT_ID" \
    --ecephys_path "$PROJECT_DIR/data" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

For experimental resource settings, add:

```text
-params-file /absolute/path/to/resources.json
```

This executes all five scientific stages, verifying intermediate bundles before subsequent stages.

Review the example no-motion Kilosort4 settings according to your experimental requirements.

### CUDA execution

For CUDA execution on a supported NVIDIA system:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

Replace:

```text
--torch_device cpu
```

With:

```text
--torch_device cuda
```

Ensure the CUDA allocator variable is saved in `mea_env.sh` and included in the container environment configuration.

CUDA execution requires appropriate container GPU access and computing resources.

For Slurm execution, configure the appropriate GPU partition and GPU resource request.

### Verification between scientific stages

Each downstream scientific stage verifies its required input bundle before starting scientific processing.

For example:

```text
MEA_KILOSORT4:VERIFY_PREPARED
```

This process verifies the prepared bundle before Kilosort4 spike sorting begins.

A verification process running before scientific processing is expected pipeline behavior.

Preprocessing begins from an NWB recording rather than an existing prepared scientific bundle.

### Final output

```text
results/export/bundles/<UNIT_ID>.exported/
```

---

## Route 2: Run individual stages

Individual execution allows users to inspect intermediate results, manage resources independently and run only the required stages.

Wait for each required stage to complete before starting the next stage.

Include the appropriate `-params-file` resource configuration for experimental recordings.

Each downstream stage verifies its required input bundle before beginning scientific processing.

### Stage 1: Preprocessing

Performs recording identification, filtering, denoising and prepared recording verification.

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage preprocessing \
    --unit_id "$UNIT_ID" \
    --ecephys_path "$PROJECT_DIR/data" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
results/preprocessing/bundles/<UNIT_ID>.prepared/
```

### Stage 2: Kilosort4 spike sorting

Performs spike detection and sorting using Kilosort4.

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage sorting \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/preprocessing/bundles/$UNIT_ID.prepared" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

For supported NVIDIA GPU execution:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

Replace `--torch_device cpu` with `--torch_device cuda`.

Ensure the variable is passed into the container through the execution configuration.

The stage first verifies the prepared input bundle using:

```text
MEA_KILOSORT4:VERIFY_PREPARED
```

The Kilosort4 scientific process begins after successful verification.

Output:

```text
results/sorting/bundles/<UNIT_ID>.sorted/
```

### Stage 3: Analysis

Performs:

- Postprocessing
- Quality metrics calculation
- Automated curation
- Visualization
- Results collection

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage analysis \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/sorting/bundles/$UNIT_ID.sorted" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
results/analysis/bundles/<UNIT_ID>.analyzed/
```

### Stage 4: Reporting

Performs:

- Report generation
- Burst detection

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage reporting \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/analysis/bundles/$UNIT_ID.analyzed" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
results/reporting/bundles/<UNIT_ID>.reported/
```

### Stage 5: Final NWB export

Generates the raw/LFP and units NWB outputs.

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage export \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/reporting/bundles/$UNIT_ID.reported" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
results/export/bundles/<UNIT_ID>.exported/
```

Within the final bundle:

```text
data/ecephys_session/
data/derived-nwb/
```

Original NWB recordings and derived NWB outputs are retained separately.

### Quick reference

| Stage | Input | Output |
|---|---|---|
| Preprocessing | NWB session | `.prepared` |
| Sorting | Prepared bundle | `.sorted` |
| Analysis | Sorted bundle | `.analyzed` |
| Reporting | Analyzed bundle | `.reported` |
| Export | Reported bundle | `.exported` |

Keep the unit ID consistent and preserve complete bundle directories.

For advanced settings and multiple recordings, refer to [Scientific stages](docs/SCIENTIFIC_STAGES.md).

---

## Route 3: Maxwell HDF5 conversion

**Input:** Raw Maxwell HDF5 recording

The converter supports MaxOne and MaxTwo recordings.

```text
Raw Maxwell HDF5
  ↓
NWB conversion
  ↓
Verified converted recording
  ↓
Preprocessing
  ↓
Kilosort4 spike sorting
  ↓
Analysis
  ↓
Reporting
  ↓
Final NWB export
```

Conversion requires Nextflow 26.04.6 and uses a separate deployment configuration, pinned container image and native resource policy.

Native Maxwell conversion can be executed using Docker or Apptainer.

Apptainer conversion has been validated using the local executor inside a Slurm allocation.

Unlike the scientific workflow, the validated Apptainer conversion setup runs its processes within a single allocated compute job.

For NERSC execution, refer to [README_NERSC.md](README_NERSC.md).

### Step 1: Prepare your project

```bash
export PROJECT_DIR="$MEA_ROOT/experiments/maxwell_01"
export UNIT_ID="recording_01"
export CONVERSION_RUN_ID="recording_01"
export CONVERSION_DIR="$PROJECT_DIR/conversion"

mkdir -p "$PROJECT_DIR/data" \
    "$PROJECT_DIR/results" \
    "$CONVERSION_DIR/config" \
    "$CONVERSION_DIR/results"

cp /absolute/path/to/data.raw.h5 "$PROJECT_DIR/data/"
```

Expected project structure:

```text
maxwell_01/
├── data/
│   └── data.raw.h5
├── conversion/
│   ├── config/
│   └── results/
├── results/
└── work/
```

Conversion and scientific workflow outputs are kept separate.

### Step 2: Prepare conversion configuration files

The conversion interface uses three JSON files:

| File | Purpose |
|---|---|
| recordings.json | Raw recording locations, formats and well selection |
| unit-bindings.json | Recording or well selection and unit identifiers |
| conversion.json | Conversion settings and output locations |

Create the files inside:

```text
$CONVERSION_DIR/config/
```

Replace example paths with actual absolute paths.

Shell variables are not automatically expanded inside JSON files.

#### recordings.json

Choose the appropriate recording format.

##### MaxOne example

```json
[
  {
    "input_uri": "file:///absolute/path/to/maxwell_01/data/data.raw.h5",
    "data_format": "maxone"
  }
]
```

##### MaxTwo example

For MaxTwo recordings, provide the available well inventory and select the wells to convert.

```json
[
  {
    "input_uri": "file:///absolute/path/to/maxwell_01/data/data.raw.h5",
    "data_format": "maxtwo",
    "wells": [
      "well000",
      "well001",
      "well002",
      "well003",
      "well004",
      "well005"
    ],
    "well_filter": [
      "well002"
    ]
  }
]
```

The `wells` field describes the available well inventory.

The `well_filter` field identifies the wells selected for conversion.

Replace these example well names with the actual well inventory of your recording.

Every selected well must exist in the available well inventory.

##### Inspect the available wells

Activate the Python environment from Section 3 if needed:

```bash
source "$MEA_ROOT/venv/bin/activate"
```

Inspect the Maxwell HDF5 file:

```bash
python3 -c 'import h5py,sys; print(list(h5py.File(sys.argv[1])["wells"]))' \
    "$PROJECT_DIR/data/data.raw.h5"
```

This command requires h5py, which is installed as a dependency of PyNWB.

If the file does not contain the expected `wells` group, inspect its HDF5 structure and confirm the recording format before continuing.

#### unit-bindings.json

Every selected recording or well requires a corresponding unit binding.

##### MaxOne example

```json
[
  {
    "input_uri": "file:///absolute/path/to/maxwell_01/data/data.raw.h5",
    "unit_name": "recording",
    "metadata": {
      "unit_id": "recording_01"
    }
  }
]
```

For MaxOne, use `recording` as the unit name.

##### MaxTwo example

```json
[
  {
    "input_uri": "file:///absolute/path/to/maxwell_01/data/data.raw.h5",
    "unit_name": "well002",
    "metadata": {
      "unit_id": "recording_01_well002"
    }
  }
]
```

For MaxTwo, use the selected well name.

Every well in `well_filter` must have a matching entry in `unit-bindings.json`.

Each selected well must have a unique unit ID.

The input URI must match exactly between `recordings.json` and `unit-bindings.json`.

For multiple selected wells, provide one binding per well.

#### conversion.json

```json
{
  "recordings_file": "/absolute/path/to/maxwell_01/conversion/config/recordings.json",
  "unit_bindings_file": "/absolute/path/to/maxwell_01/conversion/config/unit-bindings.json",
  "settings": {},
  "output_uri": "/absolute/path/to/maxwell_01/conversion/results",
  "run_id": "recording_01",
  "step_id": "convert"
}
```

An empty `settings` object preserves the converter defaults.

The output directory must already exist.

The `run_id` identifies the conversion run.

Individual converted unit IDs are defined in `unit-bindings.json`.

For multiple wells, the conversion run ID and individual unit IDs do not need to be identical.

Set `CONVERSION_RUN_ID` to match the `run_id` in this configuration file.

For complete input definitions, multiple recordings, MaxTwo well selection and advanced settings, refer to:

- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Converter source](docs/CONVERTER_SOURCE.md)

### Step 3: Run Maxwell conversion

Choose either the Docker or Apptainer execution option.

Do not use the scientific stage execution configuration for native conversion.

#### Option A: Docker conversion

From the repository root:

```bash
cd "$MEA_REPO"

nextflow -log "$CONVERSION_DIR/nextflow.log" \
    -C pipeline/nextflow_conversion.config \
    run pipeline/main_conversion.nf \
    -lib pipeline/components/maxwell-native/lib \
    -profile docker \
    -params-file "$CONVERSION_DIR/config/conversion.json" \
    -work-dir "$CONVERSION_DIR/work"
```

#### Option B: Apptainer conversion

Ensure the pinned native Maxwell worker image has been prepared as described in Section 2.

For clusters with offline compute nodes, install the required Nextflow plugin on an internet-enabled node:

```bash
NXF_OFFLINE=false nextflow plugin install nf-k8s@1.5.4
```

Use the same `NXF_HOME` and Nextflow version that will be used for execution.

Create a separate conversion configuration outside the repository:

```bash
export MEA_CONVERSION_CONFIG="$MEA_ROOT/conversion_apptainer.config"

cat > "$MEA_CONVERSION_CONFIG" <<'GROOVY'
includeConfig "${System.getenv('MEA_REPO')}/pipeline/nextflow_conversion.config"

process.executor = 'local'

docker.enabled = false

apptainer {
    enabled = true
    autoMounts = true
    cacheDir = System.getenv('NXF_APPTAINER_CACHEDIR')
    envWhitelist = ["AWS_EC2_METADATA_DISABLED"]
}
GROOVY
```

Configure the environment:

```bash
export AWS_EC2_METADATA_DISABLED=true
```

If compute nodes do not have internet access, ensure all required images and plugins are available, then set:

```bash
export NXF_OFFLINE=true
```

##### Running conversion on a standalone Linux server

From the conversion directory:

```bash
cd "$CONVERSION_DIR"

nextflow -log "$CONVERSION_DIR/nextflow.log" \
    -C "$MEA_CONVERSION_CONFIG" \
    run "$MEA_REPO/pipeline/main_conversion.nf" \
    -lib "$MEA_REPO/pipeline/components/maxwell-native/lib" \
    -params-file "$CONVERSION_DIR/config/conversion.json" \
    -work-dir "$CONVERSION_DIR/work"
```

Do not include `-profile docker` when using the Apptainer conversion configuration.

##### Running conversion on a Slurm cluster

Run conversion inside a single allocated compute job using the local executor.

The following resources were used in the Apptainer validation:

| Resource | Example |
|---|---|
| CPUs | 16 |
| Memory | 96 GB |
| Executor | Local |
| Container runtime | Apptainer |

These are example allocations, not minimum resource requirements.

Use your computing facility's supported interactive or batch submission method.

For example, request an interactive allocation:

```bash
salloc \
    --cpus-per-task=16 \
    --mem=96G \
    --time=06:00:00 \
    --account="$MEA_SLURM_ACCOUNT" \
    --partition="$MEA_CPU_PARTITION"
```

Depending on the computing facility, an additional command may be required to enter the allocated compute node:

```bash
srun --pty bash
```

Confirm that you are on the allocated compute node before starting conversion.

Restore the environment if necessary:

```bash
source "$MEA_ROOT/mea_env.sh"

export AWS_EC2_METADATA_DISABLED=true
export MEA_CONVERSION_CONFIG="$MEA_ROOT/conversion_apptainer.config"
```

Ensure `PROJECT_DIR` and `CONVERSION_DIR` refer to the prepared conversion project.

Run the same Apptainer conversion command shown above.

The native conversion workflow uses its own local process executor within the allocation. It does not use the scientific stage Slurm overlay.

Adjust the allocation according to the native conversion resource requirements and computing facility limits.

### Step 4: Verify conversion output

The workflow performs recording discovery, preparation, conversion, artifact publication and verification.

Successful conversion emits:

```text
LOCAL_UNIT
NATIVE_ARTIFACTS
BRIDGE_COMPLETION
```

Converted units are published under:

```text
conversion/results/bridge/<RUN_ID>/convert/units/<UNIT_ID>/
```

A completed conversion also produces:

```text
conversion/results/bridge/<RUN_ID>/convert/units.json
```

Inspect the converted units:

```bash
ls -lh \
    "$CONVERSION_DIR/results/bridge/$CONVERSION_RUN_ID/convert/units/"
```

Inspect the generated unit list:

```bash
cat \
    "$CONVERSION_DIR/results/bridge/$CONVERSION_RUN_ID/convert/units.json"
```

Preserve the NWB files, companion files, validation information and conversion provenance together.

Successful conversion includes verification of the converted publication.

Review any NWB validation findings before downstream scientific analysis.

### Step 5: Continue with scientific processing

Use the generated `units.json` file to preserve unit metadata and conversion provenance.

Return to the repository root:

```bash
cd "$MEA_REPO"
```

Run preprocessing:

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage preprocessing \
    --units_file "$CONVERSION_DIR/results/bridge/$CONVERSION_RUN_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Include appropriate scientific resource settings.

For Slurm execution, use the scientific workflow launcher described in Section 2.

Continue with the remaining scientific stages using Route 2.

For multiple converted wells, use the individual unit IDs generated during conversion when running later stages independently.

### Run all scientific stages after conversion

Alternatively:

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage all \
    --units_file "$CONVERSION_DIR/results/bridge/$CONVERSION_RUN_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

For CUDA execution:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

Replace `--torch_device cpu` with `--torch_device cuda` and configure the required GPU resources.

For conversion and scientific stages in a single Nextflow graph, refer to [Full workflow](docs/FULL_WORKFLOW.md).

The combined raw-to-final-export workflow requires separate end-to-end validation.

Use the current converter library path:

```text
pipeline/components/maxwell-native/lib
```

---

## 5. Configure computing resources

Computing resources can be adjusted without modifying the pipeline source code.

Create a `resources.json` file outside the repository.

Example experimental resource configuration:

```json
{
  "process_resources": {
    "job_dispatch": {
      "cpus": 2,
      "memory": "8 GB"
    },
    "preprocessing": {
      "cpus": 4,
      "memory": "16 GB"
    },
    "spikesort_kilosort4": {
      "cpus": 4,
      "memory": "16 GB"
    },
    "bundle_stage": {
      "cpus": 16,
      "memory": "96 GB",
      "time": "24 h"
    },
    "verify_stage": {
      "cpus": 16,
      "memory": "96 GB",
      "time": "24 h"
    }
  }
}
```

These values are illustrative and are not validated production resource recommendations.

Packaging and verification of large experimental recordings may require substantial computing resources and extended runtime limits.

The `bundle_stage` and `verify_stage` settings above are example HPC allocations, not minimum resource requirements.

The default runtime limit may be insufficient for large recording bundles.

A task may be terminated by the scheduler if it exceeds its allocated runtime.

Adjust CPU, memory and runtime requests according to recording duration, channel count, available resources and computing facility limits.

For local machines, reduce allocations to match the available CPU and memory resources.

For the synthetic test, use the smaller resource configuration described in Section 3.

Add the following argument to your Nextflow command:

```text
-params-file /absolute/path/to/resources.json
```

### Deployment and scientific parameters

| Option | Purpose |
|---|---|
| `-params-file` | Nextflow deployment and resource settings |
| `--params_file` | Scientific capsule parameters |

These options serve different purposes and should not be used interchangeably.

### CPU utilization

The default scientific configuration uses:

```text
params.n_jobs = 2
```

For local execution, adjust `--n_jobs` according to the allocated computing resources.

For example:

```text
--n_jobs 4
```

Ensure the selected worker count does not exceed the allocated resources.

For Slurm execution, configure both the Nextflow process executor and `params.executor` as `slurm`.

The pipeline also uses the allocated task CPUs to configure worker and thread settings, including `CO_CPUS`.

Packaging and verification can parallelize independent recording fingerprints.

However, some individual operations remain single-threaded.

Allocating additional CPUs does not guarantee proportional performance improvement.

### GPU resources

Kilosort4 supports CPU and CUDA execution.

For CUDA execution, configure:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

This environment variable helps reduce fragmentation in the PyTorch CUDA memory allocator.

It does not increase the physical memory available on the GPU.

On Slurm, GPU resources are selected through:

```bash
export MEA_GPU_PARTITION="YOUR_GPU_PARTITION"
export MEA_GPU_GRES="gpu:1"
```

Request an appropriate GPU model according to the recording size and computing facility's GPU request syntax.

Ensure the GPU allocator variable is included in the saved environment file and container environment configuration.

### Storage requirements

Allow sufficient storage for:

- Container images and download caches
- Temporary container image extraction
- Original input recordings
- Preprocessing and intermediate data
- Portable stage bundles
- Final NWB exports

Intermediate stage bundles retain dependencies from previous stages.

Total storage requirements may therefore be several times the original recording size.

On HPC systems, ensure that work directories, input recordings, container images and output directories are accessible from compute nodes.

Check both available disk space and user or project storage quotas.

For more configuration options, refer to [Process settings](docs/MODULAR_PROCESSES.md).

---

## 6. Troubleshooting

### Java or Nextflow not found

Source your saved environment file:

```bash
source "$MEA_ROOT/mea_env.sh"
```

If `MEA_ROOT` is not defined, use the absolute path to the environment file.

Verify:

```bash
java -version
nextflow -version
```

If using software modules, load the appropriate modules.

### Docker command not found

On macOS:

```bash
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
```

### Docker daemon not running

Confirm that Docker Desktop or Docker Engine is running.

```bash
docker version
```

Both Client and Server information should be available.

### Container architecture mismatch

For Apple Silicon:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
```

Verify emulation:

```bash
docker run --rm --platform linux/amd64 alpine uname -m
```

### Container pull fails on HPC

Some computing facilities do not allow internet access from compute nodes.

Prepare all required container images and input recordings on a permitted internet-enabled node before submitting the workflow.

Ensure that the container cache is accessible from compute nodes.

For Apptainer:

```bash
echo "$NXF_APPTAINER_CACHEDIR"
ls -lh "$NXF_APPTAINER_CACHEDIR"
```

For SingularityCE, check `NXF_SINGULARITY_CACHEDIR`.

If container preparation fails because of insufficient temporary storage, select a permitted local temporary directory with adequate space.

### Missing Nextflow plugin during Maxwell conversion

Native Maxwell conversion requires the `nf-k8s` plugin, including when using the local executor.

On clusters with offline compute nodes, prepare the plugin before submitting the workflow.

On an internet-enabled node:

```bash
NXF_OFFLINE=false nextflow plugin install nf-k8s@1.5.4
```

Ensure the same `NXF_HOME` is available when running on the compute node.

After installation, restore offline execution if required:

```bash
export NXF_OFFLINE=true
```

### Maxwell conversion library not found

Ensure the converter uses the current library path:

```text
pipeline/components/maxwell-native/lib
```

For an absolute repository path:

```text
$MEA_REPO/pipeline/components/maxwell-native/lib
```

Initialize all required Git submodules before running the converter:

```bash
git submodule update --init --recursive
```

The conversion interface requires Nextflow 26.04.6.

### MaxTwo requires selected uploaded wells

Confirm that `recordings.json` includes both:

- `wells`: the available well inventory.
- `well_filter`: the wells selected for conversion.

Every selected well must have a corresponding entry in `unit-bindings.json`.

Inspect the HDF5 file's well inventory using the h5py command described in Route 3.

### Insufficient disk space

Check the available space:

```bash
df -h .
```

For Docker:

```bash
docker system df
```

For Apptainer:

```bash
df -h "$NXF_APPTAINER_CACHEDIR"
```

Check storage quotas where applicable.

Using `apptainer pull --disable-cache` during manual image preparation avoids retaining unnecessary additional cached copies.

This option does not remove images or cache files created by previous pulls.

Do not delete active work directories, required container images or published bundles.

### Insufficient memory or runtime

Inspect the failed process and adjust its resource settings.

Larger recordings may require longer time limits for `bundle_stage` and `verify_stage`.

If using Slurm, ensure that both the task runtime and the Nextflow controller runtime are sufficient.

Do not disable scientific integrity checks to resolve resource or runtime issues.

### CUDA out of memory during Kilosort4

Configure the PyTorch CUDA allocator:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

Ensure that the variable is included in `mea_env.sh` and passed into the container through the execution configuration.

If the saved environment file contains different GPU settings, update it before restarting the workflow.

Repeat the original workflow command with:

```text
-resume
```

If the error persists, request a GPU with greater available memory.

For Slurm execution, adjust `MEA_GPU_PARTITION` and `MEA_GPU_GRES` according to the GPU models available at your computing facility.

The correct GPU request syntax is site-specific.

A CUDA out of memory error should not be resolved by changing scientific sorting parameters without evaluating their scientific impact.

### Recording too short

The default minimum preprocessing duration is 120 seconds.

The synthetic test explicitly reduces this to 5 seconds.

Only change scientific parameters when appropriate for the recording and experimental objectives.

### Packaging and verification

Each scientific stage produces a portable, verified bundle.

Packaging includes:

- Collecting required files and dependencies.
- Calculating file checksums.
- Calculating scientific fingerprints of recording representations.
- Comparing original and packaged recording identities.
- Verifying the resulting bundle.

Some recording representations are evaluated when their samples are accessed.

Packaging may therefore require repeated recording access and additional computation.

Downstream stages also verify their input bundles before scientific processing begins.

For example:

```text
MEA_KILOSORT4:VERIFY_PREPARED
```

The presence of a `VERIFY_*` process before a scientific process is expected.

For Slurm jobs:

```bash
squeue -u "$USER"
```

Inspect the relevant task:

```bash
sacct -j JOB_ID \
    --format=JobID,JobName,State,Elapsed,ExitCode
```

For a running task, where supported:

```bash
sstat -j JOB_ID.batch \
    --format=AveCPU,MaxDiskRead,MaxRSS
```

Replace `JOB_ID` with the actual Slurm task ID.

CPU activity alone does not indicate how close a task is to completion.

### Common runtime warnings

The following messages may appear during successful execution.

| Message | Explanation |
|---|---|
| Overriding HOME environment variable with APPTAINERENV_HOME is not permitted | Apptainer may ignore the requested HOME override. |
| ImportError: sys.meta_path is None, Python is likely shutting down | May occur during Python interpreter shutdown after preprocessing. |
| Failed to load GPU Faiss: name 'GpuIndexIVFFlat' is not defined | GPU Faiss functionality is unavailable. This does not necessarily prevent Kilosort4 execution. |
| GPU usage: conda install pynvml for GPU usage | Optional GPU utilization monitoring is unavailable. |
| Error deleting sorter output folder: [Errno 39] Directory not empty | Sorter intermediate directory cleanup did not complete. |

These messages can be ignored when the process exits successfully and the expected outputs are verified.

If a process fails or expected outputs are missing, inspect the task logs before continuing.

Do not assume that a warning is harmless when it is accompanied by a failed process or invalid output.

### Locate published bundles

The `Verified ... unit ...` message may display a path inside the Nextflow work directory.

The published bundle is located under:

```text
results/<stage>/bundles/<UNIT_ID>.<bundle_kind>/
```

| Stage | Published bundle suffix |
|---|---|
| Preprocessing | `.prepared` |
| Sorting | `.sorted` |
| Analysis | `.analyzed` |
| Reporting | `.reported` |
| Export | `.exported` |

For example:

```text
results/preprocessing/bundles/recording_01.prepared/
```

Use the published bundle as input to the next independent scientific stage.

Preserve the complete published bundle, including `bundle.json` and the `data/` directory.

A bundle may still be undergoing publication after its scientific process has completed.

Confirm that publication has finished before using the bundle independently.

### Resume an interrupted workflow

The default workflow error strategy stops execution when a task fails.

After resolving the underlying error, repeat the original Nextflow command with:

```text
-resume
```

Preserve the original launch directory, work directory, Nextflow cache, input recordings and complete published bundles.

Nextflow reuses successfully completed tasks when their cache identities and required outputs remain valid.

Failed, interrupted or invalidated tasks will be executed again.

Changes to scientific parameters, input data, code or other cache-relevant settings may invalidate previously completed tasks.

### Inspect failed tasks

Review the Nextflow controller log:

```text
$PROJECT_DIR/nextflow.log
```

This is the default log location when using the Slurm scientific launcher.

For native conversion:

```text
$CONVERSION_DIR/nextflow.log
```

For local execution without a custom `-log` option, inspect:

```text
.nextflow.log
```

Inspect the individual task files:

```text
.command.log
.command.err
.command.out
.command.run
```

Task-specific files are located in the corresponding Nextflow work directory.

A completed scientific process does not necessarily mean that the entire stage has completed.

Confirm the final bundle verification and published output.

### Generate execution reports

Add the following options to the Nextflow launch:

```bash
-with-trace "$PROJECT_DIR/trace.txt" \
-with-report "$PROJECT_DIR/report.html" \
-with-timeline "$PROJECT_DIR/timeline.html"
```

For example:

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    -with-trace "$PROJECT_DIR/trace.txt" \
    -with-report "$PROJECT_DIR/report.html" \
    -with-timeline "$PROJECT_DIR/timeline.html" \
    --stage preprocessing \
    --unit_id "$UNIT_ID" \
    --ecephys_path "$PROJECT_DIR/data" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Include the appropriate resource configuration for experimental recordings.

For Slurm execution, use the launcher described in Section 2.

The HPC execution configuration includes detailed trace fields for monitoring process execution and resource utilization.

| Trace field | Description |
|---|---|
| `realtime` | Task execution time |
| `duration` | Time between task submission and completion |
| `cpus` | Requested CPU cores |
| `%cpu` | Observed CPU utilization |
| `memory` | Requested memory |
| `peak_rss` | Peak resident memory reported for the task |
| `rchar` | Logical bytes read |
| `wchar` | Logical bytes written |
| `native_id` | Native executor or scheduler job identifier |

Logical read and write counts do not necessarily represent physical disk traffic.

Availability and accuracy of individual metrics may depend on the computing environment and executor.

Use distinct report filenames for separate runs.

---

## 7. Validation status

### Tested environments

| Component | Local workstation | Linux HPC |
|---|---|---|
| Architecture | Apple Silicon with AMD64 emulation | x86_64 |
| Operating system | macOS | Rocky Linux 9 |
| Container runtime | Docker Desktop | Apptainer 1.5.5 |
| Scientific executor | Local | Slurm |
| Native conversion executor | Pending validation | Local within Slurm allocation |
| Java | 21 | Temurin 21 |
| Nextflow | 26.04.6 | 26.04.6 |
| Fixture Python | 3.12 | 3.9 |
| NumPy | 2.5.5 | 2.0.2 |
| PyNWB | 4.2.0 | 3.1.3 |

### Validation results

| Component | Docker workstation | Apptainer HPC |
|---|---|---|
| Environment setup | Passed | Passed |
| Container execution | Passed | Passed |
| Synthetic NWB generation | Passed | Passed |
| Synthetic job dispatch | Passed | Passed |
| Synthetic preprocessing | Passed | Passed |
| Synthetic bundle verification | Passed | Passed |
| Synthetic bundle publication | Passed | Passed |
| Experimental scientific preprocessing | Not tested | Passed |
| Experimental prepared bundle verification | Not tested | Passed |
| Kilosort4 sorting | Pending | Passed |
| CUDA execution | Not tested | Passed |
| Apptainer with local executor | Not applicable | Passed for native conversion |
| Native Maxwell conversion | Pending | Passed |
| Analysis | Pending | Pending |
| Reporting | Pending | Pending |
| NWB export | Pending | Pending |
| Complete scientific workflow | Pending | Pending |
| Complete Maxwell-to-final-export workflow | Pending | Pending |

The experimental Linux HPC test used a 300-second, 1,002-channel Maxwell NWB recording.

Scientific preprocessing, prepared bundle verification and CUDA Kilosort4 sorting completed successfully.

Native Maxwell conversion has also been validated using Apptainer with the local executor inside a Slurm allocation.

Native Maxwell conversion has been validated separately on NERSC.

The remaining scientific stages and complete workflow routes require further validation.

Standalone execution of the complete scientific workflow using Apptainer's local executor and SingularityCE execution require separate validation.

The synthetic preprocessing test establishes successful workflow execution in the tested environments.

It does not establish production resource requirements, realistic spike sorting accuracy or complete workflow performance.

No modifications to the production pipeline or scientific validation checks were required for these tests.

---

## 8. Adding custom analysis blocks

The modular pipeline supports user-defined analysis blocks.

Researchers can create their own analysis capsules, define inputs and outputs, configure computing resources and connect the new process to an existing workflow.

Example applications include:

- Custom quality metrics
- Network connectivity analysis
- Additional burst analysis
- Specialized visualizations
- Lab-specific downstream processing

Refer to:

- [Adding a custom analysis block](docs/ADDING_CUSTOM_BLOCK.md)
- [Example custom block](capsules/example_custom_block/)

The existing custom block documentation describes integration with the original workflow.

Integration instructions for the named scientific stages require further extension.

---

## Additional documentation

- [Main repository README](README.md)
- [Scientific stages](docs/SCIENTIFIC_STAGES.md)
- [Complete Maxwell or NWB workflow](docs/FULL_WORKFLOW.md)
- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Converter source](docs/CONVERTER_SOURCE.md)
- [Process settings and resources](docs/MODULAR_PROCESSES.md)
- [Portable dependency bundles](docs/PORTABLE_BUNDLES.md)
- [Runtime images](containers/README.md)
- [Adding custom blocks](docs/ADDING_CUSTOM_BLOCK.md)
- [NERSC execution](README_NERSC.md)
- [NRP execution](README_NRP.md)

## Installation references

- [Nextflow installation](https://www.nextflow.io/docs/latest/install.html)
- [Docker installation](https://docs.docker.com/desktop/)
- [Apptainer documentation](https://apptainer.org/docs/user/latest/)
- [SingularityCE documentation](https://docs.sylabs.io/)
- [Windows WSL2 integration](https://docs.docker.com/desktop/features/wsl/)

