# Attribution

This repository adapts material from the official TensorFlow documentation:

- **Source:** [tensorflow/docs](https://github.com/tensorflow/docs) —
  `site/en/tutorials/keras/classification.ipynb`,
  `site/en/tutorials/keras/regression.ipynb`,
  `site/en/tutorials/keras/overfit_and_underfit.ipynb`,
  `site/en/tutorials/keras/save_and_load.ipynb`,
  `site/en/tutorials/keras/keras_tuner.ipynb`
- **Original notebooks:**
  [Basic classification: Classify images of clothing](https://www.tensorflow.org/tutorials/keras/classification),
  [Basic regression: Predict fuel efficiency](https://www.tensorflow.org/tutorials/keras/regression),
  [Overfit and underfit](https://www.tensorflow.org/tutorials/keras/overfit_and_underfit),
  [Save and load models](https://www.tensorflow.org/tutorials/keras/save_and_load),
  [Tune hyperparameters with the Keras Tuner](https://www.tensorflow.org/tutorials/keras/keras_tuner)

The TensorFlow documentation is licensed under:
- Code: **Apache License 2.0** (see [LICENSE](LICENSE))
- Prose/documentation content: **Creative Commons Attribution 4.0** (CC BY 4.0)

Copyright 2018 The TensorFlow Authors. The original Apache license header is
retained in the first cells of the notebook.

## Local modifications

- Added an SSL-certificate fix cell so the datasets download on macOS
  (python.org framework Python lacks root certs).
- Set the notebook kernel to `Python (tf-tutorials)` (shared with the
  tensorflow-tutorials repo).
