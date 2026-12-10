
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
| Docker or Apptainer | Container execution |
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

SingularityCE execution requires separate validation.

### Computing resources

The default scientific configuration requests:

| Resource | Default per task |
|---|---|
| CPU | 2 cores |
| Memory | 8 GB |
| Runtime | 60 minutes |

These are starting defaults and may not be sufficient for experimental recordings.

Container images, intermediate data and cumulative stage bundles require substantial storage.

The five scientific container images occupied approximately 28 GB in the tested Apptainer environment. Additional storage is required for image caches, temporary extraction, input data, work directories and published results.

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

Use a fresh installation directory. This installation example is specific to Linux x86_64.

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

Follow either the Docker or Apptainer setup below.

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

Temporary directories are specific to the machine and session where they are created. Create a new temporary directory when preparing images on another machine.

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

The naming convention above was used with Nextflow 26.04.6. If Nextflow requests a different cache filename, inspect its log before proceeding.

This is a one-time preparation step. Images can be reused for subsequent runs.

Native Maxwell conversion uses additional container images and a separate deployment configuration.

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
        'NUMBA_NUM_THREADS'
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
- Supports detailed execution tracing.
- Preserves scientific algorithms and validation checks.

The configuration is based on the tested Apptainer and Slurm environment. Standalone local Apptainer and downstream CUDA execution require further validation.

GPU allocation flags may need adjustment according to the site's scheduler configuration.

Do not use this overlay for native Maxwell conversion, which has its own deployment interface.

##### Option C: SingularityCE adaptation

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
        'NUMBA_NUM_THREADS'
    ]
}
```

Keep the process executor, resource configuration and trace settings unchanged.

For manual image preparation, replace Apptainer commands and cache variables with their SingularityCE equivalents.

Confirm that your SingularityCE version supports the selected image preparation options and verify Nextflow's expected cache filenames before running on offline compute nodes.

SingularityCE is an alternative deployment configuration and has not yet been validated in this guide.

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
```

Replace these example values with the settings provided by your computing facility.

GPU settings are not required for CPU execution.

If your site does not require an explicit account or partition, omit the corresponding environment variables and submission options.

If compute nodes do not have internet access, and Nextflow and container images have already been prepared:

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
        MEA_GPU_PARTITION MEA_GPU_GRES NXF_OFFLINE; do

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

The controller runtime shown above is illustrative. Choose a runtime permitted by your computing facility and appropriate for the complete workflow.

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

This environment is only needed for generating the synthetic NWB recording.

Python 3.9 with NumPy 2.0.2 and PyNWB 3.1.3 was successfully tested on Linux HPC.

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
nextflow -C "$MEA_STAGE_CONFIG" \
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

The published bundle, rather than an intermediate work directory, should be used as input to subsequent stages.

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

For local execution, you can write Nextflow logs into the project directory by adding the global `-log` option:

```bash
nextflow -log "$PROJECT_DIR/nextflow.log" \
    -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf
```

The example above shows the placement of the log option. Include the remaining scientific workflow arguments from the appropriate route below.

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

For CUDA execution on a supported NVIDIA system:

```text
--torch_device cuda
```

CUDA execution requires appropriate container GPU access and computing resources.

Final output:

```text
results/export/bundles/<UNIT_ID>.exported/
```

---

## Route 2: Run individual stages

Individual execution allows users to inspect intermediate results, manage resources independently and run only the required stages.

Wait for each required stage to complete before starting the next stage.

Include the appropriate `-params-file` resource configuration for experimental recordings.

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

For supported NVIDIA GPU execution, replace `--torch_device cpu` with `--torch_device cuda`.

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
Scientific stages
  ↓
Final NWB export
```

Conversion requires Nextflow 26.04.6 and uses a separate deployment configuration and pinned container images.

The following conversion command uses Docker. Generic Apptainer and Slurm deployment of the native converter requires further validation.

For NERSC execution, refer to [README_NERSC.md](README_NERSC.md).

### Step 1: Prepare your project

```bash
export PROJECT_DIR="$MEA_ROOT/experiments/maxwell_01"
export UNIT_ID="recording_01"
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
| recordings.json | Raw recording locations and formats |
| unit-bindings.json | Recording selection and unit identifiers |
| conversion.json | Conversion settings and output locations |

Create the files inside:

```text
$CONVERSION_DIR/config/
```

Replace example paths with actual absolute paths.

Shell variables are not automatically expanded inside JSON files.

#### recordings.json

```json
[
  {
    "input_uri": "file:///absolute/path/to/mea_maxwell/data/data.raw.h5",
    "data_format": "maxone"
  }
]
```

#### unit-bindings.json

```json
[
  {
    "input_uri": "file:///absolute/path/to/mea_maxwell/data/data.raw.h5",
    "unit_name": "recording",
    "metadata": {
      "unit_id": "recording_01"
    }
  }
]
```

For MaxOne, use `recording`.

For MaxTwo, use the appropriate `maxtwo` format and selected well names, such as `well002`.

The input URI must match between the two files.

#### conversion.json

