Welcome to the Mako wiki!

# General Introduction
Mako is designed for SV breakpoints detection based on a breakpoint graph. In particular, Mako first builds breakpoint graph from abnormal alignments, where these alignments can be derived from short-read and long-read (not tested). Afterwards, Mako uses pattern growth to detect the maximal subgraph structure as SVs. Each detected event is given a CXS score, indicating the likelihood of being complex SVs (CSV). Notably, Mako resolves the potential internal breakpoint connections of complex SV with the detected subgraph structure. For CSV breakpoints detection, Mako is comparable to assembly-based methods and outperformed other signature model-based methods.

# Scopes of Mako
Mako is currently designed for high-coverage (>=30X) short-read sequencing data. It can be used to detect both simple and complex SVs from normal and tumor samples.

# Files format
see details in the Files format page.