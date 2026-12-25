# Restauration du zellige marocain

**[▶ Ouvrir la présentation 3D interactive · 15 diapositives](https://taha0111.github.io/image-completion-genAi/)**

Les trois méthodes complètent les mêmes lacunes sur des extraits de 128 × 128 pixels. OpenCV Telea obtient le meilleur PSNR moyen sur le jeu de test avec 13,23 dB. Le générateur adversarial atteint 11,76 dB et le VQ-VAE associé à PixelCNN atteint 10,52 dB.

## Dossier de soutenance

- [Télécharger la version HTML hors ligne](https://raw.githubusercontent.com/TAHA0111/image-completion-genAi/main/presentation/Soutenance_Zellige_3D_Enrichie.html)
- [Rapport de projet EMSI et Honoris, 8 pages](report/Rapport_Zellige_Marocain.pdf)
- [Présentation de soutenance, 11 diapositives](presentation/Soutenance_Zellige_Marocain.pdf) et [guide oral de 10 minutes](presentation/Guide_oral_10_minutes.md)
- [Architecture détaillée en PDF vectoriel](docs/architecture/architecture_zellige.pdf) et [version PNG](docs/architecture/architecture_zellige.png)
- [Vidéo de la démonstration](demo/demo_tp01.mp4) et [validation sur Google Colab](docs/colab_verification.md)

![Architecture détaillée du projet](docs/architecture/architecture_zellige.png)

## Données et attribution

Le [manifeste des extraits de zellige](data/zellige_final.csv) documente les auteurs et les licences des 64 photos Wikimedia Commons. Les figures recadrées et les simulations conservent le crédit de la photo source. Les logos EMSI et Honoris proviennent du modèle de rapport pédagogique fourni. Les photographies brutes et les poids des réseaux restent hors de Git.

## Run locally

Run the commands below from this project folder with Python 3.11. Install CUDA PyTorch before the other packages to use an NVIDIA GPU. The training and evaluation commands also accept `--device cpu`.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Using that interpreter or the activated environment, run the commands below. The source downloader checks the manifest's checksums, and training writes the weights to `checkpoints/inpainting.pt`. Source images and checkpoints are kept local and can be reproduced from the manifest and configuration.

```powershell
python -m data.download_pilot --manifest data/zellige_final.csv
python -m src.train --config configs/experiment.json
python -m src.evaluate --config configs/experiment.json --split validation
python -m src.evaluate --config configs/experiment.json --split test
python -m demo.app
```

The [numbered notebooks](notebooks/) cover data, baseline, models, evaluation and inference. Set `GENVIS_PROJECT_ROOT` to this folder when launching one from elsewhere. The [final dataset card](data/dataset_card.md) describes the 1,001 licensed crops and site-grouped splits. Use the same configuration to reproduce model settings, mask seeds and the evaluation protocol.

## Verified local results

Telea had the best held-out masked PSNR and SSIM at all three tested hole sizes. The GAN reached 11.76 dB overall and the VQ-VAE + PixelCNN reached 10.52 dB, compared with Telea's 13.23 dB. All three preserved visible pixels on every test case. Training on the RTX 2060 SUPER took 93.44 s and peaked at 340 MiB of PyTorch-reserved VRAM.

- [Benchmark tables and figures](results/benchmark/README.md)
- [Demo video](demo/demo_tp01.mp4)
- [Final report](report/Rapport_Zellige_Marocain.pdf) and [10-minute defense outline](presentation/Guide_oral_10_minutes.md)
- [Model card](docs/model_card.md) and [verification record](docs/deliverables.md)

All five notebooks and the browser demo also passed on a hosted Google Colab Tesla T4. The highest sampled device memory was 561 MiB, within the 8 GB budget. [Colab verification record](docs/colab_verification.md)

## Original Telea pilot

```powershell
python -m data.download_pilot
python -m src.baseline
```

The [pilot data audit](docs/dataset_audit.md) describes the 24 source images and split decisions. See the [pilot results](results/telea_pilot/README.md) for the 36 original held-out cases and examples.