```json
{
  "recordings_file": "/absolute/path/to/mea_maxwell/conversion/config/recordings.json",
  "unit_bindings_file": "/absolute/path/to/mea_maxwell/conversion/config/unit-bindings.json",
  "settings": {},
  "output_uri": "/absolute/path/to/mea_maxwell/conversion/results",
  "run_id": "recording_01",
  "step_id": "convert"
}
```

An empty `settings` object preserves the converter defaults.

The output directory must already exist.

### Step 3: Run Maxwell conversion

```bash
nextflow -log "$CONVERSION_DIR/nextflow.log" \
    -C pipeline/nextflow_conversion.config \
    run pipeline/main_conversion.nf \
    -lib pipeline/components/maxwell-native/lib \
    -profile docker \
    -params-file "$CONVERSION_DIR/config/conversion.json" \
    -work-dir "$CONVERSION_DIR/work"
```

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

Preserve the NWB file, companion files, validation information and conversion provenance together.

### Step 4: Continue with preprocessing

Use the generated `units.json` file to preserve unit metadata and conversion provenance.

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage preprocessing \
    --units_file "$CONVERSION_DIR/results/bridge/$UNIT_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Continue with the remaining scientific stages using Route 2.

Alternatively, run all scientific stages:

```bash
nextflow -C "$MEA_STAGE_CONFIG" \
    run pipeline/main_stages.nf \
    --stage all \
    --units_file "$CONVERSION_DIR/results/bridge/$UNIT_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

These examples assume `run_id` and `UNIT_ID` are identical.

If they differ, use the actual conversion run ID in the path.

For conversion and scientific stages in a single Nextflow graph, refer to [Full workflow](docs/FULL_WORKFLOW.md).

Additional conversion documentation:

- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Converter source](docs/CONVERTER_SOURCE.md)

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

The default runtime limit may be insufficient for large recording bundles. A task may be terminated by the scheduler if it exceeds its allocated runtime.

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

Packaging and verification can parallelize independent recording fingerprints. However, some individual operations remain single-threaded.

Allocating additional CPUs does not guarantee proportional performance improvement.

### Storage requirements

Allow sufficient storage for:

- Container images and download caches
- Temporary container image extraction
- Original input recordings
- Preprocessing and intermediate data
- Portable stage bundles
- Final NWB exports

Intermediate stage bundles retain dependencies from previous stages. Total storage requirements may therefore be several times the original recording size.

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

### Recording too short

The default minimum preprocessing duration is 120 seconds.

The synthetic test explicitly reduces this to 5 seconds.

Only change scientific parameters when appropriate for the recording and experimental objectives.

### Packaging takes longer than preprocessing

Each scientific stage produces a portable, verified bundle.

Packaging includes:

- Collecting required files and dependencies.
- Calculating file checksums.
- Calculating scientific fingerprints of recording representations.
- Comparing original and packaged recording identities.
- Verifying the resulting bundle.

Some recording representations are evaluated when their samples are accessed.

Packaging may therefore require repeated recording access and additional computation.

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

These messages can be ignored when the process exits successfully and the expected outputs are verified.

If a process fails or expected outputs are missing, inspect the task logs before continuing.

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

### Resume an interrupted workflow

Repeat the original Nextflow command with:

```text
-resume
```

Preserve the original launch directory, work directory, Nextflow cache, input recordings and complete published bundles.

Nextflow will reuse completed tasks when their cache identities and required outputs remain valid.

### Inspect failed tasks

Review the Nextflow controller log:

```text
$PROJECT_DIR/nextflow.log
```

This is the default log location when using the Slurm launcher.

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
| Executor | Local | Slurm |
| Java | 21 | Temurin 21 |
| Nextflow | 26.04.6 | 26.04.6 |
| Fixture Python | 3.12 | 3.9 |
| NumPy | 2.5.5 | 2.0.2 |
| PyNWB | 4.2.0 | 3.1.3 |

### Validation results

| Component | Docker workstation | Apptainer + Slurm |
|---|---|---|
| Environment setup | Passed | Passed |
| Container execution | Passed | Passed |
| Synthetic NWB generation | Passed | Passed |
| Synthetic job dispatch | Passed | Passed |
| Synthetic preprocessing | Passed | Passed |
| Synthetic bundle verification | Passed | Passed |
| Synthetic bundle publication | Passed | Passed |
| Experimental scientific preprocessing | Not tested | Completed |
| Experimental prepared bundle | Not tested | Validation ongoing |
| Kilosort4 sorting | Pending | Pending |
| Analysis | Pending | Pending |
| Reporting | Pending | Pending |
| NWB export | Pending | Pending |
| Complete scientific workflow | Pending | Pending |
| Native Maxwell conversion | Pending | Pending |
| CUDA execution | Not tested | Pending |

The experimental Linux HPC test used a 300-second, 1,002-channel Maxwell NWB recording.

Scientific preprocessing completed successfully.

Prepared bundle verification and downstream validation are ongoing.

The synthetic preprocessing test establishes successful workflow execution in both tested environments. It does not establish production resource requirements or complete workflow performance.

Native Maxwell conversion has been validated separately on NERSC.

Standalone Apptainer execution and SingularityCE execution require separate validation.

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

