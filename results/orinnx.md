# Detector benchmark report

- **host**: `iEP-6020E` [aarch64] — `Ubuntu 24.04.5 LTS` (kernel 6.8.12-1021-tegra)
- **cpu**: Cortex-A78AE [8c/8t, 15.2 GB RAM]
- **gpu**: Orin (Ampere, SM 8.7, 15.2 GB), driver 595.78
- **stack**: CUDA 13.0 / cuDNN 9.00.0, TensorRT 10.16.2.10, ONNX Runtime 1.32.0, torch 2.13.0+cu130 (cuda)
- **jetson**: L4T R39, power mode `MAXN_SUPER`
- run: `iEP-6020E-20261223T100139Z` at 2026-12-23T10:01:39+0000

- `fps` = throughput (higher is better); `e2e_ms` = full frame loop; `infer_ms` = raw forward pass only
- `vram_gb` = device-wide peak; `weights_mb` = artifact on disk

## yolo11l

| runtime | precision | fps | e2e_ms | e2e_p95 | infer_ms | vram_gb | weights_mb |
|---|---|---|---|---|---|---|---|
| pytorch | fp32 |    9.40 |  106.38 |  107.16 |   98.64 |    6.36 |     51.4 |
| ort_cuda | fp32 | — | — | — | — | — | — |
| tensorrt | fp32 |   12.54 |   79.77 |   80.38 |   68.41 |    6.36 |    126.9 |
| pytorch_cpu | fp32 |    0.35 | 2842.75 | 2857.89 | 2835.15 |    6.49 |     51.4 |
| ort_cpu | fp32 |    1.96 |  509.06 |  514.83 |  502.87 |    6.29 |    101.7 |
| pytorch | fp16 |   14.99 |   66.70 |   66.86 |   59.53 |    6.43 |     51.4 |
| ort_cuda | fp16 | — | — | — | — | — | — |
| tensorrt | fp16 |   33.09 |   30.22 |   30.79 |   19.74 |    6.23 |     55.1 |
| openvino | fp32 | — | — | — | — | — | — |
| openvino_cpu | fp32 | — | — | — | — | — | — |
| openvino | fp16 | — | — | — | — | — | — |
| pytorch_cpu | fp16 | — | — | — | — | — | — |
| ort_cpu | fp16 | — | — | — | — | — | — |
| openvino_cpu | fp16 | — | — | — | — | — | — |

Skipped in this matrix:

- `openvino` fp32: missing module(s): openvino
- `openvino_cpu` fp32: missing module(s): openvino
- `openvino` fp16: missing module(s): openvino
- `pytorch_cpu` fp16: pytorch_cpu supports fp32 only
- `ort_cpu` fp16: ort_cpu supports fp32 only
- `openvino_cpu` fp16: openvino_cpu supports fp32 only

## yolo11s

| runtime | precision | fps | e2e_ms | e2e_p95 | infer_ms | vram_gb | weights_mb |
|---|---|---|---|---|---|---|---|
| pytorch | fp32 |   25.07 |   39.89 |   40.10 |   32.68 |    6.45 |     19.3 |
| ort_cuda | fp32 | — | — | — | — | — | — |
| tensorrt | fp32 |   28.44 |   35.16 |   35.82 |   23.91 |    6.39 |     46.8 |
| pytorch_cpu | fp32 |    1.12 |  891.17 |  895.98 |  883.56 |    6.23 |     19.3 |
| ort_cpu | fp32 |    6.58 |  152.00 |  155.64 |  145.45 |    6.17 |     38.1 |
| pytorch | fp16 |   26.43 |   37.84 |   38.05 |   30.65 |    6.45 |     19.3 |
| ort_cuda | fp16 | — | — | — | — | — | — |
| tensorrt | fp16 |   58.51 |   17.09 |   18.70 |    9.40 |    6.23 |     22.9 |
| openvino | fp32 | — | — | — | — | — | — |
| openvino_cpu | fp32 | — | — | — | — | — | — |
| openvino | fp16 | — | — | — | — | — | — |
| pytorch_cpu | fp16 | — | — | — | — | — | — |
| ort_cpu | fp16 | — | — | — | — | — | — |
| openvino_cpu | fp16 | — | — | — | — | — | — |

