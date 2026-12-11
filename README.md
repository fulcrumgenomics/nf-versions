# nf-versions

[![CI](https://github.com/fulcrumgenomics/nf-versions/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/fulcrumgenomics/nf-versions/actions/workflows/test.yml?query=branch%3Amain)
[![Nextflow](https://img.shields.io/badge/Nextflow%20DSL2-%E2%89%A525.10.0-blue.svg)](https://www.nextflow.io/)
[![Java Versions](https://img.shields.io/badge/java-17_|_21-blue)](https://github.com/fulcrumgenomics/nf-versions)

Collect CLI tool version information from Nextflow processes and collate it for [MultiQC](https://multiqc.info/).

## Summary

Version strings are bash `echo` commands designed for use with Nextflow's `eval` output directive.
They produce YAML-formatted lines that MultiQC can read directly.
These helpers avoid the need to continuously and verbosely specify version strings in both script and stub blocks (see an [example here](https://github.com/nf-core/fastquorum/blob/e6414c99ef5eef47a4ac3f124962e3dc5c21ab4b/modules/local/fgbio/fastqtobam/main.nf#L46-L61)).
Contributions for new tool version support are greatly appreciated!

## Get Started

Add the plugin to your Nextflow config:

```nextflow
plugins { id 'nf-versions' }
```

## Examples

### Version Functions in Nextflow Processes

```nextflow
include { bwaMem2Version; samtoolsVersion } from 'plugin/nf-versions'

process ALIGN {
    output:
    eval({bwaMem2Version()}), topic: "versions"
    eval({samtoolsVersion()}), topic: "versions"

    script:
    """
    bwa-mem2 mem ... | samtools sort ...
    """
}
```

<details>
<summary><b>Click to see all Supported Tools</b></summary>

| Plugin Function     | Tool                                                  |
| ---                 | ---                                                   |
| `bambyVersion()`    | [bamby](https://github.com/clintval/bamby)            |
| `bcftoolsVersion()` | [bcftools](https://samtools.github.io/bcftools/)      |
| `bedtoolsVersion()` | [bedtools](https://bedtools.readthedocs.io/)          |
| `bwaVersion()`      | [bwa](https://github.com/lh3/bwa)                     |
| `bwaMem2Version()`  | [bwa-mem2](https://github.com/bwa-mem2/bwa-mem2)      |
| `bwaMem3Version()`  | [bwa-mem3](https://github.com/fg-labs/bwa-mem3)       |
| `cellsnpLiteVersion()` | [cellsnp-lite](https://github.com/single-cell-genetics/cellsnp-lite) |
| `chaffVersion()`    | [chaff](https://github.com/clintval/chaff)            |
| `chelaeVersion()`   | [chelae](https://github.com/fulcrumgenomics/chelae)   |
| `dupblasterVersion()` | [dupblaster](https://github.com/fulcrumgenomics/dupblaster) |
| `ensemblVepVersion()` | [Ensembl VEP](https://github.com/Ensembl/ensembl-vep) |
| `falcoVersion()`    | [falco](https://github.com/smithlabcode/falco)        |
| `fastpVersion()`    | [fastp](https://github.com/OpenGene/fastp)            |
| `fastqcVersion()`   | [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) |
| `fastqcRsVersion()` | [fastqc-rs](https://github.com/fxwiegand/fastqc-rs)   |
| `fgbioVersion()`    | [fgbio](https://github.com/fulcrumgenomics/fgbio)     |
| `fgumiVersion()`    | [fgumi](https://github.com/fulcrumgenomics/fgumi)     |
| `gatkVersion()`     | [GATK](https://gatk.broadinstitute.org/)              |
| `glimpse2Version()` | [GLIMPSE2](https://github.com/odelaneau/GLIMPSE)      |
| `mosdepthVersion()` | [mosdepth](https://github.com/brentp/mosdepth)        |
| `picardVersion()`   | [picard](https://broadinstitute.github.io/picard/)    |
| `revtagVersion()`   | [revtag](https://github.com/clintval/revtag)          |
| `rikerVersion()`    | [riker](https://github.com/fulcrumgenomics/riker)     |
| `sambambaVersion()` | [sambamba](https://github.com/biod/sambamba)          |
| `samtoolsVersion()` | [samtools](https://www.htslib.org/)                   |
| `seqtkVersion()`    | [seqtk](https://github.com/lh3/seqtk)                 |
| `snpeffVersion()`   | [snpEff](https://pcingola.github.io/SnpEff/)          |
| `snpsiftVersion()`  | [SnpSift](https://pcingola.github.io/SnpEff/)         |
| `somalierVersion()` | [somalier](https://github.com/brentp/somalier)        |
| `splitcodeVersion()`| [splitcode](https://github.com/salzmanlab/splitcode)  |
| `unmuxVersion()`    | [unmux](https://github.com/clintval/unmux)            |
| `vartovcfVersion()` | [vartovcf](https://github.com/clintval/vartovcf)      |
| `vcfannoVersion()`  | [vcfanno](https://github.com/brentp/vcfanno)          |

</details>

### Custom Python Libraries and Tools

Use `pyPackageVersion()` for custom Python tools or libraries. If the package is not installed the helper emits `secret_sauce_lib: ""` rather than failing the task:

```nextflow
include { pyPackageVersion } from 'plugin/nf-versions'

process SECRET_SAUCE {
    output:
    eval({pyPackageVersion("secret_sauce_lib")}), topic: "versions"

    script:
    """
    secret-sauce.py ...
    """
}
```

### Custom R Libraries

Use `rLibraryVersion()` for R libraries, resolved with `packageVersion()`. If the library is not installed the helper emits `ichorCNA: ""` rather than failing the task:

```nextflow
include { rLibraryVersion } from 'plugin/nf-versions'

process RUN_ICHORCNA {
    output:
    eval({rLibraryVersion("ichorCNA")}), topic: "versions"

    script:
    """
    runIchorCNA.R ...
    """
}
```

### Collating Versions for MultiQC

In your workflow, mix the `versions` topic channel through `collateVersions()` before passing to MultiQC:

```nextflow
include { MULTIQC } from './modules/multiqc'
include { collateVersions } from 'plugin/nf-versions'

workflow {
    // ... pipeline logic ... //

    def qc = channel.empty()
    qc = qc.mix(channel.topic("for_multiqc"))
    qc = qc.mix(collateVersions(channel.topic("versions")))

    MULTIQC(qc.collect())
}
```

## Development and Testing

See the [contributing guide](./CONTRIBUTING.md) for more information.

## License

This plugin is published under the  MIT license.
Copyright © 2026 Fulcrum Genomics LLC.

## Made by Fulcrum Genomics

<p>
<a href="https://fulcrumgenomics.com">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logos/fulcrumgenomics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/logos/fulcrumgenomics-light.svg">
  <img alt="Fulcrum Genomics" src=".github/logos/fulcrumgenomics-light.svg" height="100">
</picture>
</a>
</p>

[Visit us at Fulcrum Genomics](https://www.fulcrumgenomics.com) to learn more about how we can power your Bioinformatics with nf-versions and beyond.

<a href="mailto:contact@fulcrumgenomics.com?subject=[GitHub inquiry]"><img src="https://img.shields.io/badge/Email_us-%2338b44a.svg?&style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://www.fulcrumgenomics.com"><img src="https://img.shields.io/badge/Visit_Us-%2326a8e0.svg?&style=for-the-badge&logo=wordpress&logoColor=white"/></a>
