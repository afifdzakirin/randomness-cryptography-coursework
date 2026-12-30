# Randomness and Cryptography Coursework

Coursework artifacts exploring pseudorandom data, statistical randomness testing, and an image-encryption exercise.

## Assignment and purpose

The work is intended to explore how random or pseudorandom sequences can be generated and evaluated, and how cryptographic techniques can be applied in a practical exercise. The repository includes both an AES/PCG-related notebook and a bundled implementation of NIST-style statistical tests; it is a collection of experiments, not a single packaged application.

## Contents

- `NurzafirahSyazana1201101587_AfifDzakirin1201101864_LuqmanSyakir1201101594/AES_shufffle_PCG_encrypt.ipynb` - notebook exercise involving PCG/shuffling and image encryption.
- `randomness_testsuite-master/randomness_testsuite-master/` - Python randomness test-suite source and its own documentation.
- `dump/` - sample random values and binary/text test data.

## Technology

- Python and Jupyter/Google Colab
- NumPy, Pillow, and Matplotlib for the notebook
- A bundled Python suite implementing statistical randomness tests

## How to use

Open the notebook in Google Colab and run its cells in order; it uses Colab's file-upload support, and the input image/data should be uploaded when prompted. The sample inputs are in `dump/`. To explore the standalone test suite, use the instructions in its bundled README rather than treating it as part of the notebook's runtime.

The bundled test-suite and its documentation are retained as supplied.
