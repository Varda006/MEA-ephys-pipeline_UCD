# MEA Electrophysiology Pipeline: Local Execution

This guide explains how to set up and run the modular MEA electrophysiology pipeline on a local computer using Nextflow and Docker. No HPC account is required.

Run all commands from the repository root unless otherwise specified.

## Choose your workflow

| Route | Starting input | Workflow |
|---|---|---|
| [Route 1](#route-1-run-the-complete-pipeline) | NWB | Run all five scientific stages |
| [Route 2](#route-2-run-individual-stages) | NWB or previous stage output | Run individual stages |
| [Route 3](#route-3-maxwell-hdf5-conversion) | Maxwell HDF5 | Convert to NWB and run scientific stages |

New users can start with the [validated preprocessing test](#3-validated-preprocessing-test) before processing experimental data.

---

## 1. Prerequisites

Install the following software:

| Software | Requirement |
|---|---|
| Git | Repository and submodule installation |
| Java | Java 17 or 21 |
| Nextflow | 26.04.6 |
| Docker | Docker Desktop or Docker Engine |
| Python | Optional, required only for generating synthetic test data |

### Supported environments

| Operating system | Execution environment |
|---|---|
| macOS Apple Silicon | Docker Desktop with AMD64 emulation |
| macOS Intel | Docker Desktop |
| Linux | Docker Engine |
| Windows | WSL2 with Docker Desktop integration |

On Windows, execute the commands from a WSL2 Linux terminal rather than PowerShell or Command Prompt.

Installation references:

- [Docker Desktop](https://docs.docker.com/desktop/)
- [Nextflow installation](https://www.nextflow.io/docs/latest/install.html)
- [Windows WSL2 integration](https://docs.docker.com/desktop/features/wsl/)

Follow the applicable Docker licensing requirements for your organization.

### Computing resources

The local Docker configuration defaults to:

| Resource | Default per task |
|---|---|
| CPU | 2 cores |
| Memory | 8 GB |
| Runtime | 60 minutes |

These settings can be overridden according to the recording size and available resources.

Container images, intermediate bundles and scientific outputs require substantial storage.

The compressed base scientific image is approximately 7.2 GB, and the Kilosort4 image is approximately 6.95 GB. Extracted images require additional storage.

Plan for at least 40 GB of available storage as an initial allowance. Larger recordings and complete workflows may require considerably more.

For large experimental datasets, consider [NERSC](README_NERSC.md) or [NRP](README_NRP.md).

---

## 2. Initial setup

### Step 1: Verify installed software

Open a terminal and run:

```bash
uname -sm
git --version
java -version
nextflow -version
docker version
```

Docker should display both Client and Server information.

If Docker Desktop is installed on macOS but the terminal cannot find the Docker executable, run:

```bash
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
docker version
```

This PATH adjustment applies to the current terminal session.

### Step 2: Install Nextflow

If Nextflow is not already installed:

```bash
mkdir -p "$HOME/.local/bin"
cd "$HOME/.local/bin"

curl -fsSL https://get.nextflow.io | NXF_VER=26.04.6 bash

export PATH="$HOME/.local/bin:$PATH"
```

Verify the installation:

```bash
nextflow -version
```

Use Nextflow 26.04.6 for this guide.

Configure the runtime:

```bash
export NXF_VER=26.04.6
export NXF_SYNTAX_PARSER=v1
```

### Step 3: Configure Docker

Check the resources available to Docker:

```bash
docker info --format 'CPUs: {{.NCPU}} | Memory bytes: {{.MemTotal}}'
```

Ensure Docker is running before launching the pipeline.

#### Apple Silicon users

The pinned scientific base container is built for Linux AMD64.

Apple Silicon users can execute this container using Docker's AMD64 emulation.

Test compatibility:

```bash
docker run --rm --platform linux/amd64 alpine uname -m
```

Expected output:

```text
x86_64
```

Set the default container platform:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
```

AMD64 emulation may increase processing time. Use CPU execution on macOS, as NVIDIA CUDA is not available through this configuration.

These environment variables must be restored when opening a new terminal session.

### Step 4: Clone the repository

```bash
mkdir -p "$HOME/mea_local_test"

cd "$HOME/mea_local_test"

git clone -b feature/modular-ks4 --recurse-submodules \
    https://github.com/Varda006/MEA-ephys-pipeline_UCD.git

cd MEA-ephys-pipeline_UCD
```

For an existing repository installation, initialize the required submodules:

```bash
git submodule update --init --recursive
```

The pipeline automatically retrieves the required pinned Docker images.

There is no need to manually install SpikeInterface, Kilosort4 or the scientific Python dependencies on the host computer.

---

## 3. Validated preprocessing test

This optional test verifies the local installation using a small synthetic NWB recording.

It does not require experimental data.

### Step 1: Create a temporary Python environment

From the repository root:

```bash
python3 -m venv "$HOME/mea_local_test/venv"

source "$HOME/mea_local_test/venv/bin/activate"

python -m pip install numpy pynwb
```

This environment is only needed to generate the synthetic NWB file.

### Step 2: Generate a synthetic NWB recording

The repository already contains an NWB test generator.

```bash
mkdir -p "$HOME/mea_local_test/data"

python tests/create_identity_nwb.py \
    "$HOME/mea_local_test/data/identity.nwb"
```

Expected output:

```text
VALIDATED_IDENTITY_FIXTURE .../identity.nwb (131251, 16)
```

The generated recording contains:

| Parameter | Value |
|---|---|
| Channels | 16 |
| Sampling frequency | 10,000 Hz |
| Samples per channel | 131,251 |
| Recording duration | 13.13 seconds |
| File size observed | Approximately 961 KB |

The generator expects a new output file. If the file already exists, reuse the existing recording or select a new test directory.

This fixture is intended for NWB compatibility and workflow validation, not realistic spike sorting validation.

### Step 3: Configure test resources

Create a small resource configuration outside the repository:

```bash
cat > "$HOME/mea_local_test/resources.json" <<'EOF'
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

These resource requests were successfully used for the small synthetic preprocessing test. They do not establish the resource requirements for experimental recordings.

### Step 4: Run preprocessing

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    -params-file "$HOME/mea_local_test/resources.json" \
    --stage preprocessing \
    --unit_id local_test \
    --ecephys_path "$HOME/mea_local_test/data" \
    --results_path "$HOME/mea_local_test/results" \
    --preprocessing_args="--motion skip --denoising cmr --min-duration-for-preprocessing 5 --no-remove-bad-channels --no-remove-out-channels" \
    --n_jobs 1 \
    -work-dir "$HOME/mea_local_test/work"
```

The first execution automatically downloads the required Docker image.

For this synthetic test:

- Motion correction is disabled.
- Common median referencing is selected.
- Minimum recording duration is reduced from 120 seconds to 5 seconds.
- Bad channel and outside channel removal are disabled.

These adjustments are specific to the synthetic recording and should not automatically be applied to experimental data.

### Step 5: Verify successful execution

The following processes should complete successfully:

```text
MEA_PREPROCESSING:job_dispatch
MEA_PREPROCESSING:PACK_DISPATCH
MEA_PREPROCESSING:preprocessing
MEA_PREPROCESSING:PACK_PREPARED

Verified preprocessing unit local_test
```

Check the published bundle:

```bash
ls -lh "$HOME/mea_local_test/results/preprocessing/bundles/local_test.prepared/"
```

Expected output structure:

```text
local_test.prepared/
├── bundle.json
└── data/
```

Preserve the complete bundle directory.

Successful execution confirms that Nextflow, Docker, NWB reading, preprocessing and portable bundle verification are working.

---

## 4. Prepare experimental data

Create a separate project directory for experimental recordings.

```bash
export PROJECT_DIR="$HOME/mea_experiment"
export UNIT_ID="recording_01"

mkdir -p "$PROJECT_DIR/data" \
    "$PROJECT_DIR/results" \
    "$PROJECT_DIR/work"
```

Copy your NWB recording into the input directory:

```bash
cp /absolute/path/to/your_recording.nwb "$PROJECT_DIR/data/"
```

Replace the example path with your actual recording location.

For NWB sessions requiring companion files, preserve the complete input session and its required files.

Your project directory will have the following structure:

```text
mea_experiment/
├── data/
│   └── your_recording.nwb
├── results/
└── work/
```

Use a distinct unit ID for each independent recording session.

The following workflow routes use the maintained repository interfaces. Full local execution beyond the small preprocessing test requires further validation.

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
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage all \
    --unit_id "$UNIT_ID" \
    --ecephys_path "$PROJECT_DIR/data" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

This executes all five scientific stages, with intermediate outputs verified before being passed to subsequent stages.

The example uses the existing no-motion Kilosort4 settings. Review these settings according to your experimental requirements.

Final output:

```text
$PROJECT_DIR/results/export/bundles/<UNIT_ID>.exported/
```

CPU execution is appropriate for small tests.

For CUDA execution on a supported NVIDIA system, use:

```text
--torch_device cuda
```

GPU execution requires an appropriately configured NVIDIA container runtime and separate validation.

---

## Route 2: Run individual stages

Each scientific stage can be executed independently.

This is useful when users want to:

- Inspect intermediate results.
- Run only the required stages.
- Continue from a previously completed stage.
- Troubleshoot a particular stage.
- Manage computing resources separately.

Wait for each required preceding stage to complete successfully before starting the next stage.

### Stage 1: Preprocessing

Performs recording identification, filtering, denoising and prepared recording verification.

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage preprocessing \
    --unit_id "$UNIT_ID" \
    --ecephys_path "$PROJECT_DIR/data" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Input:

```text
$PROJECT_DIR/data/
```

Output:

```text
$PROJECT_DIR/results/preprocessing/bundles/<UNIT_ID>.prepared/
```

### Stage 2: Kilosort4 spike sorting

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage sorting \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/preprocessing/bundles/$UNIT_ID.prepared" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
$PROJECT_DIR/results/sorting/bundles/<UNIT_ID>.sorted/
```

### Stage 3: Analysis

Performs:

- Postprocessing
- Quality metrics calculation
- Automated curation
- Visualization
- Results collection

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage analysis \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/sorting/bundles/$UNIT_ID.sorted" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
$PROJECT_DIR/results/analysis/bundles/<UNIT_ID>.analyzed/
```

### Stage 4: Reporting

Performs report generation and burst detection.

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage reporting \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/analysis/bundles/$UNIT_ID.analyzed" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
$PROJECT_DIR/results/reporting/bundles/<UNIT_ID>.reported/
```

### Stage 5: Final NWB export

Generates the final derived NWB outputs.

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage export \
    --unit_id "$UNIT_ID" \
    --input_bundle "$PROJECT_DIR/results/reporting/bundles/$UNIT_ID.reported" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

Output:

```text
$PROJECT_DIR/results/export/bundles/<UNIT_ID>.exported/
```

Within the final bundle:

```text
data/ecephys_session/
data/derived-nwb/
```

The original NWB recordings and derived NWB outputs are retained separately.

### Quick reference

| Stage | Required input | Output bundle |
|---|---|---|
| Preprocessing | NWB session | `.prepared` |
| Sorting | Prepared bundle | `.sorted` |
| Analysis | Sorted bundle | `.analyzed` |
| Reporting | Analyzed bundle | `.reported` |
| Export | Reported bundle | `.exported` |

Keep the unit ID consistent with the input bundle.

For multiple recordings and advanced settings, refer to [Scientific stages](docs/SCIENTIFIC_STAGES.md).

---

## Route 3: Maxwell HDF5 conversion

**Input:** Raw Maxwell HDF5 recording

The maintained conversion workflow supports MaxOne and MaxTwo recordings.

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

Users can perform conversion independently or continue with the scientific stages.

Conversion requires Nextflow 26.04.6 and uses its own pinned Docker images and native resource policy.

Local Maxwell conversion has not yet been validated on the test Mac.

### Step 1: Prepare your project

```bash
export PROJECT_DIR="$HOME/mea_maxwell"
export UNIT_ID="recording_01"
export CONVERSION_DIR="$PROJECT_DIR/conversion"

mkdir -p "$PROJECT_DIR/data" \
    "$PROJECT_DIR/results" \
    "$CONVERSION_DIR/config" \
    "$CONVERSION_DIR/results"

cp /absolute/path/to/data.raw.h5 "$PROJECT_DIR/data/"
```

Project structure:

```text
mea_maxwell/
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

The existing conversion interface uses three JSON configuration files.

| File | Purpose |
|---|---|
| recordings.json | Raw recording locations and device formats |
| unit-bindings.json | Recording or well selection and unit identifiers |
| conversion.json | Conversion settings and output locations |

Create these files inside:

```text
$CONVERSION_DIR/config/
```

Use the actual absolute paths on your computer. Shell variables such as `$HOME` and `$PROJECT_DIR` are not expanded automatically inside JSON files.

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

For MaxOne recordings, use `recording` as the unit name.

For MaxTwo recordings, use the appropriate `maxtwo` format and selected well names, such as `well002`.

The input URI must match between the two configuration files.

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

An empty `settings` object preserves the converter's default behavior.

The output directory must already exist.

For complete input definitions, multiple recordings, MaxTwo well selection and advanced settings, refer to:

- [Maxwell conversion documentation](docs/MAXWELL_CONVERSION.md)
- [Converter source](docs/CONVERTER_SOURCE.md)

### Step 3: Run Maxwell conversion

From the repository root:

```bash
nextflow -C pipeline/nextflow_conversion.config \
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

### Step 4: Locate converted recordings

Converted units are published under:

```text
$CONVERSION_DIR/results/bridge/<RUN_ID>/convert/units/<UNIT_ID>/
```

The conversion output includes the NWB file, declared companion files, validation information and conversion provenance.

A completed conversion also produces:

```text
$CONVERSION_DIR/results/bridge/<RUN_ID>/convert/units.json
```

Preserve the complete converted unit rather than copying only the NWB file.

### Step 5: Continue with preprocessing

Use the generated `units.json` file to preserve the conversion provenance and unit metadata.

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage preprocessing \
    --units_file "$CONVERSION_DIR/results/bridge/$UNIT_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    -work-dir "$PROJECT_DIR/work"
```

This example assumes that `run_id` and `UNIT_ID` are identical. If they differ, use the actual conversion run ID in the path.

Continue with the remaining scientific stages using Route 2.

### Run all scientific stages after conversion

Alternatively:

```bash
nextflow -C pipeline/nextflow_stage_docker.config \
    run pipeline/main_stages.nf \
    --stage all \
    --units_file "$CONVERSION_DIR/results/bridge/$UNIT_ID/convert/units.json" \
    --results_path "$PROJECT_DIR/results" \
    --torch_device cpu \
    --params_file scripts/params_no_motion.json \
    -work-dir "$PROJECT_DIR/work"
```

For conversion and all scientific stages in a single Nextflow graph, refer to [Full workflow](docs/FULL_WORKFLOW.md).

Use the current converter library path:

```text
pipeline/components/maxwell-native/lib
```

The combined local workflow requires further validation.

---

## 5. Configure computing resources

The default Docker configuration can be overridden without modifying pipeline source code.

For example, create a `resources.json` file:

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
      "cpus": 4,
      "memory": "16 GB",
      "time": "180 min"
    }
  }
}
```

These are illustrative settings, not validated resource recommendations. Adjust them to match available Docker resources and experimental recording requirements.

Add the following option to the Nextflow command:

```text
-params-file /absolute/path/to/resources.json
```

The two parameter file interfaces serve different purposes:

| Option | Purpose |
|---|---|
| `-params-file` | Nextflow deployment and resource settings |
| `--params_file` | Scientific capsule parameters |

The `bundle_stage` resource configuration controls packaging and verification resources.

For additional configuration options, see [Process settings](docs/MODULAR_PROCESSES.md).

---

## 6. Troubleshooting

### Docker command not found

On macOS:

```bash
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
```

### Docker daemon not running

Open Docker Desktop and confirm that the Docker engine is running.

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

### Insufficient disk space

Check Docker storage:

```bash
docker system df
```

On macOS:

```bash
df -h /System/Volumes/Data
```

On Linux or WSL2:

```bash
df -h .
```

Container images are stored locally and reused across subsequent executions.

Large recordings can require significant additional storage for intermediate and cumulative bundles.

### Insufficient memory

Check Docker's available memory:

```bash
docker info --format 'CPUs: {{.NCPU}} | Memory bytes: {{.MemTotal}}'
```

Adjust Docker Desktop resource allocations or the Nextflow process resource settings as appropriate.

### Recording too short

The default minimum preprocessing duration is 120 seconds.

For scientifically justified short-recording tests, adjust the minimum duration explicitly.

The synthetic test in this guide uses:

```text
--min-duration-for-preprocessing 5
```

### Resume an interrupted workflow

Repeat the original Nextflow command with:

```text
-resume
```

Preserve the original working directory, input data and Nextflow cache.

### Inspect failed tasks

Review:

```text
.nextflow.log
.command.log
.command.err
.command.run
```

Task-specific files are available inside the corresponding Nextflow work directory.

A completed scientific task does not necessarily mean the stage has successfully completed. Check the final bundle verification message and published output.

Bundle packaging and integrity verification may require substantial processing time for large recordings.

---

## 7. Local validation status

Local validation was performed on December 9, 2026.

### Tested environment

| Component | Configuration |
|---|---|
| Computer | Apple Silicon MacBook Air |
| Architecture | ARM64 with AMD64 container emulation |
| Physical RAM | 8 GiB |
| Docker available RAM | Approximately 3.82 GiB |
| Docker available CPUs | 8 |
| Docker Desktop | 4.102.0 |
| Java | OpenJDK 21 |
| Nextflow | 26.04.6 |
| Python | 3.12.0 |
| SpikeInterface | 0.103.2 |
| PyNWB | 4.2.0 |
| NumPy | 2.5.5 |
| Nextflow script revision | c7920f9a82 |

### Validation results

| Component | Status |
|---|---|
| Docker installation and execution | Passed |
| AMD64 emulation | Passed |
| Scientific base container | Passed |
| SpikeInterface import | Passed |
| Synthetic NWB generation | Passed |
| NWB schema validation | Passed |
| Local NWB access from Docker | Passed |
| Job dispatch | Passed |
| Dispatch bundle packaging | Passed |
| Scientific preprocessing | Passed |
| Prepared bundle verification | Passed |
| Prepared bundle publication | Passed |
| Independent Kilosort4 sorting | Pending local validation |
| Independent analysis | Pending local validation |
| Independent reporting | Pending local validation |
| Independent NWB export | Pending local validation |
| Complete scientific workflow | Pending local validation |
| Maxwell HDF5 conversion | Pending local validation |
| Linux and Windows execution | Not retested in this validation |
| CUDA execution | Not tested locally |

The successfully verified preprocessing workflow completed all four Nextflow processes and published the prepared bundle containing `bundle.json` and `data/`.

No modifications to the production pipeline or Docker images were required.

Additional local container downloads were deferred because approximately 15 GiB of storage remained available on the test computer.

This validation establishes successful local preprocessing with a small synthetic NWB recording. It does not establish complete workflow compatibility, realistic spike sorting accuracy or production resource requirements.

---

## Additional documentation

- [Main repository README](README.md)
- [Scientific stages](docs/SCIENTIFIC_STAGES.md)
- [Complete Maxwell or NWB workflow](docs/FULL_WORKFLOW.md)
- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Process settings and resources](docs/MODULAR_PROCESSES.md)
- [Portable dependency bundles](docs/PORTABLE_BUNDLES.md)
- [Runtime images](containers/README.md)
- [NERSC execution](README_NERSC.md)
- [NRP execution](README_NRP.md)
