# Configurations

Experiment configuration directory for **BoundaryGeo-SAM**:

- `deepcell.yaml`: Training and evaluation configuration for DeepCell (DynamicNuclearNet), 100 epochs, AdamW, 256×256 patches, five seeds (`42, 123, 456, 789, 2024`).
- `livecell.yaml`: Training and evaluation configuration for LIVECell official partitions.
- `ablation/`: Component and curriculum schedule configurations corresponding to Tables 6–8 in the paper.
