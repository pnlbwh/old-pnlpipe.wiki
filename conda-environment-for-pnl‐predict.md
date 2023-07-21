[pnlpipe/environment36_gpu.yml](https://github.com/pnlbwh/pnlpipe/blob/master/python_env/environment36_gpu.yml) has been our universal GPU environment so far. However, it is incompatible with new NVIDIA driver and A6000 GPUs.

```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 525.116.04   Driver Version: 525.116.04   CUDA Version: 12.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA RTX A6000    Off  | 00000000:31:00.0 Off |                  Off |
| 33%   62C    P2   123W / 300W |  31784MiB / 49140MiB |     99%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   1  NVIDIA RTX A6000    Off  | 00000000:4B:00.0 Off |                  Off |
| 30%   62C    P2   152W / 300W |   1982MiB / 49140MiB |     72%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   2  NVIDIA RTX A2000    Off  | 00000000:CA:00.0 Off |                  Off |
| 30%   42C    P8    11W /  70W |    203MiB /  6138MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
```

So we tried to build the above environment in pnl-predict. But `conda` fails to resolve all dependencies of the above recipe. So we followed a ramified approach of installing whatever builds as part of the recipe and installing the rest outside the recipe via `pip`. 