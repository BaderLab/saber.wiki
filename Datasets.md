## Multi-Level Event Extraction (MLEE) Corpus

The MLEE corpus [1] was obtained [here](http://www.nactem.ac.uk/MLEE/).

`python2 standoff2conll.py path/to/original_format_corpora/MLEE-1.0.2-rev1/standoff/full -t Cell_proliferation Development Blood_vessel_development Death Breakdown Remodeling Growth Synthesis Gene_expression Transcription Catabolism Phosphorylation Dephosphorylation Localization Binding Regulation Positive_regulation Negative_regulation Planned_process -s IOB > MLEE_IOBES.tsv`

[1] Sampo Pyysalo, Tomoko Ohta, Makoto Miwa, Han-Cheol Cho, Jun'ichi Tsujii and Sophia Ananiadou. Event extraction across multiple levels of biological organization. Bioinformatics (2012) 28(18):i575-i581.