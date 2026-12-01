# Scripts

Entrypoint scripts for **BoundaryGeo-SAM**:

- `train.py`: Training entrypoint with progressive curriculum scheduling for GL-GAW and BGFI.
- `evaluate.py`: Benchmark evaluation for PQ, AJI, Dice, IoU, SEG, Boundary IoU (2-pixel band), and COCO-style mask AP / AP@0.75.
- `profile_efficiency.py`: FP16 latency, throughput (FPS), and GPU memory profiling script.
