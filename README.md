# LLM Post-Training Quantization & Edge/CPU Inference Benchmark

Benchmarking **PyTorch FP16** against **INT8** and **INT4** post-training quantization (`llama.cpp` GGUF `Q8_0` / `Q4_K_M` and `optimum-quanto` `qint8` / `qint4`) on **`Qwen/Qwen2.5-1.5B-Instruct`** across T4 GPU and CPU.

## Results Summary

| Model              | Backend               | Precision   | Device   |   Size_GB |   Peak_Mem_GB |   TTFT_ms |   Decode_tok_s |   WikiText2_PPL |   GSM8K_Acc_% |
|:-------------------|:----------------------|:------------|:---------|----------:|--------------:|----------:|---------------:|----------------:|--------------:|
| PyTorch FP16       | Transformers (CUDA)   | FP16        | T4 GPU   |     2.875 |         3.782 |      39.8 |          28.13 |            9.21 |            40 |
| PyTorch FP32 (CPU) | Transformers (CPU)    | FP32        | CPU      |     2.875 |         5.336 |    2939.9 |           1.76 |            9.21 |            40 |
| Quanto INT8        | optimum-quanto (CUDA) | INT8        | T4 GPU   |     1.874 |         3.625 |     191.6 |           7.46 |            9.24 |            41 |
| PyTorch NF4 (bnb)  | bitsandbytes (CUDA)   | INT4        | T4 GPU   |     0.719 |         2.037 |     101.2 |          13.45 |           10.01 |            40 |
| GGUF Q8_0          | llama.cpp (CUDA)      | INT8        | T4 GPU   |     1.533 |         1.783 |      11.7 |          93.65 |            9.22 |            50 |
| GGUF Q4_K_M        | llama.cpp (CUDA)      | INT4        | T4 GPU   |     0.918 |         1.168 |       9.1 |         121.33 |            9.64 |            43 |
| GGUF Q8_0 (CPU)    | llama.cpp (CPU)       | INT8        | CPU      |     1.533 |         1.783 |    1944.4 |           4.3  |            9.22 |            50 |
| GGUF Q4_K_M (CPU)  | llama.cpp (CPU)       | INT4        | CPU      |     0.918 |         1.168 |    1306   |           7.2  |            9.64 |            43 |

## Pareto Analysis

![Pareto Plot](assets/pareto_plot.png)

## Repository Structure

```text
├── assets/
│   └── pareto_plot.png
├── benchmarks/
│   └── results.csv
├── notebooks/
│   └── llm_quantization_benchmark.ipynb
├── requirements.txt
└── README.md
```
