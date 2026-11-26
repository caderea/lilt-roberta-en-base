# LiLT model weights

The original PyTorch checkpoint is split into 20 MiB parts. From this directory, join the parts and verify the restored file before loading it.

```sh
cat pytorch_model.bin.part-* > pytorch_model.bin
shasum -a 256 -c SHA256SUMS
```