Skipped in this matrix:

- `openvino` fp32: missing module(s): openvino
- `openvino_cpu` fp32: missing module(s): openvino
- `openvino` fp16: missing module(s): openvino
- `pytorch_cpu` fp16: pytorch_cpu supports fp32 only
- `ort_cpu` fp16: ort_cpu supports fp32 only
- `openvino_cpu` fp16: openvino_cpu supports fp32 only

## yolo26l

| runtime | precision | fps | e2e_ms | e2e_p95 | infer_ms | vram_gb | weights_mb |
|---|---|---|---|---|---|---|---|
| pytorch | fp32 |    8.71 |  114.83 |  116.35 |  107.57 |    6.34 |     53.2 |
| ort_cuda | fp32 | — | — | — | — | — | — |
| tensorrt | fp32 |   12.73 |   78.55 |   79.00 |   67.93 |    6.24 |    121.3 |
| pytorch_cpu | fp32 |    0.32 | 3173.77 | 3190.69 | 3166.43 |    6.28 |     53.2 |
| ort_cpu | fp32 |    2.00 |  499.54 |  504.44 |  492.93 |    6.24 |     99.6 |
| pytorch | fp16 |   14.21 |   70.39 |   70.60 |   62.75 |    6.32 |     53.2 |
| ort_cuda | fp16 | — | — | — | — | — | — |
| tensorrt | fp16 |   34.64 |   28.87 |   29.39 |   19.15 |    6.17 |     54.2 |
| openvino | fp32 | — | — | — | — | — | — |
| openvino_cpu | fp32 | — | — | — | — | — | — |
| openvino | fp16 | — | — | — | — | — | — |
| pytorch_cpu | fp16 | — | — | — | — | — | — |
| ort_cpu | fp16 | — | — | — | — | — | — |
| openvino_cpu | fp16 | — | — | — | — | — | — |

Skipped in this matrix:

- `openvino` fp32: missing module(s): openvino
- `openvino_cpu` fp32: missing module(s): openvino
- `openvino` fp16: missing module(s): openvino
- `pytorch_cpu` fp16: pytorch_cpu supports fp32 only
- `ort_cpu` fp16: ort_cpu supports fp32 only
- `openvino_cpu` fp16: openvino_cpu supports fp32 only

## yolo26s

| runtime | precision | fps | e2e_ms | e2e_p95 | infer_ms | vram_gb | weights_mb |
|---|---|---|---|---|---|---|---|
| pytorch | fp32 |   22.11 |   45.23 |   45.30 |   37.86 |    6.28 |     20.4 |
| ort_cuda | fp32 | — | — | — | — | — | — |
| tensorrt | fp32 |   28.21 |   35.45 |   35.84 |   24.10 |    6.17 |     46.3 |
| pytorch_cpu | fp32 |    0.99 | 1008.98 | 1015.35 | 1001.38 |    6.17 |     20.4 |
| ort_cpu | fp32 |    6.88 |  145.36 |  149.00 |  138.63 |    6.13 |     38.3 |
| pytorch | fp16 |   20.33 |   49.19 |   49.31 |   41.21 |    6.43 |     20.4 |
| ort_cuda | fp16 | — | — | — | — | — | — |
| tensorrt | fp16 |   60.66 |   16.49 |   17.77 |    9.09 |    6.19 |     22.1 |
| openvino | fp32 | — | — | — | — | — | — |
| openvino_cpu | fp32 | — | — | — | — | — | — |
| openvino | fp16 | — | — | — | — | — | — |
| pytorch_cpu | fp16 | — | — | — | — | — | — |
| ort_cpu | fp16 | — | — | — | — | — | — |
| openvino_cpu | fp16 | — | — | — | — | — | — |

Skipped in this matrix:

- `openvino` fp32: missing module(s): openvino
- `openvino_cpu` fp32: missing module(s): openvino
- `openvino` fp16: missing module(s): openvino
- `pytorch_cpu` fp16: pytorch_cpu supports fp32 only
- `ort_cpu` fp16: ort_cpu supports fp32 only
- `openvino_cpu` fp16: openvino_cpu supports fp32 only

