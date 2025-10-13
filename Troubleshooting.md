### `flash-attn` (flash attention 2) fails to install
Make sure your hardware supports flash-attn. If not, ollm will still work but without long context support 

### `kvikio` fails to install
kvikio works only with NVIDIA GPUs and is optional. It accelerates data transfers from SSD to GPU, improving overall loading performance.

### `flash-linear-attention` fails to install
`flash-linear-attention` is only used qwen3-next model and is optional. It speeds up the computations and supported by most hardwares. 