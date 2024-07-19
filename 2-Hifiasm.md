Hifiasm is an assembler that takes multiple read types as input and outputs Hi-C biased contigs. See here for very well written documentation: https://github.com/chhylp123/hifiasm

```
path=~/data

#Run hifiasm
../exec/hifiasm -o tetra --n-hap 4 --hom-cov 93 --primary -s .35 --s-base .35 -t40 \
--h1 $path/hic_R1.fastq --h2 $path/hic_R2.fastq \
--ul $path/nanopore.fastq \
$path/pacbio.ccs1.fastq $path/pacbio.ccs2.fastq

```

Here are what the following parameters mean:
- --n-hap: number of expected haplotypes
- --hom-cov: manually set coverage for homozygous k-mer peak
- --primary: store alternate contigs in their own file
- -s: similarity threshold for purging duplicate haplotigs
- --s-base: similarity threshold for purging duplicates during phasing
- -t Number of cores used in assembly

I found that setting -s and --s-base to .35 created two (of four) balanced assemblies with the fewest contigs and highest contig N50s. This also matches previous work assembling references for the diploid Salicornia europea and the tetraploid Salicornia bigelovii. See: https://doi.org/10.1101/2023.04.21.537482

The --n-hap parameter is (mostly) untested. While hifiasm will produce the number of phased haplotype fasta files based on this input, the phasing performs poorly. When run using the above parameters, the result is a severely lopsided set of four haplotypes. Rather than continue with these obviously flawed phased assemblies, we will move forward with the corrected unitigs and phase the assembly ourselves.

For the next step we need to reformat our contigs into .fasta files and calculate some assembly statistics.

To convert your .gfa file to a .fasta file see the instructions on this forum:[ https://www.biostars.org/p/169516/](https://www.biostars.org/p/169516/). We will be using both the .gfa and .fasta for scaffolding in the next step.

`awk '/^S/{print ">"$2"\n"$3}' tetra.hic.p_utg.gfa | fold > tetra.utg.fasta`

To check the quality of your assembly see code from the Assemblathon! Copy or download the sequence assemblathon_stats.pl script and run on both hap1 and hap2 in your assembly:[ https://github.com/KorfLab/Assemblathon](https://github.com/KorfLab/Assemblathon)

Here’s a script to do both steps with assemblathon_stats.pl. These are low-power enough to run in the head node, but script is fine if you prefer. You may need to copy the perl FAlite library into the scripts/ directory and set the path to it in the assemblathon_stats.pl file:
```
module load perl-compress-raw-zlib/2.081
perl ../../scripts/assemblathon.pl tetra.utg.fasta
```