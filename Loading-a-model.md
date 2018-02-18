In order to load a model, simple change the `model_name` parameter in the configuration file you pass to __Kari__ (alternatively, you can specify this at the command line, e.g., `python main.py --model_name LSTM-CRF-NER`).

Implemented models include `LSTM-CRF-NER`, ... to be continued.

### LSTM-CRF-NER

A long-short term memory network-condition random field (LSTM-CRF) that can be used for named entity recognition (NER). Obtains state-of-the art results for biomedical NER.