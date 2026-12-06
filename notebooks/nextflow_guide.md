# How to run Nextflow pipelines on the Apollo GPU Cluster

[Nextflow](https://www.nextflow.io/) is a workflow manager used by many bioinformatics pipelines, including the [nf-core](https://nf-co.re/) collection and tools such as BindCraft. This guide covers how to run Nextflow pipelines on the Apollo GPU cluster using the `runai` CLI.

:::{.callout-note}
**Confirmed working on Apollo:**

- Nextflow's `local` executor, including GPU-using steps
- GPU access via Run:ai's GPU fractioning, from inside a Nextflow-launched process
- Persistent storage for your Nextflow install and pipeline work directories, using your project's PVC

**Confirmed not working — see [What doesn't work](#what-doesnt-work-and-why) for why:**

- `-profile docker` / `-profile singularity` / `-profile apptainer`
- Nextflow's native `k8s` executor
:::

## How Nextflow fits the Apollo cluster model

Every workload on Apollo runs as a single container (a Kubernetes pod managed by Run:ai). There is no Docker daemon and no `sudo` inside that container (see [Docker image reference](docker_image_reference.html)), so anything that asks Nextflow to launch a further container per pipeline step has nothing to launch it with.

Nextflow's `local` executor works exactly as it would on any Linux machine: it runs each pipeline step as a plain process inside the one container your workload is already using. This is the executor to use on Apollo.

`-profile docker`, `-profile singularity` and `-profile apptainer` ask Nextflow to launch a separate container per step, so they don't work here, there's no container engine available inside a workload to do that with. Nextflow's native `k8s` executor, which asks the Kubernetes API to create one pod per step, is blocked too: your workload's Kubernetes service account does not have permission to create pods or jobs (confirmed: `403 Forbidden`). This is a deliberate permission boundary for a shared, multi-tenant cluster (see [User roles](runai_features.html#user-roles)), not something you can work around from inside a workload. If you have a genuine need for it, [contact the SIH team](https://sydney.au1.qualtrics.com/jfe/form/SV_5mXyhFZsPIwZDBs?SupportType=Platforms&Q_PopulateResponse={%22QID10%22:%224%22}) — granting it is an admin-only change, so allow some time for it to be arranged.

In practice, this is the same pattern already used by the [AlphaFold3 guide](alphafold3_guide.html), without calling it Nextflow: bake every tool your pipeline needs into one Docker image (see [Building and using a custom Docker image](build_docker_image.html)), then let Nextflow's local executor run each step as a plain process inside that one container. Split a CPU-only stage from a GPU stage into two separate `runai training submit` jobs if you want the GPU reserved only for the step that needs it, just as the AlphaFold3 guide splits alignment (CPU) from inference (GPU).

## Prerequisites

* The `runai` CLI installed and logged in, see the [CLI guide](CLI.html)
* Your default project set: `runai project set ${RUNAI_PROJECT}`
* Your project's PVC claim name, check with `runai pvc list -p ${RUNAI_PROJECT}` (the default is `exa-pvc-${RUNAI_PROJECT}`)

## Step 1: Install Nextflow once, onto your PVC

Every workload starts from a fresh container, so installing Nextflow into the image means reinstalling it on every run, unless you build a custom image (see [Step 4](#step-4-running-a-real-pipeline)). For a quick start, install the Nextflow binary onto your persistent PVC instead. Every future workload can then reuse it without reinstalling.

```bash
runai training submit nf-install \
  -p ${RUNAI_PROJECT} \
  --image sydneyinformaticshub/dgx-interactive-terminal \
  --image-pull-policy IfNotPresent \
  --cpu-core-request 1 --cpu-memory-request 2G \
  --user-group-source fromIdpToken \
  --existing-pvc "claimname=exa-pvc-${RUNAI_PROJECT},path=/scratch" \
  -c -- bash -c "mkdir -p /scratch/${RUNAI_PROJECT}/nextflow && cd /scratch/${RUNAI_PROJECT}/nextflow && curl -fsSL https://get.nextflow.io | bash && ./nextflow -version"
```

:::{.callout-important}
`--user-group-source fromIdpToken` sets the user and group IDs inside the container from your identity provider, the same as the terminal workload example in the [CLI guide](CLI.html#example-running-a-gpu-workflow-using-the-cli). Without it, the job runs as a user that cannot write to your PVC, and this install (and every later step) fails with `Permission denied`.
:::

Watch it and confirm it finished:

```bash
runai training logs nf-install -f -p ${RUNAI_PROJECT}
runai training list -p ${RUNAI_PROJECT}
```

Once it shows **Completed**, delete the job. The `nextflow` binary itself stays behind on your PVC:

```bash
runai training delete nf-install -p ${RUNAI_PROJECT}
```

## Step 2: Smoke test, CPU only

Confirm the local executor runs correctly using Nextflow's own built-in demo pipeline:

```bash
runai training submit nf-hello \
  -p ${RUNAI_PROJECT} \
  --image sydneyinformaticshub/dgx-interactive-terminal \
  --image-pull-policy IfNotPresent \
  --cpu-core-request 1 --cpu-memory-request 2G \
  --user-group-source fromIdpToken \
  --existing-pvc "claimname=exa-pvc-${RUNAI_PROJECT},path=/scratch" \
  -c -- bash -c "cd /scratch/${RUNAI_PROJECT}/nextflow && ./nextflow run hello"
```

```bash
runai training logs nf-hello -f -p ${RUNAI_PROJECT}
```

A successful run ends with four `sayHello` tasks completing and printing a greeting in four languages:

```
executor >  local (4)
Ciao world!

Hola world!

Bonjour world!

Hello world!
```

This confirms Nextflow can schedule and run local processes inside a Run:ai workload. Clean up with `runai training delete nf-hello -p ${RUNAI_PROJECT}`.

## Step 3: Smoke test, GPU passthrough

Confirm the GPU is visible to a process launched by Nextflow, not just to the outer container. Create a tiny test pipeline on your PVC, for example from a terminal in a JupyterLab session (see the [Jupyter Lab tutorial](jupyter_tutorial.html)):

```bash
mkdir -p /scratch/${RUNAI_PROJECT}/nextflow
cat > /scratch/${RUNAI_PROJECT}/nextflow/gpu_test.nf << 'EOF'
process GPU_CHECK {
    output:
    stdout
    script:
    """
    nvidia-smi --query-gpu=name,memory.total,memory.used --format=csv
    """
}
workflow {
    GPU_CHECK() | view
}
EOF
```

Submit it requesting a fraction of a GPU. `--gpu-portion-request 0.1` reserves 10% of one H200 (~14 GB), the same as the `small-fraction` compute resource used in the [Jupyter Lab tutorial](jupyter_tutorial.html#step-2-configure-the-workload-from-scratch):

```bash
runai training submit nf-gpu-test \
  -p ${RUNAI_PROJECT} \
  --image sydneyinformaticshub/dgx-interactive-terminal \
  --image-pull-policy IfNotPresent \
  --gpu-portion-request 0.1 \
  --cpu-core-request 1 --cpu-memory-request 2G \
  --user-group-source fromIdpToken \
  --existing-pvc "claimname=exa-pvc-${RUNAI_PROJECT},path=/scratch" \
  -c -- bash -c "cd /scratch/${RUNAI_PROJECT}/nextflow && ./nextflow run gpu_test.nf"
```

A successful run's logs show your GPU model and a memory ceiling matching your requested fraction:

```
name, memory.total [MiB], memory.used [MiB]
NVIDIA H200, 14378 MiB, 0 MiB
```

If this works, any GPU-using tool your pipeline calls (for example a Python script using `torch` or `jax`) will see the GPU the same way, as long as that tool is installed directly in the workload's own image or environment, not inside a further `docker run` or `singularity exec`. Clean up with `runai training delete nf-gpu-test -p ${RUNAI_PROJECT}`.

## Step 4: Running a real pipeline

Whether this is a quick adjustment or more work depends on how your pipeline packages its tools.

::::{.panel-tabset}

## One all-in-one image (e.g. BindCraft-style pipelines)

If your pipeline already ships a single Docker image containing every tool it needs (check its documentation for one `docker pull <image>` command rather than several), this is the easy case:

1. Use that image directly as your workload's `--image`.
2. Install Nextflow into it too, either by following [Building and using a custom Docker image](build_docker_image.html) with that image as your `FROM` base, or by installing it onto your PVC as in [Step 1](#step-1-install-nextflow-once-onto-your-pvc) and reusing it.
3. Tell Nextflow not to launch any further containers, since the container you're already in has everything the pipeline needs. Add this to your `nextflow.config` (or pass it as a separate `-c` file):

```groovy
process.container = null
docker.enabled = false
singularity.enabled = false
```

4. Don't pass `-profile docker`, `-profile singularity`, etc. on the command line, just `-profile standard` or no `-profile` flag at all.
5. Submit as a `runai training` job as in Steps 2–3, requesting `--gpu-portion-request` (or `--gpu-devices-request`) only for the GPU-using stage of the pipeline, and plain CPU resources for everything before and after it. Split into separate `runai training submit` jobs where the pipeline's own documentation suggests a natural split point, for example an alignment or search stage before a prediction stage.

## One container per pipeline step (most nf-core pipelines, e.g. proteinfold)

Most nf-core pipelines assign a different container to each process or module, so there is no single image to drop in for `--image`. Two options:

* **Narrowest fix:** bake only the specific tools your run actually needs into one custom image (check `-profile test` or your actual samplesheet to see which modules will run), then follow the "one all-in-one image" path above. This works well if you only need a handful of the pipeline's modules.
* **Full fix (untested on Apollo):** the nodes have unprivileged user namespaces enabled (`unprivileged_userns_clone=1`), which is what [Apptainer](https://apptainer.org/)/Singularity needs to run containers without root. Apptainer is not present in the standard SIH images, but could potentially be compiled into a custom image's `Dockerfile` (which does have `sudo` at build time, see [Building and using a custom Docker image](build_docker_image.html)) to let the pipeline's `-profile apptainer` work largely unmodified. We have not tried this end to end, so treat it as a starting point for experimentation rather than a guarantee.

If you try the full-fix path and get it working, please [let us know](https://sydney.au1.qualtrics.com/jfe/form/SV_5mXyhFZsPIwZDBs?SupportType=Platforms&Q_PopulateResponse={%22QID10%22:%224%22}) so this guide can be updated.

::::

:::{.callout-tip}
Found this guide helpful, or noticed something missing? [Share your feedback](https://sydney.au1.qualtrics.com/jfe/form/SV_5mXyhFZsPIwZDBs?SupportType=Platforms&Q_PopulateResponse={%22QID10%22:%224%22}).
:::

## What doesn't work (and why)

| Nextflow feature | Status on Apollo | Why |
|---|---|---|
| `local` executor | Works | Runs each step as a process inside your workload's own container |
| GPU access (CUDA tools, `nvidia-smi`, etc.) | Works | Confirmed via Run:ai GPU fractioning, the same as any other GPU workload |
| `-profile docker` | Fails | No Docker daemon inside a workload container, and `sudo` is disabled |
| `-profile singularity` / `-profile apptainer` | Fails, untested workaround exists | No Apptainer/Singularity binary in the standard SIH images, see [Step 4](#step-4-running-a-real-pipeline) for a possible custom-image fix |
| `k8s` executor (`process.executor = 'k8s'`) | Fails, `403 Forbidden` creating a job | Your workload's service account cannot create Kubernetes pods or jobs on the shared cluster, contact SIH if you need this changed |

## Command reference

:::{.callout-note collapse="true"}
## runai training submit flags used in this guide

| Flag | Purpose |
|------|---------|
| `-p` | Your Run:ai project |
| `--image` | The container image for the job, use your pipeline's all-in-one image, or an SIH base image, as appropriate |
| `--image-pull-policy IfNotPresent` | Reuses a locally cached image instead of re-downloading on every run |
| `-c` | Allows a custom command after `--`, overriding the image's entrypoint |
| `--cpu-core-request` / `--cpu-memory-request` | CPU cores and RAM reserved for the job |
| `--gpu-portion-request` | Fraction of one GPU to allocate (e.g. `0.1` = ~14 GB on an H200); use `--gpu-devices-request` for whole GPUs |
| `--user-group-source fromIdpToken` | Sets the container's user and group IDs from your identity, required to read and write your PVC correctly |
| `--existing-pvc` | Mounts your project's persistent storage, format `claimname=<pvc-name>,path=<mount-path>` |
:::

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `mktemp: ... Permission denied` during the Nextflow install | Installing into a read-only directory (e.g. `/`) | `cd` into your PVC mount (e.g. `/scratch/${RUNAI_PROJECT}/...`) before running the install script |
| `Permission denied` writing to your PVC | Missing `--user-group-source fromIdpToken` | Add that flag to the `runai training submit` command |
| `Error gpu_test.nf:N:M: ... is not defined` / script compilation errors | A `$variable` inside a Nextflow `script:` block was interpreted as a Nextflow/Groovy variable instead of a literal shell variable | Escape it as `\$variable`, or avoid shell variables in the script block for a quick smoke test |
| `Missing container image for process` with `process.executor = 'k8s'` | The `k8s` executor requires a `container` directive on every process | Not worth fixing, see [What doesn't work](#what-doesnt-work-and-why): this executor is blocked by RBAC regardless |
| `jobs.batch is forbidden ... cannot create resource "jobs"` (`403`) | Nextflow's `k8s` executor needs pod/job-create permission your workload's service account doesn't have | Use the `local` executor instead (see [Step 4](#step-4-running-a-real-pipeline)); this isn't self-serviceable from inside a workload |
| Workload stuck in `Pending` | No free GPU slot matching your request | Check `runai training describe <job-name> -p ${RUNAI_PROJECT}` or the Run:ai web interface for queue status |

## Coming soon

- **Shared tool images** for common nf-core pipelines, removing the need to build your own in [Step 4](#step-4-running-a-real-pipeline)
- **Apptainer support**, if the full-fix path above proves workable
