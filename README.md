# 🎬 MiniMax H3 — Kaggle One-Click (updated)

Free Kaggle T4×2 GPU par **ek cell, Run All** — video + audio automatically banta hai.
Reference photo se **face / character / background consistent** rehte hain.

Repo: `github.com/phadmahadev-ops/minimax-h3-one-click`

## Quick start

1. Kaggle me 5 model files ka **Private Dataset** banao (details:
   [minimax-h3-kaggle/README.md](minimax-h3-kaggle/README.md)).
2. Apni reference photo ko GitHub par `minimax-h3-kaggle/reference.png` ke naam se upload karo.
3. [Kaggle_OneClick.ipynb](minimax-h3-kaggle/Kaggle_OneClick.ipynb) ko Kaggle me import karo:
   ```
   https://raw.githubusercontent.com/phadmahadev-ops/minimax-h3-one-click/main/minimax-h3-kaggle/Kaggle_OneClick.ipynb
   ```
4. Settings → **GPU T4 × 2**, **Internet On**, **Add Input** = model Dataset.
5. **Run All**. Output `/kaggle/working/output/` me mp4 ke form me milega.

Setting badalni hai to sirf [config.py](minimax-h3-kaggle/config.py) edit karo
(photo, speech, seeds, quality) — Kaggle cell hamesha GitHub se latest pull karta hai.

## Files

| File | Kaam |
|---|---|
| `minimax-h3-kaggle/Kaggle_OneClick.ipynb` | Kaggle me import karo, sirf 1 cell |
| `minimax-h3-kaggle/one_click_cell.py` | Copy-paste wala cell |
| `minimax-h3-kaggle/config.py` | 👈 **sirf yahi edit karo** |
| `minimax-h3-kaggle/run_pipeline.py` | Setup → tunnel → auto-generate → save |
| `minimax-h3-kaggle/workflow_ui.json` | Manual ComfyUI use ke liye |

Poori details + troubleshooting: [minimax-h3-kaggle/README.md](minimax-h3-kaggle/README.md).

基于 [zaihouse guide](https://blog.zaihouse.com/en/posts/kaggle-minimax-h3-video/) —
automatic generation aur face-consistency improvements ke saath.
