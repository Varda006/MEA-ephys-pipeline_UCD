# MEA Electrophysiology Pipeline on NERSC

This guide explains how to set up and run the modular MEA electrophysiology pipeline on NERSC Perlmutter.

## Choose your workflow

| Route | Starting input | Workflow |
|---|---|---|
| [Route 1](#route-1-run-the-complete-pipeline) | NWB | Run all stages |
| [Route 2](#route-2-run-individual-stages) | NWB or previous stage output | Run individual stages |
| [Route 3](#route-3-maxwell-hdf5-conversion) | Maxwell HDF5 | Convert to NWB and run scientific stages |

Complete the initial setup below before selecting a workflow.

---

## 1. Prerequisites

You will need:

- An active NERSC account
- Access to Perlmutter
- A CPU and/or GPU project allocation
- Sufficient scratch storage for input data, intermediate files and results

No manual installation of Docker, Java, Nextflow or scientific Python packages is required for the NWB workflows.

The pipeline uses Shifter to run containerized scientific processes.

## 2. Initial setup

This section only needs to be completed once per installation.

### Step 1: Connect to NERSC

```bash
ssh YOUR_USERNAME@perlmutter.nersc.gov
```

### Step 2: Clone the repository

```bash
cd "$SCRATCH"

git clone -b feature/modular-ks4 \
    https://github.com/Varda006/MEA-ephys-pipeline_UCD.git

cd MEA-ephys-pipeline_UCD
```

### Step 3: Set up the environment

```bash
bash scripts/setup_nersc.sh
```

The setup script automatically:

- Loads the NERSC Conda module
- Initializes required Git submodules
- Creates or updates the `env_ephys` environment
- Installs Python 3.11 and Java 17
- Installs Nextflow 23.08.0-edge
- Verifies the installed versions

### Step 4: Configure your project

```bash
cp run_config.example.env run_config.env

nano run_config.env
```

Update the following values:

```bash
export NERSC_CPU_ACCOUNT="YOUR_CPU_ACCOUNT"
export NERSC_GPU_ACCOUNT="YOUR_GPU_ACCOUNT"

export PROJECT_DIR="$SCRATCH/mea_pipeline_run"

export UNIT_ID="recording_01"
```

| Setting | Description |
|---|---|
| NERSC_CPU_ACCOUNT | Your CPU allocation |
| NERSC_GPU_ACCOUNT | Your GPU allocation |
| PROJECT_DIR | Directory containing data and results |
| UNIT_ID | Unique identifier for your recording |

Only the allocation required for your selected stage needs to be configured.

To check your available allocations:

```bash
sacctmgr show assoc user="$USER"
```

### Step 5: Configure computing resources

The following starting defaults are provided in `run_config.env`:

```bash
export NERSC_QOS=regular
export NERSC_CPUS=4
export NERSC_MEM=128G
export NERSC_TIME=03:00:00
```

Adjust these according to your recording size, processing requirements and available allocation.

### Step 6: Prepare your input data

For NWB input:

```bash
source run_config.env

mkdir -p "$DATA_DIR"

cp /path/to/your_recording.nwb "$DATA_DIR/"
```

Use a separate project or input directory for each independent recording session.

Your project directory will have the following structure:

```text
mea_pipeline_run/
├── data/
├── results/
├── nextflow_work/
├── logs/
└── tmp/
```

The remaining directories are created automatically when the pipeline is submitted.

---

## Route 1: Run the complete pipeline

**Input:** NWB recording session

**Execution:**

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

From the repository root, run:

```bash
bash scripts/run_nersc.sh all
```

The launcher automatically submits the workflow using your GPU allocation.

All five scientific stages are executed in sequence, with intermediate outputs verified before being passed to subsequent stages.

Final output:

```text
$RESULTS_PATH/export/bundles/<UNIT_ID>.exported/
```

---

## Route 2: Run individual stages

Each scientific stage can be executed independently.

This is useful when you want to:

- Inspect intermediate results
- Run only the required stages
- Continue from a previously completed stage
- Use CPU and GPU allocations separately
- Troubleshoot a particular stage

### Quick command reference

| Stage | Command | Allocation |
|---|---|---|
| Preprocessing | `bash scripts/run_nersc.sh preprocessing` | CPU |
| Spike sorting | `bash scripts/run_nersc.sh sorting` | GPU |
| Analysis | `bash scripts/run_nersc.sh analysis` | CPU |
| Reporting | `bash scripts/run_nersc.sh reporting` | CPU |
| NWB export | `bash scripts/run_nersc.sh export` | CPU |

Wait for each required preceding stage to complete successfully before submitting the next stage.

### Stage 1: Preprocessing

Run:

```bash
bash scripts/run_nersc.sh preprocessing
```

Input:

```text
$DATA_DIR/
```

Performs:

- Recording identification
- Job dispatch
- Recording preprocessing
- Filtering and denoising
- Prepared recording verification

Output:

```text
$RESULTS_PATH/preprocessing/bundles/<UNIT_ID>.prepared/
```

### Stage 2: Kilosort4 spike sorting

Run:

```bash
bash scripts/run_nersc.sh sorting
```

Input:

```text
$RESULTS_PATH/preprocessing/bundles/<UNIT_ID>.prepared/
```

Performs Kilosort4 spike sorting using a GPU.

Output:

```text
$RESULTS_PATH/sorting/bundles/<UNIT_ID>.sorted/
```

### Stage 3: Analysis

Run:

```bash
bash scripts/run_nersc.sh analysis
```

Input:

```text
$RESULTS_PATH/sorting/bundles/<UNIT_ID>.sorted/
```

Performs:

- Postprocessing
- Quality metrics calculation
- Automated curation
- Visualization
- Results collection

Output:

```text
$RESULTS_PATH/analysis/bundles/<UNIT_ID>.analyzed/
```

### Stage 4: Reporting

Run:

```bash
bash scripts/run_nersc.sh reporting
```

Input:

```text
$RESULTS_PATH/analysis/bundles/<UNIT_ID>.analyzed/
```

Generates:

- Waveform plots
- Unit location plots
- Quality metrics
- Curation reports
- Spike times
- Burst detection results
- Network activity plots

Output:

```text
$RESULTS_PATH/reporting/bundles/<UNIT_ID>.reported/
```

### Stage 5: Final NWB export

Run:

```bash
bash scripts/run_nersc.sh export
```

Input:

```text
$RESULTS_PATH/reporting/bundles/<UNIT_ID>.reported/
```

Generates the final derived NWB outputs.

Output:

```text
$RESULTS_PATH/export/bundles/<UNIT_ID>.exported/
```

The original and derived NWB files are retained separately.

### Use an existing stage output

By default, the launcher automatically identifies the required input using your project directory and unit ID.

To provide an existing bundle from another project:

```bash
bash scripts/run_nersc.sh sorting \
    recording_01 \
    /absolute/path/to/recording_01.prepared
```

The general syntax is:

```bash
bash scripts/run_nersc.sh STAGE UNIT_ID INPUT_DIRECTORY
```

Keep the unit ID consistent with the input bundle.

For additional information, see:

- [Scientific stages](docs/SCIENTIFIC_STAGES.md)
- [Process settings](docs/MODULAR_PROCESSES.md)
- [Portable output bundles](docs/PORTABLE_BUNDLES.md)

### Run a stage interactively

For testing, debugging or monitoring a stage directly,
you can use an interactive NERSC allocation instead
of submitting a batch job.

From the repository root:

```bash
source run_config.env

salloc --account="$NERSC_CPU_ACCOUNT" \
    --constraint=cpu \
    --qos=shared_interactive \
    --nodes=1 \
    --cpus-per-task="$NERSC_CPUS" \
    --mem="$NERSC_MEM" \
    --time="$NERSC_TIME"
```

Once the compute node is allocated, run preprocessing:

```bash
SLURM_SUBMIT_DIR="$PWD" \
    bash scripts/submit_mea_pipeline_nersc_template.sh preprocessing
```

Replace `preprocessing` with `analysis`, `reporting`
or `export` to run another CPU stage, provided its
required input bundle is available.

For sorting or the complete pipeline, request a GPU
allocation instead:

```bash
salloc --account="$NERSC_GPU_ACCOUNT" \
    --constraint=gpu \
    --gpus=1 \
    --qos=interactive \
    --nodes=1 \
    --cpus-per-task="$NERSC_CPUS" \
    --mem="$NERSC_MEM" \
    --time="$NERSC_TIME"
```

For example, run spike sorting:

```bash
SLURM_SUBMIT_DIR="$PWD" \
    bash scripts/submit_mea_pipeline_nersc_template.sh sorting
```

When finished, release the interactive allocation:

```bash
exit
```

---

## Route 3: Maxwell HDF5 conversion

**Input:** Raw Maxwell recording

The Maxwell conversion workflow supports raw Maxwell recordings, including MaxOne and MaxTwo inputs.

```text
Raw Maxwell HDF5
  ↓
NWB conversion
  ↓
Verified converted recording
  ↓
Preprocessing
  ↓
Sorting
  ↓
Analysis
  ↓
Reporting
  ↓
Final NWB export
```

Users can perform conversion independently or continue with the scientific stages.

The conversion workflow requires Nextflow 26.04.6, which is separate from the Nextflow version used by the NWB workflows.

The dedicated NERSC conversion launcher is pending implementation and validation.

For the existing conversion interface and input configuration, see:

- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Complete raw and NWB workflow](docs/FULL_WORKFLOW.md)

Preserve the generated `units.json` manifest and conversion provenance when passing converted recordings to downstream stages.

---

## 3. Monitor your pipeline

### Check submitted jobs

```bash
squeue -u "$USER"
```

### Check job status and resource usage

```bash
sacct -j JOB_ID
```

### Monitor Nextflow progress

For example, to monitor preprocessing:

```bash
source run_config.env

tail -f \
    "$RESULTS_PATH/nextflow/preprocessing_${UNIT_ID}.log"
```

For the complete pipeline:

```bash
tail -f \
    "$RESULTS_PATH/nextflow/all_${UNIT_ID}.log"
```

Replace the stage name to monitor another stage.

The log becomes available after the job starts.

### SLURM logs

SLURM output and error files are stored in:

```text
$PROJECT_DIR/logs/
```

### Cancel a job

```bash
scancel JOB_ID
```

---

## 4. Locate your results

```bash
source run_config.env

ls "$RESULTS_PATH"
```

Results are organized by scientific stage:

```text
results/
├── preprocessing/
│   ├── artifacts/
│   └── bundles/
├── sorting/
│   ├── artifacts/
│   └── bundles/
├── analysis/
│   ├── artifacts/
│   └── bundles/
├── reporting/
│   ├── artifacts/
│   └── bundles/
├── export/
│   ├── artifacts/
│   └── bundles/
└── nextflow/
```

Each completed bundle contains the required data, metadata and provenance for the next stage.

Do not delete individual files from a bundle.

Nextflow also generates:

```text
nextflow/dag.html
nextflow/report.html
nextflow/timeline.html
nextflow/trace.txt
```

These summary files are overwritten by subsequent runs. Stage-specific Nextflow logs are stored separately.

Avoid running multiple workflows concurrently within the same project directory.

---

## 5. Resume an interrupted run

The launcher automatically enables Nextflow resume functionality.

To resume preprocessing, run the same command again:

```bash
bash scripts/run_nersc.sh preprocessing
```

To resume the complete pipeline:

```bash
bash scripts/run_nersc.sh all
```

Nextflow can reuse successfully cached tasks when their inputs, configuration and cached outputs remain unchanged.

Keep the Nextflow work directory and repository's Nextflow cache intact.

---

## 6. Scientific configuration

The NERSC launcher currently uses:

- Common median reference denoising
- Preprocessing without motion correction
- Kilosort4 without motion correction
- GPU execution for spike sorting
- SpikeInterface 0.103.2

Kilosort4 settings are stored in:

```text
scripts/params_no_motion.json
```

Review these settings before processing your experimental recordings.

For advanced scientific configuration, refer to:

- [Process settings](docs/MODULAR_PROCESSES.md)
- [Scientific stages](docs/SCIENTIFIC_STAGES.md)
- [Runtime container images](containers/README.md)

---

## 7. Troubleshooting

### Conda module not found

Load the currently available NERSC Conda module:

```bash
module load conda
```

If required, check the available versions:

```bash
module spider conda
```

### Nextflow not found

Run the setup script again:

```bash
bash scripts/setup_nersc.sh
```

### Job remains pending

Check the SLURM queue:

```bash
squeue -u "$USER"
```

A pending job may be waiting for computing resources or scheduling priority.

### Container image is being pulled

Nextflow requests the required Shifter images automatically.

Manual container downloads are not normally required.

### Input bundle not found

Verify that the preceding stage completed successfully and that the correct unit ID and project directory are configured.

### Insufficient memory or runtime

Adjust the resource settings in `run_config.env` and resubmit the stage.

### Storage

Intermediate bundles retain original recordings and scientific outputs. Ensure sufficient scratch storage is available.

Back up important results before deleting temporary data or before scratch data is purged.

---

## 8. Validation status

The original NERSC pipeline was validated on Perlmutter using Nextflow 23.08.0-edge, Java 17 and Kilosort4 GPU execution.

The modular NERSC launcher and independent scientific stages are undergoing validation.

The Maxwell conversion route requires separate NERSC validation.

---

## Additional documentation

- [Main pipeline README](README.md)
- [Scientific stages](docs/SCIENTIFIC_STAGES.md)
- [Maxwell conversion](docs/MAXWELL_CONVERSION.md)
- [Full workflow](docs/FULL_WORKFLOW.md)
- [Process settings](docs/MODULAR_PROCESSES.md)
- [Portable bundles](docs/PORTABLE_BUNDLES.md)
- [Container images](containers/README.md)
