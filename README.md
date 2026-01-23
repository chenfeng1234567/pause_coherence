# pause_coherence

A reproducible Python package for coherence-based prediction models that combine semantic coherence features with pause-time features from speech transcripts.

## Overview

This package implements Leave-One-Subject-Out (LOSO) cross-validation for predicting clinical outcomes from speech transcripts across three datasets:
- **AVH** - Auditory Verbal Hallucinations dataset
- **TOPSY** - Toronto Psychosis Study (segmented transcripts)
- **Tang/PsyCL** - Dream narrative dataset

## Features

- **8 model approaches** for feature fusion:
  1. `time_stats_only` - 6 statistical pause features
  2. `time_featuredict_only` - 764 TSfresh pause features
  3. `coherence_nltk_only` - 764 coherence features (NLTK sentence split)
  4. `coherence_whisper_only` - 764 coherence features (Whisper word split)
  5. `early_fusion_stats` - concatenated time stats + coherence
  6. `early_fusion_featuredict` - concatenated TSfresh + coherence
  7. `late_fusion_stats` - averaged predictions from stats + coherence models
  8. `late_fusion_featuredict` - averaged predictions from TSfresh + coherence models

- **Multiple regression models**: SVR, Ridge, PLS
- **Feature selection**: SelectKBest with f_regression
- **Cross-dataset training**: Train on one/multiple datasets, test on another
- **24 coherence configurations**: 8 embeddings x 3 similarity methods

## Installation

# Clone the repository
git clone https://github.com/chenfeng1234567/pause_coherence
cd pause_coherence

# Install dependencies
pip install -r requirements.txt

# Or use conda
conda env create -f environment.yml
conda activate coherence
