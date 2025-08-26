# Usage Guide - WSI Spatial Point Processing Portal

## Quick Start

1. **Upload Image**: Drag & drop or click to select WSI file
2. **Set Metadata**: Choose tissue type, magnification, pixel size
3. **Configure Analysis**: Select spatial analysis methods
4. **Run Analysis**: Click "Start SPP Analysis"
5. **View Results**: Explore summary, spatial analysis, statistics, and visualizations
6. **Download**: Export complete results, reports, or raw data

## Detailed Instructions

### Image Upload
- Supported formats: SVS, NDPI, TIFF, PNG, JPG
- Maximum file size: 500MB
- Image preview appears automatically

### Analysis Methods
- **Ripley's K-Function**: Multi-scale clustering analysis
- **Pair Correlation**: Short-range spatial interactions
- **Nearest Neighbor**: Clark-Evans spatial randomness test
- **Hopkins Index**: Overall clustering tendency
- **Quadrat Analysis**: Variance-to-mean ratio testing
- **Monte Carlo Testing**: Statistical significance assessment

### Results Interpretation
- **Clustered**: Hopkins < 0.3, Clark-Evans < 0.9
- **Random**: Hopkins 0.3-0.7, Clark-Evans ≈ 1.0
- **Regular**: Hopkins > 0.7, Clark-Evans > 1.1

### Export Options
- **JSON**: Complete analysis package for reproducibility
- **TXT**: Human-readable summary report
- **CSV**: Raw data for statistical software
- **PNG**: High-quality visualizations