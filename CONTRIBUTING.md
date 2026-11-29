# Contributing to ML Basics using Keras

Thanks for helping improve these tutorials!

## Getting started

1. Fork the repository and clone your fork.
2. Create a virtual environment and install dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. Make your changes in a feature branch.

## Notebook conventions

- **Clear outputs before committing.** The repo stores source notebooks only.

  ```bash
  jupyter nbconvert --clear-output --inplace *.ipynb
  ```

- **Run a smoke test locally** before pushing:

  ```bash
  SHARED_VENV=.venv ./run.sh 01_basic_classification.ipynb
  ```

  Or directly with `nbconvert`:

  ```bash
  jupyter nbconvert --to notebook --execute \
    --ExecutePreprocessor.kernel_name=python3 \
    --ExecutePreprocessor.timeout=600 \
    01_basic_classification.ipynb
  ```

- **Preserve license headers.** The first cell of each notebook contains the TensorFlow Apache 2.0 copyright notice. Keep it intact.

- **Do not commit generated artifacts.** `*.keras`, `*.h5`, `saved_model/`, `training_*/`, and `checkpoints/` are ignored by `.gitignore`.

- **Attribute new content.** If you adapt a notebook from another source, add the source and license to [NOTICE.md](NOTICE.md).

## Submitting changes

1. Push your branch to your fork.
2. Open a pull request against `main`.
3. The pull request template will prompt you for the checklist above.
4. CI will smoke-test the notebooks automatically, and `@arthi-ramachandran` will be requested for review.

## Code of conduct

Be respectful and constructive. Questions and beginner-friendly improvements are welcome.
