Busco: https://busco.ezlab.org/

```
path=b

module load miniconda/22.11.1-1
conda activate busco

#Run against subphased blue scaffolds
busco -c 30 -i ../5.subphaser/final/$path.blue.fa -l eudicots_odb10 -o $path.blue -m genome
```

Merqury: https://github.com/marbl/merqury
```
# Load merqury environment
module load miniconda/4.11.0
conda activate merqury

# Load dependencies
module load samtools/1.14
module load bedtools2/2.30.0+py3.8.12
module load java/11.0.2
module load openjdk/11.0.12_7

merqury.sh ../pacbio.meryl ../../5.subphaser/final/a.blue.fa ../../5.subphaser/final/a.gold.fa phased.scaff
```