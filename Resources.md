## Corpora

Some datasets (i.e., __gold-standard corpora__) which can be publicly distributed are available in the `datatsets` directory of this repository [[1](#notes)].

Alternatively, corpora can be publicly accessed at the following links:

| Corpora | Text Genre | Standard | Entities | Publication |
| --- | --- | --- | --- | --- |
| [AZDC](http://diego.asu.edu/downloads/AZDC_6-26-2009.txt) | Scientific Article | Gold | disease | [link](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=FLnUx4cAAAAJ&citation_for_view=FLnUx4cAAAAJ:ufrVoPGSRksC) |
| [BioInfer](http://mars.cs.utu.fi/BioInfer/?q=download) | Scientific Article | Gold | genes/proteins | [link](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-8-50) |
| [BioSemantics](https://biosemantics.org/index.php/resources/chemical-patent-corpus) | Patent | Gold | chemicals, disease | [link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0107477) |
| [CDR](http://www.biocreative.org/tasks/biocreative-v/track-3-cdr/) | Scientific Article | Gold | chemicals, diseases | [link](academic.oup.com/database/article/doi/10.1093/database/baw068/2630414) |
| [CellFinder](https://www.informatik.hu-berlin.de/de/forschung/gebiete/wbi/resources/cellfinder) | Scientific Article | Gold | species, gene/proteins, cells, anatomy | [link](https://www.informatik.hu-berlin.de/de/forschung/gebiete/sar/wbi/research/publications/2012/lrec2012_corpus.pdf)|
|[CEMP](http://www.biocreative.org/tasks/biocreative-v/track-2-chemdner/)| Patent | Gold | chemicals|link|
|[DECA](http://www.nactem.ac.uk/deca/)| Scientific Article | Gold | gene/proteins |[link](http://bioinformatics.oxfordjournals.org/content/26/5/661.abstract?keytype=ref&ijkey=6nc2iFEN0sYYYz1)|
|[FSU-PRGE](http://pubannotation.org/projects/FSU-PRGE)| Scientific Article | Gold | genes/proteins|[link](http://aclweb.org/anthology/W/W10/W10-1838.pdf)|
|[Linneaus](http://linnaeus.sourceforge.net/)| Scientific Article | Gold | species | [link](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-85)|
| [IEPA](http://corpora.informatik.hu-berlin.de/corpora/brat2bioc/iepa_bioc.xml.zip) | Scientific Article | Gold | genes/proteins | [link](http://psb.stanford.edu/psb-online/proceedings/psb02/abstracts/p326.html) |
|[miRNA](http://www.scai.fraunhofer.de/mirna-corpora.html)| Scientific Article | Gold | diseases, species, genes/proteins | [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4602280/) |
|[NCBI disease](https://www.ncbi.nlm.nih.gov/CBBresearch/Dogan/DISEASE/)| Scientific Article | Gold | diseases|[link](http://www.sciencedirect.com/science/article/pii/S1532046413001974)|
|[S800](http://species.jensenlab.org/)| Scientific Article | Gold | species|[link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0065390)|

### Multi-Level Event Extraction (MLEE) Corpus

The MLEE corpus [[3](#notes)] was obtained [here](http://www.nactem.ac.uk/MLEE/). We used [`standoff2conll`](https://github.com/spyysalo/standoff2conll) to convert it to the IOB format, with the following command:

`python2 standoff2conll.py path/to/original_format_corpora/MLEE-1.0.2-rev1/standoff/full -t Cell_proliferation Development Blood_vessel_development Death Breakdown Remodeling Growth Synthesis Gene_expression Transcription Catabolism Phosphorylation Dephosphorylation Localization Binding Regulation Positive_regulation Negative_regulation Planned_process -s IOB > MLEE_IOBES.tsv`

## Word embeddings

Word embeddings derived from a combination of __PubMed__ and __PMC__ texts along with a recent English __Wikipedia__ dump (optimal for sequence processing tasks in the biomedical domain) can be obtained [here](http://bio.nlplab.org/#word-vectors) [[2](#notes)].

#### Notes

1. Many of these datasets were obtained from [https://github.com/cambridgeltl/MTL-Bioinformatics-2016/tree/master/data](https://github.com/cambridgeltl/MTL-Bioinformatics-2016/tree/master/data)
2. Moen, S. P. F. G. H., & Ananiadou, T. S. S. (2013). Distributional semantics resources for biomedical text processing. In Proceedings of the 5th International Symposium on Languages in Biology and Medicine, Tokyo, Japan (pp. 39-43).
3. Sampo Pyysalo, Tomoko Ohta, Makoto Miwa, Han-Cheol Cho, Jun'ichi Tsujii and Sophia Ananiadou. Event extraction across multiple levels of biological organization. Bioinformatics (2012) 28(18):i575-i581.