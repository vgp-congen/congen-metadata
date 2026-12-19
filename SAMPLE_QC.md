# Sample QC

Each species directory has a `sample_qc.tsv` with one row per sample in `sample_sheet.csv`. It says whether the
sample passes sample QC, where the animal came from, and where it was collected. This document describes how those
values are decided. Each species' `sample_qc_evidence.md` shows how the methods applied to its samples, and its
`sample_qc/` folder holds the data they were applied to.

Sample QC is separate from validation. Validation checks that what is on GenomeArk matches what was run. Sample QC
asks whether a sample is usable for population genomics. A species can pass validation and have no usable samples,
for example when every sample is a DNA pool.

| Column | Method |
|---|---|
| `sample_id` | BioSample accession, as in `sample_sheet.csv` |
| `qc`, `qc_reason` | [Pass or fail](#pass-or-fail) |
| `sample_type` | [Sample type](#sample-type) |
| `latitude`, `longitude`, `location` | [Location](#location) |
| `notes` | [Notes](#notes) |

## Evidence

- **Pipeline QC output on GenomeArk.** For each sample:
  - read depth, mapping rate, properly paired reads and duplicate rate (`qc_report.tsv`);
  - genotype missingness (`individuals.imiss`), depth (`individuals.idepth`) and the inbreeding coefficient F
    (`individuals.het`);
  - pairwise KING kinship (`plink.king`);
  - whether the pipeline's genotype-missingness filter removed the sample (`plink.mindrem.id`, `plink.irem`).
- **QC reviews.** Each species is assigned to two reviewers, who work independently and cannot see each other's
  calls. The review tool shows the QC metrics, a PCA, KING kinship and the sample metadata. Reviewers mark samples
  *fail*, *duplicate*, *relative* or *flag* (questionable but kept), each with a written reason. The tool proposes calls
  from thresholds, which a reviewer can change, and a proposal counts only if the reviewer accepts it. The default
  thresholds are:

  | Proposes | Default threshold |
  |---|---|
  | fail | missingness > 0.5, read depth < 5, or mapped < 50% |
  | flag | missingness > 0.2, called depth < 5, mapped < 80%, or F < −0.1 |
  | duplicate | KING ≥ 0.354 |
  | relative | KING ≥ 0.177 |

- **NCBI records:**
  - SRA run metadata (library strategy, source, selection, name and layout, platform);
  - BioSample attributes;
  - BioProject titles and descriptions.
- **Papers** that produced the data, found through BioProject links and PubMed. They are read where the records leave
  a question open.

## Pass or fail

A sample fails if any of the four steps fails it. Steps 1–3 apply to every sample, and `qc_reason` lists every
reason that applies, joined with `; `. Step 4 applies only to samples that pass steps 1–3.

### 1. Pool-seq: `pool-seq`

A sample fails when its BioSample, its BioProject or the paper says the DNA comes from more than one individual.
Samples also fail when their names follow a pooled design that the paper describes.

Pools are often visible in the genetic data: strongly negative F, and kinship near 0.25 with many other samples. These
signals are used to look for pools, but never to call one on their own. Crosses, admixed individuals and F1s can show
the same pattern.

### 2. Non-WGS data: `non-WGS: <type>`

A sample fails when any of its runs is one of these:
- Hi-C or Chicago;
- RNA-seq;
- ATAC or another chromatin assay;
- methylation sequencing;
- reduced representation (RAD, GBS, amplicon or capture).

One such run is enough, because the pipeline combines all of a sample's runs.

SRA's library strategy is often wrong for these data, and many such runs are labelled WGS. So the call also uses
library names, BioSample and BioProject text, and the paper.

10x linked reads, mate pairs and samples sequenced for the reference genome are whole-genome data. They pass, with a
note.

### 3. QC problem: `QC fail: <problem (value)>`

A sample fails if either of these applies:
- the pipeline's missingness filter removed it;
- a finished review failed it.

A review's fail counts unless its reason is only about something handled elsewhere:
- pooling or the data type (steps 1 and 2);
- the animal's origin (sample type);
- relatedness;
- missing metadata;
- the sample being the reference-genome individual, or the only sample in its BioProject.

A reason that mentions any data-quality problem counts, even when it also names something else. Data-quality problems
include depth, mapping rate, proper pairs, duplicate rate, missingness, heterozygosity, PCA position and admixture.

Each problem is given with the sample's value from the QC output, for example `low mapping rate (61%)`.

### 4. Duplicates: `duplicate of <sample_id> (KING k)`

This step compares only the samples still passing after steps 1 to 3. A sample that has already failed is not
paired with anything here, so a passing sample with high kinship to it gets no duplicate call or note.

Two samples are treated as the same animal in either of these cases:
- **Kinship ≥ 0.49.**
- **Kinship > 0.354, and the records name one animal.** Any of these counts:
  - the same ToLID, specimen ID, subject ID or "derived from" sample;
  - the same individual or voucher ID;
  - an identical sample name, title or isolate;
  - a shared library name;
  - a shared identifier within the names, such as `AN02_fin` and `AN02_skin`;
  - names that differ only by a trailing number, such as `YFTg_1` and `YFTg_2`.

  Two limits apply to the names, library names and identifiers in this list:
  - it counts only if no other sample of the species outside the related set carries the same value;
  - names that describe a relationship (parent, offspring, sibling, family, trio, F1 and the like) don't count unless an
    ID field also matches.

Samples linked by these pairs form a duplicate set. In each set the sample with the highest read depth passes, and
the others fail.

**Possible duplicates.** A pair with kinship from 0.354 to 0.49 and no such record evidence is a *possible duplicate*.
Both samples pass, and each gets the note `possible duplicate of <sample_id> (KING k)`. Kinship in this range cannot
tell one animal sampled twice from parent and offspring:
- pairs whose records name one animal sit at 0.37–0.50;
- pairs named as parent and offspring sit at 0.30–0.415.

First-degree relatives are kept in these data, so calling such a pair a duplicate could drop a real animal.

**Not duplicates.** When review of the records shows that a pair is two animals, the pair is left out of this step.
That means distinct ToLIDs, specimen IDs or collection dates. The species' evidence file records the decision.

Reviewers' duplicate calls are not used. Relatedness is not part of sample QC. The full KING matrix is in
`sample_qc/genomeark/plink.king`.

## Sample type

`sample_type` records where the animal came from. It is taken from the written record:
- BioSample attributes such as isolation source, breed, strain or description;
- the BioProject description;
- the paper, where those leave it open.

Genetic data are not used. Types are assigned to groups of samples, usually a BioProject and sometimes a set of
samples within one. The evidence file gives the evidence and its source for every group.

| Value | The records say |
|---|---|
| `wild` | The animal was sampled from a free-living population |
| `cross/hybrid` | A deliberate cross between lines or populations |
| `natural hybrid` | A hybrid between species, occurring in the wild |
| `domesticated` | A domestic breed or farmed line |
| `hatchery/farmed stock` | Hatchery, aquaculture or farm stock |
| `captive breeding` | Born in a zoo, a breeding programme or a captive colony |
| `captive, origin unknown` | Held in captivity, with no record of where it came from |
| `lab strain/research colony` | A laboratory line or research colony |
| `ornamental/pet trade` | An ornamental or pet-trade line |
| `introduced/feral` | An introduced or feral population |
| `other species` | The animal is a different species |
| `unknown` | Nothing says where the animal came from |

`(possible)` after a value means the evidence points that way but does not state it.

In a species README, **wild** counts `wild` and `wild (possible)` among the samples that pass: the samples the
evidence says are wild, or probably wild. A `(possible)` non-wild type, such as `hatchery/farmed stock (possible)`,
does not count as wild.

## Location

**`latitude` and `longitude`** are decimal degrees taken only from the sample's own BioSample record. They come from
the first of these that the record has:
1. `lat_lon`;
2. separate latitude and longitude fields;
3. coordinates at the end of `geo_loc_name`;
4. coordinates given as `birth location`. These are read latitude first, unless only the other order is valid.

**`location`** is a place name. It comes from the first of these that the sample's record has:
1. `geo_loc_name`;
2. country or sea, with region and locality;
3. country;
4. `birth location`, unless it holds only coordinates or a word such as "wild";
5. a place named in the BioSample title.

If the record has none, `location` is the place the BioProject or the paper gives for the sample's group. That
includes site codes in sample names that the paper defines. The evidence file says where each group's location comes
from. Tracking positions, such as summer and winter coordinates of a tagged bird, are not used.

**Conflicts.** A sample's records can give its collection location more than once. The sample gets the note
`location conflict: <value> vs <value>` when either of these holds:
- two sets of coordinates are more than 1 km apart;
- two place values name different countries, or localities with no word in common.

A sea and a country, such as "Mediterranean Sea" and "Greece", are not a conflict. `latitude`, `longitude` and
`location` still take the first value in the order above, and the evidence file lists every conflict. Birth location
is not compared with the collection location, since an animal can be born in one place and sampled in another.
Coordinates are not checked against place names.

## Notes

`notes` holds any of the following, joined with `; `:

| Note | Meaning |
|---|---|
| `10x`, `mate pair` | The sample's data type, from [step 2](#2-non-wgs-data-non-wgs-type) |
| `genome sample` | The sample was sequenced for the species' reference genome: its records carry the reference assembly's ToLID, its BioSample says so, or a review identified it |
| `possible duplicate of <sample_id> (KING k)` | From [step 4](#4-duplicates-duplicate-of-sample_id-king-k) |
| `location conflict: <value> vs <value>` | The records give two collection locations that disagree. See [Location](#location) |
| `data use: pre-publication release` or `data use: publication embargo` | The BioProject or a review says the data carry use conditions |
| Record details | Details that bear on the sample type, such as `recorded subspecies: …` or `DNA from cultured cells` |
| `flag: <problem>` | A reviewer flagged the sample as questionable but did not fail it, or the Decision log kept a sample a reviewer failed and recorded the problem as a flag. QC problems are given with the sample's value |

## Species note

When review finds a problem with a species' data as a whole, such as a run that needs redoing, a person writes a short
note on the species. It is kept in `sample_qc_note.md`, shown at the top of `sample_qc_evidence.md` and as a warning
in the species README, and logged in the Decision log.

## Judgment calls

Everything above that follows directly from the records and the QC output is applied as stated and not logged. Three
kinds of call need judgment:
- the sample type of each group of samples;
- any departure from these methods on review, such as a pair ruled not to be duplicates;
- a species note.

These calls are made with a large language model, Claude Opus 5.5 (Anthropic), combined with human review. Claude reads
the records and papers and proposes each call with the evidence it rests on. A person then reviews the species'
evidence file, one species at a time, and confirms, changes or adds calls. Claude also searched the records and papers
for the evidence behind steps 1 and 2, which the evidence file shows.

Each judgment call has an entry in the Decision log at the end of the species' `sample_qc_evidence.md`. The entry
gives the date, the decision, the evidence and who made the call:

| Label | Meaning |
|---|---|
| *Claude* | Made by Claude |
| *human* | Made by a person |
| *Claude-proposed, human-confirmed* | Proposed by Claude and confirmed by a person |

## Files in each species directory

| File | What it is |
|---|---|
| `sample_qc.tsv` | One row per sample. Tab-separated, LF line endings |
| `sample_qc_evidence.md` | For each sample: why it failed, and what its sample type and location rest on. Also the QC flags, the sources, and the log of judgment calls |
| `sample_qc_note.md` | Only when there is a [species note](#species-note): the note, one short paragraph |
| `sample_qc/reviews.json` | The finished QC reviews used. Reviewers are relabelled `reviewer 1`, `reviewer 2` and so on within the species, and times are cut to dates. Calls, reasons and settings are unchanged |
| `sample_qc/runs.tsv` | SRA run metadata for the sheet's runs |
| `sample_qc/biosamples.tsv` | BioSample attributes as published, one row per sample and attribute |
| `sample_qc/bioprojects.tsv` | The contributing BioProjects: title, description, linked PubMed records, papers consulted |
| `sample_qc/genomeark/` | Byte-identical copies of the GenomeArk QC files listed under [Evidence](#evidence), plus `plink.king.id` and `plink.fam` |
| `sample_qc/sources.json` | For each copied file: size, md5, sha256 and GenomeArk ETag. Also when the NCBI records were fetched, and the commits of congen-metadata and the review tool used |

## Checking for changes

`sample_qc/sources.json` records the GenomeArk ETag of every copied QC file, and the species' `dataset.json` records
the current ETags. If the two differ, GenomeArk's QC files have changed since the sample QC was made. The copies in
`sample_qc/genomeark/` show what the files were.
