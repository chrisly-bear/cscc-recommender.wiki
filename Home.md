# CSCC Recommender Wiki

## Table of Contents

* [Configuration Parameters](#configuration-parameters)
* [Notes on Training of the Model](#notes-on-training-of-the-model)
* [Getting the KaVE data set](#getting-the-kave-data-set)

## Configuration Parameters

The model can be tuned by adjusting the parameters in the `ch.uzh.ifi.seal.ase.cscc.utils.CSCCConfiguration`. The following parameters can be set:

| Parameter | Description |
| --- | --- |
| EVENTS_DIR | Directory where the KaVE Events data set is located. Used for evaluation of a trained model. |
| CONTEXTS_DIR  | Directory where the KaVE Contexts data set is located. Used for 10-fold cross-validation and training of the model. |
| PERSISTENCE_LOCATION | Directory where the model is stored during training. |
| PERSISTENCE_LOCATION_TEST | Directory where the model is stored during unit tests. |
| LAST_N_CONSIDERED_STATEMENTS | Number of statements before receiver object which should be considered for overall context. Larger number means that the overall context will be larger. |
| PRINT_PROGRESS | If set to `true` there will be console output for every zip file that is being processed during training and evaluation of a model as well as 10-fold cross-validation. |
| PRINT_PROGRESS_CONTEXTS | If set to `true` there will be console output for every KaVE context that is being processed during training and evaluation of a model as well as 10-fold cross-validation. |
| LIMIT_ZIPS | Number of zip files to use from the KaVE Contexts data set. Affects 10-fold cross-validation, evaluation of a trained model. |

## Notes on Training of the Model

### Performance

The training of the model (`RecommenderHelper#trainModel`) on the entire KaVE Contexts data set takes rather long. To improve performance it is suggested that the KaVE Contexts are read from an SSD instead of a mechanical hard drive. Also, the output of the stored model should be written to an SSD. Set the `CONTEXTS_DIR` and `PERSISTENCE_LOCATION` parameters accordingly.

### Interrupting Training

The training algorithm is designed to listen to interrupt (SIGINT) signals and stop the training gracefully. If stopped gracefully, the training can be continued at a later point. If training is continued, the KaVE Contexts data set's content and location must not have been changed, otherwise the continuation of the training will fail. This means that the `CONTEXTS_DIR` parameter must not be changed between interrupted trainings and the KaVE Contexts data set must not be replaced by another version (e.g. a newer version).

## Getting the KaVE data set

The KaVE data set for training, 10-fold cross-validation and evaluation of a trained model can be retrieved from [www.kave.cc/datasets](http://www.kave.cc/datasets). Unpack the downloaded zip file and put the unpacked contents in the Data/Contexts and Data/Model directory, respectively. You can also keep them in a different location, just make sure to set the `EVENTS_DIR` and `CONTEXTS_DIR` parameters accordingly.

