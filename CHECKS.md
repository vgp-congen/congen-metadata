# Validation checks

Every finding in a `VALIDATION.md` carries an ID. This is what they mean.

Generated from congen-metadata-tools 0.5.1; 43 checks.

Severities:

- **error** — a defect: do not rely on this metadata until it is resolved
- **warn** — worth attention, but not disqualifying
- **info** — recorded for reference; no action implied

A check may also be *skipped*, which means its inputs were unavailable —
most often because the species has no published data yet. A skipped check
is not a pass; the report says how many were skipped and why.

## Repository self-consistency

### R001

**error** — config.yaml parses and has the required keys

### R002

**error** — reference.source is an accession, URL or path

### R003

**warn** — reference.name looks like a species name

snpArcher stages the reference as ``results/reference/<name>.fa.gz``.

An accession there means the staged file is named after the accession rather than the species, which is legal but makes the BAM provenance harder to read and breaks the `F006` cross-check.

### R010

**error** — sample_sheet.csv parses with the required columns

Structural problems the sheet loader found.

Covers a missing or unreadable file, absent required columns, rows with too few fields, an empty ``sample_id``, an unrecognized ``input_type``, and a genuinely repeated ``(sample_id, input)`` pair. A blank row is reported here too, but only as a note.

### R013

**error** — srr inputs are SRA run or experiment accessions

### R015

**warn** — inputs are not local filesystem paths

A path on someone's cluster cannot be re-fetched by anyone else.

The run is not reproducible from the sheet alone: whoever repeats it needs the original filesystem. Usually a sign that reads were recovered locally rather than pulled from SRA.

### R016

**warn** — sample_id values are BioSample accessions

### R017

**error** — srr inputs identify exactly one run each

An experiment holding several runs does not say which reads were used.

Error when it expands to more than one run — that is a genuine ambiguity about what was analysed. Informational when it expands to exactly one, which is the case for all 42 experiment accessions in `birds/anser-anser`: worth recording as an imprecise way to name a run, not worth blocking on.

### R020

**warn** — README.txt accession matches the config

GCA in one and GCF in the other is the same assembly, so it agrees.

### R022

**error** — the species directory has a README.txt

The repo `README.txt` is the bioproject list, and so every citation.

Only the repo copy counts. Whether GenomeArk publishes one is irrelevant: the published copy is downstream of this one, and without this one `E002`/`E003` have nothing to check the sheet against.

Fires for unpublished species too. The bioprojects come from the sample sheet, so writing the README does not wait on the data.

## Publication on GenomeArk

### G001

**error** — the accession has a prefix on GenomeArk

### G010

**warn** — vcfs/raw.vcf.gz is present

A warning, not an error: an incomplete upload may be mid-flight.

The tool cannot know whether a publication was supposed to have finished, so calling it an error overclaims. It stays a finding because an upload that started and stopped is worth surfacing, and the status block explains the rest.

### G011

**error** — a published VCF has a .tbi or .csi index

At least one VCF can be queried by region.

Either index form is acceptable, and either VCF may carry it. snpArcher's long-contig mode indexes with CSI, because tabix cannot address positions past 2^29 bp, and publishes only ``filtered.vcf.gz.csi`` — an unindexed ``raw.vcf.gz`` alongside it is expected, not a defect.

Presence is all that can honestly be checked. An earlier version also compared LastModified, but S3 timestamps record upload order, not generation order: hirundo-rustica's index is stamped one second before its VCF simply because that is the order they were pushed.

### G012

**error** — bams/ is not empty

### G013

**error** — every BAM has an index

### G014

**error** — no zero-byte data objects

## Sample identity

### S001

**error** — sheet samples == VCF samples

The sheet and the published VCF must name the same biosamples.

A disagreement means one of them is stale, and which is not derivable from the artifacts — see the note above.

### S002

**error** — sheet samples == published BAMs

Only meaningful once the publication is complete.

During a partial upload the BAM set is by definition not final, so comparing it to the sheet measures how far the upload got rather than whether the metadata is right. `grus-americana` — 57 samples in the sheet, 42 BAMs published, no VCF — is exactly that case, and this check reported it as a metadata mismatch until the status model existed to distinguish the two.

### S003

**error** — VCF samples == published BAMs

### S004

**error** — each BAM's @RG SM matches its filename

### S005

**warn** — qc/individuals.samps.txt agrees with the VCF

### S006

