This wiki presents a narrative structure with code chunks describing the steps to assemble a Salicornia depressa reference.

A NOTE ON DIRECTORY STRUCTURE:
Generally, my directory structures include one data folder, one scripts folder, one results folder that I use to store all end-products/figures for papers, and a folder for each intermediary step of an analysis pipeline. Raw data is stored in a separate, write-protected directory both on a remote server and on a hard drive. For the S. depressa assembly process, my directory tree looks like this:

~/PATH/
- data/
- scripts/
- results/
- 0.fastqc/
- 0.nanoplot/
- 1.profiling/
  - kmc/
  - smudgeplot/
  - genomescope/
- 2.hifiasm/
- 3.blobplot/
- 4.scaffolding/
- 5.subphaser/
- 6.polishing/
- 7.masking/
- 8.busco/
- 8.merqury/
- 8.synteny/
- 9.methylome/
- 9.transcriptome/
- 9.chloroplast/

