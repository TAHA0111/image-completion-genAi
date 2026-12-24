# Google Colab verification

**Passed.** All five project notebooks ran on a hosted Tesla T4 using PyTorch 2.14.1+cu130 and repository revision `227027c8ae3421748908ff2d151b472d26991ea1`. The [Colab notebook](https://colab.research.google.com/drive/1ICdj8ls15w4AhBKJsw_NIugOXvwwJ8hk) contains the execution output, memory check, and demo recording.

| Check | Observed result |
| --- | --- |
| Data | Verified 64 source checksums and decoded 1,001 crops. |
| OpenCV baseline | Reproduced the 36 pilot cases. The baseline imported OpenCV 4.14.0 in the hosted kernel. |
| Training | Retrained the GAN, VQ-VAE, and PixelCNN in 104.2 seconds. Peak PyTorch allocation was 252.98 MiB. |
| Evaluation | Verified 3,969 test outputs and 4,374 validation outputs. Telea led on masked PSNR at all three test hole sizes. |
| Interactive demo | Uploaded a photo, drew a mask, and rendered four completions through the real app. The recorded video decoded to 130 frames over 16.25 seconds. |

## GPU memory

| Measurement | Peak |
| --- | ---: |
| Training, PyTorch reserved | 420 MiB |
| Test evaluation, PyTorch reserved | 48 MiB |
| Validation evaluation, PyTorch reserved | 48 MiB |
| All notebooks and evaluation, sampled device memory | 561 MiB |
| Browser demo, sampled device memory | 161 MiB |

Device-wide memory was sampled every 100 ms with `nvidia-smi`. The verification checked against 8,000,000,000 bytes. The T4 has more physical memory than the budget.

The initial hosted Wikimedia download failed a checksum check. The rerun used the 64 existing source files that matched the frozen manifest, and the data notebook validated the hashes again. The browser demo installed Chromium and its Linux system dependencies through Playwright.
