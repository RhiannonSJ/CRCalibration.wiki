# This is the development area for the cosmic ray muon calibration procedure for the Deep Underground Neutrino Experiment (DUNE) far detector.

## Contents
1. [Inputs](#Inputs)
2. [Running the procedure](#Running-the-procedure)
3. [Analysis options](#Analysis-options)
4. [Dependencies](#Dependencies)
5. [Documentation](#Documentation)
6. [Contact information](#Contact-information)

## Inputs
The analysis takes a list of [`AnalysisTree_module.cc`](https://cdcvs.fnal.gov/redmine/projects/dunetpc/repository/revisions/develop/entry/dune/AnaTree/AnalysisTree_module.cc) output files as input. 

These files do not follow the `art` format, instead they contain `TTrees` with relevant parameters in the `TBranches` of `analysistree/anatree`.

Running the `standard_ana_dune10kt.fcl` will allow most of the macros in this repository to run, however some additional parameters have also been added to the `AnaTree` in a feature branch which are required to run a subset of the macros, which will be listed in [the dependencies section](#Dependencies).


## Running the procedure


## Analysis options


## Dependencies


## Documentation


## Contact information

