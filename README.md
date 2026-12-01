# Kelvin×4: Landsat thermal super-resolution demo

Interactive demonstrator for super-resolving Landsat 8/9 thermal imagery (Bands 10/11 and the Collection 2 surface-temperature product) from 100 m to 25 m.

- Live comparison of model outputs on three real Landsat crops
- Results, research log, explainability (LAM, uncertainty)
- Training-data screening summary and a concept preview of the processing service

All thermal images are real model outputs; only a colour scale is applied.
This repository holds the static web page and result images only: no training data, models or inference code.

Research: Akash Chohan, with Yu Tao (baseline m-2 model), University of Surrey.
Landsat data courtesy of the U.S. Geological Survey.

To update: run `make_web_assets.py` on the GPU server, replace `assets/`, commit and push.
