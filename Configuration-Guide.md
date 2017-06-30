# Introduction
Configuration files are written in [YAML](https://en.wikipedia.org/wiki/YAML) and have a tree-like structure. Their purpose is to specify the parameters of the model as well as the source files for training, development and testing.

**DISCLAIMER:** nTagm is under heavy development right now, which means the specification of the config file will almost certainly change in the future.

# Example
A typical example of a configuration file looks like this:

```yaml
model:
  inputs:
    0:
      type: embeddings
      embeddings_file: embeddings/glove.6B.200d.txt
      additional_labels:
        - TRACE
        - NUMBER
        - UNK
      learn_lookups: true
    1: data/vocab/tags.txt
  outputs:
    0: data/vocab/b.txt
    1: data/vocab/e.txt
    2: data/vocab/u.txt
  rnn:
    forward_layers:
      0:
        cell_class: LSTMCell
        num_units: 200
        dropout_input_keep_prob: 0.5
        dropout_output_keep_prob: 0.5
      1:
        cell_class: LSTMCell
        num_units: 100
        dropout_output_keep_prob: 0.5
    backward_layers:
      0:
        cell_class: LSTMCell
        num_units: 200
        dropout_input_keep_prob: 0.5
        dropout_output_keep_prob: 0.5
      1:
        cell_class: LSTMCell
        num_units: 100
        dropout_output_keep_prob: 0.5
  optimizer:
    name: RMSProp
    learning_rate: 0.0005
    decay_factor: 0.9
    decay_step: 30000


training_data:
  inputs:
    0: data/train/tokens.txt
    1: data/train/tags.txt

  outputs:
    0: data/train/b.txt
    1: data/train/e.txt
    2: data/train/u.txt 
   

development_data:
  inputs:
    0: data/devel/tokens.txt
    1: data/devel/tags.txt
  outputs:
    0: data/devel/b.txt
    1: data/devel/e.txt
    2: data/devel/u.txt 


test_data:
  inputs:
    0: data/test/tokens.txt
    1: data/test/tags.txt
  outputs:
    0: data/test/b.txt
    1: data/test/e.txt
    2: data/test/u.txt
```

# Parameters
## Model
`model` is the main part of the configuration file. It contains information about the following:
* Which inputs to use, as well as their type
* Which outputs to produce, as well as 
* The structure of the recurrent neural network.

### Inputs and Outputs
Under `inputs`, specify a list of inputs using indices starting with 0. There are

Under `outputs`

A vocabulary file consists exactly one possible label in each line. If you want to use Penn Treebank POS tags as in input, for example, the corresponding vocabulary file would look like this:

```
#
$
''
,
-LRB-
-NONE-
-RRB-
.
:
CC
CD
DT
EX
FW
IN
JJ
JJR
JJS
LS
MD
NN
NNP
NNPS
NNS
PDT
POS
PRP
PRP$
RB
RBR
RBS
RP
SYM
TO
UH
VB
VBD
VBG
VBN
VBP
VBZ
WDT
WP
WP$
WRB
``
```

If, for example, you want the net to predict

### RNN parameters

## Data
Three data sources must be specified: `training_data`, `development_data`, and `test_data`; for each of these, specify the files to load input and output sequences from.

Note that all of these files must contain the same number of sequences (i.e. number of lines) and corresponding lines must have the same length (i.e. number ob tab-separated labels) in each file.