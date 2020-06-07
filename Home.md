Welcome to the Mako wiki!

# General Introduction
Mako is designed for SV breakpoints detection based on a breakpoint graph. In particular, Mako first builds breakpoint graph from abnormal alignments, where these alignments can be derived from short-read and long-read (not tested). Afterwards, Mako uses pattern growth to detect the maximal subgraph structure as SVs. Each detected event is given a CXS score, indicating the likelihood of being complex SVs (CSV). Notably, Mako resolves the potential internal breakpoint connections of complex SV with the detected subgraph structure. For CSV breakpoints detection, Mako is comparable to assembly-based methods and outperformed other signature model-based methods.

# Scopes of Mako
Mako is currently designed for high-coverage (>=30X) short-read sequencing data. It can be used to detect both simple and complex SVs from normal and tumor samples.

# Running Mako
##### Step 1: create Mako configuration file

```
python process.py config -b sample.bam -n 30000 -w ./working_dir/ -s sampleName
```

##### Step 2: run detection

Run SV discovery with Mako configuration file and default parameter settings.
```
java -jar Mako.jar fa=/path/to/ref.fa bamCfg=/path/to/sampleName.mako.cfg
```
see details of parameter selection in [Best practice](https://github.com/jiadong324/Mako/wiki/Best-practice).

##### Step 3: filter with CXS score (optional)
```
# Filter with cxs>=4, and output in BED format 
python process.py filter -i /path/to/sampleName.mako.sites.txt -o /path/to/filtered_output.bed -c 4 -f bed
```

# Files format
see details in the [Files format](https://github.com/jiadong324/Mako/wiki/Files-format) page.