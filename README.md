# Computing-Wang-s-modular-parametrization-polynomials-by-two-cusp-interpolation
Code, exact polynomial data, certificates, and benchmark records accompanying “Computing Wang’s modular parametrization polynomials by two-cusp interpolation.
# Computing Wang's modular parametrization polynomials by two-cusp interpolation

Supplementary materials for the manuscript by RunMin Ding and SanMin Wang.

## Overview

The manuscript develops algorithms for computing the four modular parametrization polynomials \(F_N\), \(G_N\), \(f_N\), and \(g_N\) at arbitrary conductor, under the stated hypotheses on the elliptic-curve input.

The archive contains the reconstruction programs, exact coefficient data, verification records, and benchmark results accompanying the manuscript.

## Supplementary archive

Download `JSC_supplement_final_submission.zip` from this repository and extract it. The files will be placed in a directory named `supplement/`.

The archive includes a detailed README and documentation for the algorithms, examples, verification procedures, and benchmark records.

## Quick start

The scripts use Python 3.12 and `python-flint` 0.9.0. From the repository root, run:

```sh
unzip JSC_supplement_final_submission.zip
cd supplement
python -m pip install -r requirements.txt
sha256sum -c SHA256SUMS
python reproduce_table9.py