**warn** — the published sample sheet matches the repo copy

Catches upload drift — but note it cannot catch a shared error.

For `anser-albifrons` the published copy is byte-identical to the repo sheet and both disagree with the VCF, which is exactly why this is a warning and S001 is the error.

### S007

**warn** — @RG LB agrees with library_id where the sheet declares it

## Reference identity and canonicality

### F001

**error** — every VCF contig exists in the declared assembly

### F002

**error** — VCF contig lengths match the assembly

The real wrong-genome detector.

A different assembly of the same species reuses naming conventions but not sequence lengths.

### F003

**error** — contig names use one consistent naming scheme

### F004

**error** — BAM @SQ matches the VCF contigs

### F005

**error** — all BAMs share one @SQ list

Note the sample size: by default only a few BAMs are read.

A clean result therefore means "the BAMs examined agree", which the finding says explicitly rather than implying it covered all of them.

### F006

**warn** — the BAM's bwa command line names reference.name

### F008

**warn** — qc/contig_map.tsv agrees with the VCF contigs

### F009

**warn** — assembly sequences absent from the VCF

The permissive direction of the name comparison.

Warns above the threshold, informs below it, so the ordinary case of a few dropped short scaffolds stays quiet without hiding a reference that is missing a real fraction of the genome.

### F011

**warn** — no whole assembled molecule is absent from the VCF

More sensitive than F009, at any fraction.

A missing unplaced scaffold is unremarkable; a missing chromosome is not, however small it is.

### F020

**error** — reference.source is an accession a VGP list gives for the species

The config names an accession neither VGP list accepts.

Exact matches only: a different version of a listed accession, or the GCA/GCF counterpart of one the lists do not name, is still a mismatch. Accepting those would mean guessing which assembly the lists meant.

### F022

**error** — the species is in the VGP reference list

Every congen species is by definition a VGP species.

An error rather than a warning, even though it fires on nothing today: all 79 species resolve. If it ever fires, either the list is stale or the species does not belong in the corpus, and both want attention rather than a line in the warnings.

### F023

**warn** — the VGP species name agrees with the directory and reference.name

### F024

**warn** — the assembly's NCBI taxid matches the VGP list

The VGP list's `QID` column holds NCBI taxonomy IDs, not Wikidata QIDs.

### F025

**info** — reference.source is on the VGP ordinal list, not only the older congen list

Accepted, but only because the older congen list names it.

Usually an assembly the ordinal list has since replaced with a newer one. The run is not wrong for having used it, so this is a note rather than a warning; it is recorded so the gap is visible.

## Config against recorded provenance

### P001

**warn** — variant_calling.ploidy matches the recorded --sample-ploidy

### P002

**warn** — gatk.het_prior matches the recorded --heterozygosity

### P003

**warn** — variant_calling.tool matches the caller recorded in the VCF

Only reports when a *different* caller is positively identified.

Absence of evidence is not evidence: a header this code does not recognize produces nothing rather than a guess. Note also that every GATK-called VCF here carries `##bcftools_concatCommand`, because snpArcher merges its per-interval VCFs with bcftools — which is why caller detection looks for `bcftools_call` specifically and not for bcftools in general.

## External accessions (NCBI SRA)

### E001

**error** — each srr input belongs to the biosample the sheet claims

### E002

**error** — every run's bioproject is listed in README.txt

Runs are drawn from a bioproject the README does not cite.

Usually means a README lists the assembly's BioProject rather than the one holding the reads, or that samples were added from a project nobody recorded. An error: `README.txt` should be exactly the sheet's bioprojects, and it is the only record of whom to cite. A README that lists none at all leaves every run undocumented, so it fires too.

### E003

**error** — every README.txt bioproject contributes runs

The README cites a bioproject that contributes no reads.

Often the RefSeq genome-assembly BioProject, which by definition holds no runs; the reads live under a separate raw-reads project. Frequently appears alongside `E002`, as two views of one mistake.

A run SRA cannot resolve — suppressed, or not yet released — still counts for the project its biosample links to. Without that, a README correctly citing the project those runs came from reads as idle: `fishes/haplochromis-burtoni` and `mammals/balaenoptera-ricei` both did. `E001` still reports the unresolved runs themselves. The links only excuse; they never add a project `E002` would then demand, since a biosample can also link to umbrella projects that hold no reads.

<!-- generated by congen-metadata-tools; do not edit by hand -->
