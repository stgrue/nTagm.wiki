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
Under `inputs`, specify a list of inputs using indices starting with 0. You can then either just give a filename, specifying a vocabulary file (see below), or a more complex set of parameters:
* `type`: Either `embeddings` or `vocabulary`. This specifies which kind of input file you want to use.
* `embeddings_file` / `vocabulary_file`: The file specifying the vocabulary/embeddings.
* `additional_labels`: Any special labels you want to add that are not present in the given file. If `type` is `embeddings`, these will be initialized with random values.
' `learn_lookups`: Specify whether vector representations of labels can be trained. Either `true` or `false`. Default is `false`.

Under `outputs`, give a list of outputs, specifying a vocabulary file for each.

***

A ***vocabulary file*** consists of exactly one label in each line. The program then converts the line number of each label to a one-hot encoding during training.

If you want to use Penn Treebank POS tags as in input, for example, the corresponding vocabulary file would look something like this:
```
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
...
```

An ***embeddings file*** contains a label at the beginning of each line, and then several numeric values, separated by whitespace, to specify the vector that the label should be encoded as. Note that every line must have the same number of entries.

The [GloVe vectors](https://nlp.stanford.edu/projects/glove/), for example, are stored like this:
```
the 0.418 0.24968 -0.41242 0.1217 0.34527 -0.044457 -0.49688 -0.17862 -0.00066023 ...
, 0.013441 0.23682 -0.16899 0.40951 0.63812 0.47709 -0.42852 -0.55641 -0.364 ...
. 0.15164 0.30177 -0.16763 0.17684 0.31719 0.33973 -0.43478 -0.31086 -0.44999 ...
of 0.70853 0.57088 -0.4716 0.18048 0.54449 0.72603 0.18157 -0.52393 0.10381 ...
to 0.68047 -0.039263 0.30186 -0.17792 0.42962 0.032246 -0.41376 0.13228 -0.29847 ...
and 0.26818 0.14346 -0.27877 0.016257 0.11384 0.69923 -0.51332 -0.47368 -0.33075 ...
in 0.33042 0.24995 -0.60874 0.10923 0.036372 0.151 -0.55083 -0.074239 -0.092307 ...
a 0.21705 0.46515 -0.46757 0.10082 1.0135 0.74845 -0.53104 -0.26256 0.16812 ...
" 0.25769 0.45629 -0.76974 -0.37679 0.59272 -0.063527 0.20545 -0.57385 -0.29009 ...
's 0.23727 0.40478 -0.20547 0.58805 0.65533 0.32867 -0.81964 -0.23236 0.27428 ...
...
```


### RNN and optimizer parameters
Under `rnn`, specify the parameters of the recurrent neural network which will do the actual training:
* `forward_layers`: A list of forward layers of the RNN. This is mandatory.
    * `cell_class`: The type of cell to be used in this layer. Possible values are `BasicRNNCell`, `LSTMCell` and `GRUCell`. This parameter is mandatory.
    * `num_units`: Number of neurons in this layer. Mandatory.
    * `dropout_input_keep_prob`, `dropout_output_keep_prob`, `dropout_state_keep_prob`: Dropout that is applied to the input, output, and "recurrent output" of the cell, respectively. `1.0` means no dropout, `0.0` means complete dropout. Optional; default is `1.0` (no dropout).
* `backward_layers`: A list of backward layers of the RNN. This is optional; if specified, the RNN will be bidirectional. Parameters are the same as in `forward_layers`.

Under `optimizer`, specify the parameters for the optimizer to be used:
* `name`: Type of optimizer to use. Currently defunct, can only use RMSProp.
*  `learning_rate`: Learning rate at beginning of training.
* `decay_factor` and `decay_step`: If specified, the learning rate is multiplied by `decay_factor` every `decay_step` number of instances. Default for `decay_factor` is `1.0` (i.e. no decay).

## Data
Three data sources must be specified: `training_data`, `development_data`, and `test_data`; for each of these, specify the files to load input and output sequences from.

All of these files must contain the same number of sequences (i.e. number of lines), corresponding lines must have the same length (i.e. number ob tab-separated labels) in each file, and the labels in the specified file for the n-th input/output must conform to the vocabulary that has been specified for that input/output under `model`.