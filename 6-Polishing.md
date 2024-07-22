Now that we have our scaffolded, phased genome we next want to polish out any errors from the assembly process. Industry standard here is to run the assembly through racon with our least error-prone reads. You want to avoid using Hi-C reads for this process because they are reduced representation and will only correct errors near their restriction enzyme cut site, leaving the rest of your assembly uncorrected. We did not have whole genome shotgun reads from our genome individual, so we opted for our PacBio CCS reads for polishing.

First, we need to align our raw reads against our reference:

```
module load minimap2/2.26+py3.8.12

# Align pacbio reads against n18 tetra scaffolds
minimap2 -ax map-pb -t 20 /scratch/workspace/c_kimballrhines001_umb_edu-assembly/4.scaffolding/tetra/n18/04.build/tetra.scaff.18.fasta /work/pi_brook_moyers_umb_edu/salicornia/genomeAssembly/data/pacm56.ccs.fastq > ts18.pac.sam
```

Then we can provide that .sam file to Racon, which can be installed very easily here: https://github.com/lbcb-sci/racon
```
../racon/build/bin/racon -t 20 /work/pi_brook_moyers_umb_edu/salicornia/genomeAssembly/data/pacm56.ccs.fastq ts18.pac.sam tetra.scaff.18.fasta > tetra.polished.fasta
```

Now we have a fasta file containing our error corrected scaffolds.