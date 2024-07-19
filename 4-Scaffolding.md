To scaffold our contaminant-free contigs we need to bring the Hi-C data and our assembly .gfa file back into the mix. Because we have access to very long Nanopore reads and some high quality pacbio data, we have a real shot at assembling chromosome-scale scaffolds. We also need to use a program that will help us correct some of the more severe misjoins in our tetraploid unitigs. Enter: Haphic

To install, see specifications on their github, it is far simpler than what we endured with blobplot: https://github.com/zengxiaofei/HapHiC

We need to provide haphic with a bam file alignment of the paired end HiC reads against our contigs.
```
module load bwa/0.7.17
module load samtools/1.14

module load miniconda/22.11.1-1
conda activate haphic

#Aligning HiC reads against unitigs
bwa index 2.hifiasm/tetra.utg.fasta
bwa mem -t 30 -5SP 2.hifiasm/tetra.utg.fasta data/hic.R1 $hic2 | ../samblaster/samblaster | samtools view - -@ 30 -S -h -b -F 3340 -o tetrahic.bam

# Filter alignments with MAPQ1 and NM3
../HapHiC/utils/filter_bam tetrahic.bam 1 --nm 3 --threads 30 | samtools view - -b -@ 30 -o filtered.tetrahic.bam
```

```
module load miniconda/22.11.1-1
conda activate haphic

# Use gfa coverage depth to filter out collapsed contigs
# No need to adjust RE cut sequence bc default is DpnII
../HapHiC/haphic pipeline 2.hifiasm/tetra.utg.fasta filtered.tetrahic.bam 18 --gfa ../../2.hifiasm/tetra/tetra.hic.p_utg.gfa
```