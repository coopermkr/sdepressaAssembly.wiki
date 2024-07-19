Chloroplast Assembly:
Align pacbio reads against bigelovii reference

Subsample reads by aligning against closely related  reference
```
indir=/project/pi_brook_moyers_umb_edu/salicornia/genomeAssembly/rawData

module load minimap2/2.26+py3.8.12
module load samtools/1.14
module load bedtools/2
module load BBMap/38.90

# Map reads against chloroplast genome
#minimap2 -t 20 -ax map-hifi bigchloro.fasta $indir/pacm56.ccs.fastq.gz > bigpac.sam

# Convert sam to bam, drop unmapped reads, then sort
samtools view -@ 20 -bF 4 bigpac.sam | samtools sort -@ 20 -n - > bigpac.sort.bam

# Convert bam to fastq
#bedtools bamtofastq -i bigpac.sort.bam -fq bigpac.fastq
```

Create assemblies with flye:
```
export PATH="/work/pi_brook_moyers_umb_edu/salicornia/genomeAssembly/9.chloroplast/any2fasta:$PATH"
echo $PATH

module load py-flye/2.9+py3.8.12
module load minimap2/2.26+py3.8.12
module load miniasm/2018-3-30

threads=10  # change as appropriate for your system
mkdir assemblies

# Create assemblies with flye
#flye -g 150000 --pacbio-hifi read_subsets/unique_01.fastq --threads "$threads" --out-dir assembly_01 && cp assembly_01/assembly.fasta assemblies/assembly_01.fasta && cp assembly_01/assembly_graph.gfa assemblies/assembly_01.gfa && rm -r assembly_01
#flye -g 150000 --pacbio-hifi read_subsets/unique_04.fastq --threads "$threads" --out-dir assembly_04 && cp assembly_04/assembly.fasta assemblies/assembly_04.fasta && cp assembly_04/assembly_graph.gfa assemblies/assembly_04.gfa && rm -r assembly_04
#flye -g 150000 --pacbio-hifi read_subsets/unique_07.fastq --threads "$threads" --out-dir assembly_07 && cp assembly_07/assembly.fasta assemblies/assembly_07.fasta && cp assembly_07/assembly_graph.gfa assemblies/assembly_07.gfa && rm -r assembly_07
#flye -g 150000 --pacbio-hifi read_subsets/unique_10.fastq --threads "$threads" --out-dir assembly_10 && cp assembly_10/assembly.fasta assemblies/assembly_10.fasta && cp assembly_10/assembly_graph.gfa assemblies/assembly_10.gfa && rm -r assembly_10
flye -g 150000 --pacbio-hifi read_subsets/unique_02.fastq --threads "$threads" --out-dir assembly_02 && cp assembly_02/assembly.fasta assemblies/assembly_02.fasta && cp assembly_02/assembly_graph.gfa assemblies/assembly_02.gfa && rm -r assembly_02
flye -g 150000 --pacbio-hifi read_subsets/unique_12.fastq --threads "$threads" --out-dir assembly_12 && cp assembly_12/assembly.fasta assemblies/assembly_12.fasta && cp assembly_12/assembly_graph.gfa assemblies/assembly_12.gfa && rm -r assembly_12

echo flye done
```

Create assemblies with unicycler:
```
module load python/3.8.12
module load SPAdes/3.15.1
module load racon/1.4.3+py2.7.18
module load blast-plus/2.13.0+py3.8.12

unicycler --verbosity 2 -t 20 -l ${1} -o out.${1}/
```

Paired with this for loop to individually submit the unicycler jobs:
```
#!/bin/bash
for file in sample*.fastq;
do
   echo ${file}
   sbatch -o uni.${file}.log ../../scripts/unicycler.sh ${file}
   sleep 1
done
```

Run trycycler on the assembled chloroplasts:
```
module load miniconda/4.11.0
conda activate trycycler

trycycler cluster -t 20 --assemblies assemblies/*.fasta --reads bigpac.fastq --out_dir trycycler
```

Set the cluster number to the set that seems best and then run the rest of Trycycler:
```
cl=002

#These steps don't need intervention, so we can run them all sequentially after setting cluster number
trycycler msa -t 20 --cluster_dir trycycler/cluster_$cl

trycycler partition -t 20 --reads bigpac.fastq --cluster_dirs trycycler/cluster_$cl

trycycler consensus -t 20 --cluster_dir trycycler/cluster_$cl
```

Now take a look at the consensus sequences and see which looks most contiguous.

Annotation can be done automatically with CPGAVAS2: http://47.96.249.172:16019/analyzer/view