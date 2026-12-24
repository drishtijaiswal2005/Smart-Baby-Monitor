# Smart Baby Monitor using Vision-Language Models

**Team:** Ankitha Rajesh, Drishti Jaiswal, Eric Xu, Sara Sorokina

Training-free activity recognition (sleeping / awake / playing / crying), one-sentence reports and cry alerts from baby photos, videos and sound, using pretrained models (LLaVA-1.5-7B, Qwen2-VL-2B, CLIP, AST). EC-ENG 535/635 final project, UMass Amherst.

## Main results (53 held-out test images, 56 test videos, 1,200 ESC-50 test sounds)
| Result | Value |
|---|---|
| LLaVA-1.5-7B raw label scores → bias-corrected | 34.0% → 83.0% (crying 0% → 100%) |
| Best text prompt (LLaVA) | 86.8% |
| Qwen2-VL-2B 4-bit, bias-corrected | 86.8% at 1.7 GB peak GPU memory (LLaVA 4-bit: 4.7 GB) |
| Video clips labeled correctly | 50 / 56 (89.3%) |
| Visual cry alert on video | 11 / 12 crying clips, 0 false alarms on 44 others |
| Audio cry detector (AST) | 24 / 24 cries, 11 / 1,176 false alarms (0.9%) |

**Note on reruns:** The results above, the figures and `results/` come from our Dec 10 run. The notebook in this repo was rerun on Dec 21, so some of its saved outputs differ slightly (for example, LLaVA 4-bit bias-corrected accuracy is 81.1% instead of 83.0%, a difference of one test image). The original Dec 10 notebook is [available in the commit history](https://github.com/drishtijaiswal2005/Smart-Baby-Monitor/blob/3cedd56/smart_baby_monitor.ipynb).

## Files
```
smart_baby_monitor_project.ipynb  # full pipeline (Colab, T4 GPU), rerun Dec 21
VLM_Baby_Monitor_slides.pdf       # demo-day slides
fig_*.pdf                         # report figures
make_figs.py                      # draws the figures, except fig_perclasss.pdf and the current fig_tradeoff.pdf
results/split_4classes.csv        # exact tuning/test split of the images
results/                          # CSV outputs of the Dec 10 run (20261210_075451)
requirements.txt                  # library versions of the Dec 10 run
```

## How to run
1. Open `smart_baby_monitor_project.ipynb` in Google Colab and select **Runtime → Change runtime type → T4 GPU**.
2. Put the data in Google Drive as `baby_monitor/data/{sleeping,awake,playing,crying}/` (images) and `baby_monitor/data/Videos/<Category>/` (clips).
3. Run the cells in order. Results are written to `baby_monitor/experiments_complete/<date_time>/`. The last cell starts the Gradio demo.

Software (Dec 10 run): PyTorch 2.14.1, Transformers 5.24.1, bitsandbytes 0.50.2, Tesla T4 (15 GB). The Dec 21 rerun used bitsandbytes 0.51.0.

## Data and licensing
Images were collected from public web sources (Pexels, TikTok, YouTube) and videos mostly from Pexels, for non-commercial academic evaluation. Media files are not redistributed here. ESC-50 is downloaded from its official repository by the notebook.
