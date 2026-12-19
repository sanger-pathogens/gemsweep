# gemsweep

[![Nextflow](https://img.shields.io/badge/nextflow%20DSL2-%E2%89%A521.04.0-23aa62.svg?labelColor=000000)](https://www.nextflow.io/)
[![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/)
[![run with singularity](https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000)](https://sylabs.io/docs/)

[[_TOC_]]

## Pipeline overview

This workflow deconvolutes mixed read sets (e.g. plate sweep sequencing data, shotgun metagenomic data) and resolves these into strain-level resolution bins. At its core it implements pseudoalignment of reads to a curated set of grouped references, mSWEEP to estimate relative abundances of each group and mGEMS to bin reads by group.

Indexing references with Themisto and clustering are optionally automated, however if you have an index and a biologically meaningful grouping you may provide these and skip some computation.

NOTE: Themisto2 is now used for indexing and pseudoalignment by default in the pipeline. For backwards compatibilty if required (e.g. when reusing a prebuilt index) set the new `--pseudoaligner` option to `themisto`.

Additionally, for large reference datasets with significant redundancy we offer a reference refinement option. This involves subsetting references to a configurable number of maximally distant representatives from the clusters — to conserve some within-cluster diversity whilst reducing compute demands.

![workflow diagram](assets/gemsweep_release_1.0.0-beta_main_diagram.png)

Finally, we offer an **experimental** feature in which reference genomes can instead be automatically selected by setting `--ref_mode autoselect`. Only reads need to be provided; these will be queried using Sylph against GTDB to select appropriate genomes. This is still under development but feel free to try it out.

![workflow diagram](assets/gemsweep_release_1.0.0-beta_autoselect_diagram.png)

> 💡 To explore how your chosen parameters will affect how the pipeline will run, please take a look at the [Interactive Pipeline Diagram](https://sanger-pathogens.github.io/gemsweep/).

View the poster summary of this project presented at ISCB-UK 2026 [here](assets/ISCB_2026_gemsweep_poster.pdf).

## Usage

### Quickstart

#### From source code

1. Clone this repository (including submodules):

   ```bash
   git clone --recurse-submodules <repo-url>
   cd gemsweep
   ```

2. To run with `docker`, use the `-profile docker` option:

   ```bash
   nextflow run main.nf \
       -profile docker \
       --manifest manifest.csv \
       --ref_mode full \
       --references references.txt \
       --outdir my_output
   ```

   Other profiles are also supported (`singularity`).  
   :warning: If no profile is specified the pipeline will run with a Sanger HPC-specific configuration. This pipeline's default settings are optimised for the Sanger HPC, including use of temp storage. To run on other systems please configure the parameters appropriately.

3. Once the run has finished successfully and you have inspected the output, clean up intermediate files. The `work/` directory and `.nextflow.log` are useful for troubleshooting — do not delete them until you are satisfied the outputs are correct:

   ```bash
   rm -rf work .nextflow*
   ```

   Alternatively, use `nextflow clean` for more fine-grained control over which runs and intermediate files are removed.

#### Using on the Sanger farm

First load the pipeline module:

```bash
module load gemsweep
```

Then run on the command line with `gemsweep <options>`. For instance, to see a help message:

```bash
gemsweep --help
```

Submit to LSF:

```bash
bsub -o output.o -e error.e -q oversubscribed -R "select[mem>4000] rusage[mem=4000]" -M4000 \
    gemsweep \
        --manifest manifest.csv \
        --ref_mode full \
        --references references.txt \
        --outdir my_output
```

### Input

#### Manifest (`--manifest`)

A CSV file with the required header `ID,R1,R2`, containing per-sample paths to paired `.fastq.gz` files:

```
ID,R1,R2
sampleA,/path/to/sampleA_1.fastq.gz,/path/to/sampleA_2.fastq.gz
sampleB,/path/to/sampleB_1.fastq.gz,/path/to/sampleB_2.fastq.gz
```

#### Generating a manifest

**Sanger users:** the [manifest_generator](https://gitlab.internal.sanger.ac.uk/sanger-pathogens/pipelines/manifest_generator/) tool can generate a compatible `ID,R1,R2` manifest from a directory of FASTQ files or from iRODS.

#### Other input modes

This pipeline supports additional input modes via the `mixed_input` sub-workflow — these can be combined in a single run:

- **iRODS** (Sanger internal) — specify `--studyid`, `--runid`, `--laneid`, and/or `--plexid` on the command line; at least `--studyid` or `--runid` is required. A batch CSV of multiple iRODS searches can be supplied via `--manifest_of_lanes`. Requires an active iRODS session (`iinit`).
- **ENA download** — supply a file of ENA accession IDs via `--manifest_ena`. Set `--accession_type` to `run` (default), `sample`, or `study`.
- **Directory scan** — provide a path to a directory of FASTQ files via `--manifest_from_dir`. Use `--fastq_validation` (`strict`/`relaxed`, default: `strict`) and `--max_depth` (default: `0`) to control discovery.

For more detail, see the [mixed_input README](https://gitlab.internal.sanger.ac.uk/sanger-pathogens/pipelines/assorted-sub-workflows/-/blob/main/mixed_input/README.md).

#### References

References can be prepared as per the choice of reference mode (`--ref_mode`). Compatible inputs and parameters for each mode:

| Reference mode | Required params                    | Description                                                                                                                                                                                                                                         |
| -------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index`        | `--themisto_index`, `--ref_groups` | The supplied index and reference groupings are validated and used directly. The group file must be in the same positional order as the references used when the index was built. Ensure `--pseudoaligner` matches the tool used to build the index. |
| `full`         | `--references`                     | All references are clustered (with the tool indicated by `--cluster_dist`) and indexed. No de-replication is applied.                                                                                                                               |
| `refine`       | `--references`                     | References are clustered and each cluster is de-replicated to at most `--representatives` maximally-distant genomes before indexing. Only compatible with `--cluster_dist core_acc`.                                                                |
| `autoselect`   | N/A                                | **Experimental.** References are not supplied; they are derived by querying reads against GTDB using Sylph. Reference refinement is always applied. In autoselect mode, clustering is always done with PopPUNK; `--cluster_dist` has no effect.     |

> **⚠ Experimental feature — autoselection** `BETA`
>
> The autoselection feature is still **under development** in this release. Currently clustering always uses PopPUNK which can fail for species with low representation in GTDB. Also, resource requirements can be high for some processes:
>
> 1. the `POPPUNK` process requires additional memory for _Escherichia coli_ due to especially high representation in GTDB
> 2. For diverse samples (i.e. many species present)`MSWEEP` may require significantly more memory allocation. As a rough guide a Toy Human Gut (CAMI dataset) sample with 113 species detected required ~320GB peak memory for mSWEEP.
>
> To allocate additional memory please see our documentation on configuring pipeline resources: https://github.com/sanger-pathogens/nextflow-commons/tree/master/configs#readme.

**Example file expected by `--references`**

A plain text file listing paths to reference genome FASTA files (one per line):

```
/path/to/reference1.fasta
/path/to/reference2.fasta
/path/to/reference3.fasta
/path/to/reference4.fasta
```

**Example file expected by `--ref_groups`**

A plain text file listing the groups the reference genomes are assigned to, one per line. For example if you wanted to provide the sequence types as groups, and references 1-3 are ST131 _E coli_ whilst 4 is ST73, you would provide the following as a text file:

```
ST131
ST131
ST131
ST73
```

The assignment is determined from the exact positional order being identical across the references and ref_groups files.

#### Caching in Autoselect Mode (recommended)

Across different samples containing the same species, reproducible representative reference genomes can be used by supplying a location to cache results (`--cache_dir`). This will also speed up the run as it avoids recomputing clusters on the same species for each sample it is detected in.

The cache will record what clustering methodology was used, the name of the sylph database used and how many representatives per cluster were selected. As well as caching between samples in the same pipeline run, you can reuse the same cache for future pipeline runs. If your clustering parameters are set the same it will reuse the computed reps, otherwise it will add an entry for the new representatives.

There is an option to supply a read-only cache, which can be useful where a centrally managed cache exists. The cache layout is identical but new entires will not be written if they do not exist. If you supply a read-only cache this will be checked first, before checking the `--cache_dir` and finally writing a new entry to the `--cache_dir` if none can be found for that species.

An example cache directory layout:

```
<cache_root>/                       # as supplied to --cache_dir or --read_only_cache_dir
  core_acc-bgmm-20_reps/            # dir name records the clustering parameters
    metadata.json                   # file record of the clustering parameters
    species/
      escherichia_coli/             # per species directories
        references.txt              # paths to selected reps
        groups.txt                  # group assignments for reps
        metadata.json               # records cache write details
```

### Output

Results are written to `--outdir` (default: `./results`):

```
results/
  ref_groups/                                        # ref_mode refine/autoselect only
    references.txt                                   # Representative references used for indexing
    groups.txt                                       # Reference-to-group assignments
  themisto/
    index.*                                          # Themisto index files (all modes except index)
    index_report.txt                                 # Themisto index statistics (all modes except index)
  clustering/
    <reference_ID>/
      <reference_ID>/*                               # Full PopPUNK output (if --publish_poppunk)
      groups.txt                                     # Reference group assignments (ref_mode full only)
  <sample_ID>/
    <sample_ID>_mSWEEP_abundances.txt               # mSWEEP relative abundance estimates
    <sample_ID>_mSWEEP_probs.tsv                    # mSWEEP read assignment probabilities
    mGEMS/
      <sample_ID>_<group>.fastq.gz                  # Binned reads per reference group
  sylph/                                             # ref_mode autoselect only
    combined_sylph_report.tsv                        # Combined Sylph query results across samples
    combined_sylph_filtered_report.tsv               # ANI/coverage-filtered Sylph profile
    taxon_refs/
      <taxon>.txt                                    # Reference lists per detected taxon
    taxon_group_ref_reports/
      <taxon_group>.tsv                              # Combined reference reports per taxon group
  <sample_ID>/sylph/                                 # ref_mode autoselect only
    <sample_ID>.paired.sylsp                         # Sylph sketch (if --save_sylph_sketches)
    <sample_ID>_sylph_profile.tsv                    # Per-sample Sylph query profile
```

#### Generate a manifest of binned reads

Note: The following instructions apply to anyone with a clone of this repo, users of the Sanger farm have the option to load and use the manifest_generator module instead if preferred.

To generate a manifest of binned reads for downstream analysis, use `generate_manifest.py` included in this repo via the assorted-sub-workflows submodule. After your run has completed (path relative to repo root):

```bash
mkdir mGEMs_bins_manifest
./assorted-sub-workflows/mixed_input/bin/generate_manifest.py \
  --input ./results \
  --output mGEMs_bins_manifest \
  --fastq_validation relaxed \
  --max_depth 2
```

- `--input`: path to your results directory (set by `--outdir`, default: `./results`)
- `--output`: output CSV manifest of all discovered FASTQs
- `--max_depth 2`: searches 2 subdirectory levels deep, capturing all mGEMS bins across samples

### Parameters

**General options**

| Option              | Type      | Default     | Description                                                                                   |
| ------------------- | --------- | ----------- | --------------------------------------------------------------------------------------------- |
| `--manifest`        | `path`    | `null`      | Input manifest CSV with header `ID,R1,R2` (required, unless using other `mixed_input` modes). |
| `--outdir`          | `path`    | `./results` | Directory where results are written.                                                          |
| `--monochrome_logs` | `boolean` | `false`     | Output logs in plain ASCII (disable coloured logging).                                        |

---

**Workflow options**

| Option            | Type      | Default | Description                                                                             |
| ----------------- | --------- | ------- | --------------------------------------------------------------------------------------- |
| `--ref_mode`      | `string`  | `null`  | Reference processing mode (required). Options: `index`, `full`, `refine`, `autoselect`. |
| `--ref_prep_only` | `boolean` | `false` | Run only reference preparation steps, skipping pseudoalignment to binning.              |

---

**References options**

| Option              | Type      | Default    | Description                                                                                                                                                                 |
| ------------------- | --------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--references`      | `path`    | `null`     | Text file with paths to reference FASTAs (one per line). Required for `full` and `refine` modes.                                                                            |
| `--representatives` | `integer` | `20`       | Maximum representatives per cluster (used when `--ref_mode` is `refine` or `autoselect`).                                                                                   |
| `--cluster_dist`    | `string`  | `core_acc` | Genomic distance which determines clustering workflow. Use core and accessory with PopPUNK; ANI with Sketchlib and igraph. Applies when `--ref_mode` is `full` or `refine`. |

---

**PopPUNK options**

| Option              | Type      | Default  | Description                                                          |
| ------------------- | --------- | -------- | -------------------------------------------------------------------- |
| `--poppunk_model`   | `string`  | `dbscan` | Clustering model. Options: `dbscan`, `bgmm`.                         |
| `--publish_poppunk` | `boolean` | `false`  | Publish full PopPUNK output, group assignments are always published. |

:warning: It is strongly recommended to leave `--publish_poppunk false` when using `--ref_mode autoselect` or `--ref_mode refine`. Outputs are generated on the full (non-dereplicated) genome set and can be very large.

---

**Sketchlib options** (when `--cluster_dist ani`)

| Option                | Type      | Default                | Description                                                                                                                                                 |
| --------------------- | --------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sketchlib_kstep`   | `string`  | `13,29,4`              | K-mer sizes for sketching in the format `start,stop,step`.                                                                                                  |
| `--ani_threshold`     | `float`   | `0.02`                 | Maximum ANI distance for clustering (0.02 clusters genomes sharing >98% ANI similarity).                                                                    |
| `--cluster_algorithm` | `string`  | `connected_components` | Community-finding algorithm. Options: `connected_components`, `leiden`, `louvain`, `walktrap`, `fastgreedy`, `label_propagation`, `infomap`, `eigenvector`. |
| `--cluster_strict`    | `boolean` | `false`                | Fail early if all genomes form a single cluster or are all singletons.                                                                                      |
| `--sketchlib_sketch_mem` | `int` | `1`                    | Memory (GB) to request initially for sketchlib sketching step.                                                                                                       |
| `--sketchlib_cluster_mem` | `int` | `8`                    | Memory (GB) to request initially for sketchlib clustering step.                                                                                                       |

---

**Pseudoalignment options**

| Option             | Type      | Default     | Description                                                                                                                                   |
| ------------------ | --------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `--pseudoaligner`  | `string`  | `themisto2` | Pseudoalignment tool. Options: `themisto`, `themisto2`. If providing a prebuilt index ensure this matches the tool used in the build.         |
| `--themisto_index` | `path`    | `null`      | Pre-built Themisto index prefix (without extensions). Used with `--ref_mode index`. Requires `--ref_groups`.                                  |
| `--themisto_k`     | `integer` | `31`        | K-mer size for index building and pseudoalignment. Options: `21`, `31`, `51`. Must match a pre-built index if `--themisto_index` is provided. |
| `--temp_dir`       | `path`    | `null`      | Custom temporary storage directory for index creation and pseudoalignment. Defaults to `/tmp`.                                                |
| `--temp_space`     | `integer` | `10000`     | Temporary storage (MB) to reserve (only applies when `/tmp` is used as the temporary storage directory).                                      |

---

**mSWEEP options**

| Option         | Type   | Default | Description                                                                              |
| -------------- | ------ | ------- | ---------------------------------------------------------------------------------------- |
| `--ref_groups` | `path` | `null`  | Grouped references text file (one line per reference). Required with `--ref_mode index`. |

---

**mGEMS options**

| Option              | Type      | Default  | Description                                                                    |
| ------------------- | --------- | -------- | ------------------------------------------------------------------------------ |
| `--get_assignments` | `boolean` | `false`  | Output the read assignment table used by mGEMS for binning.                    |
| `--min_abundance`   | `float`   | `0.0001` | Minimum relative abundance. Only groups exceeding this will have reads binned. |

---

**Reference autoselection options** (`--ref_mode autoselect`)

| Option                  | Type      | Default                                                  | Description                                                                                                                          |
| ----------------------- | --------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `--sylph_db`            | `path`    | `/data/pam/software/sylph/gtdb_full_r226.syldb`          | Pre-built Sylph database (`.syldb`).                                                                                                 |
| `--sylph_tax_metadata`  | `path`    | `/data/pam/software/sylph-tax/v1/gtdb_r226_metadata.tsv` | Sylph-tax metadata TSV.                                                                                                              |
| `--sylph_k`             | `integer` | `31`                                                     | K-mer size for Sylph sketching. Options: `21`, `31`.                                                                                 |
| `sylph_query_mem`       | `int`     | `120`                                                    | Amount of memory (in GB) to allocate for sylph query process initial run (doubles upon retry).                                       |
| `--sylph_min_ani`       | `float`   | `95`                                                     | Minimum ANI threshold for Sylph candidate selection.                                                                                 |
| `--sylph_min_cov`       | `float`   | `0.01`                                                   | Minimum coverage threshold for Sylph candidate selection.                                                                            |
| `--taxonomic_rank`      | `string`  | `species`                                                | Taxonomic rank by which to group references. Options: `domain`, `kingdom`, `phylum`, `class`, `order`, `family`, `genus`, `species`. |
| `--save_sylph_sketches` | `boolean` | `true`                                                   | Keep Sylph sketch files (`.sylsp`) in the output directory.                                                                          |
| `--pool_latin_taxa`     | `boolean` | `false`                                                  | Pool GTDB taxa with alphabet suffixes (e.g. `Escherichia_coli_E` → `Escherichia_coli`). See docs for caveats.                        |
| `--genome_id_to_file`   | `path`    | See schema                                               | TSV mapping GTDB genome IDs to local FASTA paths.                                                                                    |

---

**Autoselect Cache options**

| Option                  | Type   | Default | Description                                                                                                                                                                                                                                                                                                   |
| ----------------------- | ------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--cache_dir`           | `path` | `null`  | Path to an existing cache directory for autoselect mode, or the location at which to create one. Existing entries will be used for detected speices if the configuration matches. Entries will be added for detected species lacking already cached references. Prioritised over the `--read_only_cache_dir`. |
| `--read_only_cache_dir` | `path` | `null`  | Optional additional path to a cache directory for autoselect mode. New entries will not be written, but existing entries for detected species will be used where not available in the `--cache_dir`.                                                                                                          |

### Advanced usage

#### Reference preparation only

Use `--ref_prep_only true` to build a Themisto index and group assignments file without running pseudoalignment or binning. The outputs can then be reused in a subsequent run with `--ref_mode index`:

```bash
nextflow run main.nf \
    --ref_mode refine \
    --references references.txt \
    --ref_prep_only true \
    --outdir my_output
```

#### Pool latin taxa

Certain genus/species in GTDB are further divided by appended alphabet suffixes; for example, in GTDB r226, _Escherichia coli_ has 3 species-rank taxonomic groups: `Escherichia_coli`, `Escherichia_coli_E` and `Escherichia_coli_F`. Further explanation is available in the [GTDB documentation](https://gtdb.ecogenomic.org/faq#why-do-some-genus-and-species-names-end-with-an-alphabetic-suffix). If you wanted to consider these as one group you can use this advanced option. Note that:

a) generated groups are no longer compliant with GTDB taxonomic definitions, consider if this affects downstream

b) the size of the produced group may be considerably larger, for example at the genus level in GTDB release 232 `g__Clostridium` has 1607 genomes but all 34 GTDB genuses in `g__Clostridium*` total at 2931 genomes.

Note that not all taxa belonging to a "traditional" species might be pooled this way due to certain GTDB species being named differently; for instance in GTDB r232, a new species called `ECMA0423 sp047199055` has been created out of genomes previously classified as `Escherichia_coli`.

#### Deterministic clustering

The default value `--cluster_dist core_acc` means that a `poppunk` workflow is applied; see PopPUNK Options below to configure. Be aware this is a non-deterministic mode of clustering, developed to cluster single-species genome datasets to the strain level. If you want to re-use the same clusters generated in a previous run you would need to use `--ref_mode index`. Note that `--ref_mode autoselect` currently _only_ uses this poppunk-based clustering workflow, use caching to reuse clusters (see [Caching in Autoselect Mode](#caching-in-autoselect-mode-recommended)).

Alternatively ANI-based community-finding algorithms are available; using `--cluster_dist ani` instead invokes `sketchlib` to estimate ANI similarities followed by a choice of community-finding algorithms from the package `python-igraph`, including some deterministic algorithms. Deterministic methods include `connected_components` (default, also known as single-linkage clustering), `walktrap`, `fastgreedy` and `eigenvector`. Also available are the `louvain`, `leiden`, `infomap` and `label_propagation` methods.

#### Temporary storage

Themisto index creation requires substantial temporary disk space and the temp directory must be on the same filesystem as the compute node. On the Sanger HPC, scratch space is allocated automatically. On other systems, set `--temp_dir` to a path with sufficient capacity and adjust `--temp_space` accordingly.

### Dependencies

- Nextflow ≥ 22.03.0, < 26.04.0
- All software dependencies are containerised in publicly available Docker/Singularity images.
- For `autoselect` mode, Sylph/GTDB databases must be available (Sanger HPC defaults are pre-configured via `--sylph_db`, `--sylph_tax_metadata`, `--genome_id_to_file`).

## Software versions

| Software      | Version | Image                                                  |
| ------------- | ------- | ------------------------------------------------------ |
| Themisto      | 3.2.2   | `quay.io/sangerpathogens/themisto:3.2.2`               |
| GGCAT         | 2.2.0   | `quay.io/biocontainers/ggcat:2.2.0--hf1b6044_0`        |
| SBWT-rs-cli   | 0.2.0   | `quay.io/sangerpathogens/sbwt-rs-cli:0.2.0-25f33b7`    |
| Themisto2     | 0.1.0   | `quay.io/sangerpathogens/themisto2:0.1.0-ffb98e6-c1`   |
| mSWEEP        | 2.2.1   | `quay.io/biocontainers/msweep:2.2.1--h503566f_1`       |
| mGEMS         | 1.3.3   | `quay.io/biocontainers/mgems:1.3.3--h13024bc_2`        |
| PopPUNK       | 2.7.8   | `quay.io/biocontainers/poppunk:2.7.8--py310h4d0eb5b_0` |
| Sylph         | 0.8.1   | `quay.io/biocontainers/sylph:0.8.1--ha6fb395_0`        |
| pp-sketchlib  | 2.1.5   | `quay.io/sangerpathogens/pp-sketchlib-python:2.1.5-c1` |
| python-igraph | 1.0.0   | `quay.io/sangerpathogens/pp-sketchlib-python:2.1.5-c1` |

See `modules/` for pinned container versions.

## Troubleshooting

- **Memory and runtime errors**: Processes will automatically retry twice. Autoselect mode may require custom configuration - see [here](https://github.com/sanger-pathogens/nextflow-commons/tree/master/configs#readme) for more.
- **PopPUNK fails with too few references**: some species are underrepresented in GTDB; in `autoselect` mode these are skipped and will be absent from the final reference set.
- **Autoselect finds no candidates**: check that `--sylph_db` points to the correct Sylph database and that `--sylph_min_ani` / `--sylph_min_cov` thresholds are not too stringent.
- **Resuming a failed run**: add `-resume` to your command to restart from cached intermediate results. If running in autoselect mode use the same cache dir to re-use species representatives already computed.

For further help, check `.nextflow.log` and the per-process `.command.log` logs in the `work/` directory.

Sanger users may find [this page](https://ssg-confluence.internal.sanger.ac.uk/spaces/PaMI/pages/181078206/General+pipeline+info#Generalpipelineinfo-Troubleshootingafailedpipelinerunandsendingabugreport) useful for troubleshooting Nextflow pipeline runs.

## Issues and Contributions

**GitHub users:** if you find an issue with this pipeline, or would like to suggest an improvement, please log an issue or open a pull request on this repository.

**Sanger users:** if you need internal support, you can raise an issue on the PAM Freshservice portal: https://sanger.freshservice.com/support/catalog/items/426
