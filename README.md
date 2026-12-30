# CSYS 6683: Network Defense

Coursework from **CSYS 6683: Network Defense** at the **University of New Haven**, Fall 2026.

- **Authors:** Ryan Godburn and Yung Brinney (group project)
- **Tools:** Python and Jupyter, pandas, scikit-learn, Mistral Large 4 (`mistralai`), MITRE ATT&CK Enterprise, CIS Controls v8

## Graduate Final Project: Building an AI-Assisted Network Defense Posture

An end-to-end workflow that turns labeled NetFlow records into a prioritized defense plan:

1. **Intrusion detection:** trains Random Forest, Gaussian Naive Bayes, a linear SVM and a C4.5-style decision tree on 397,014 flows from the NF-UNSW-NB15-v3 dataset, each on stratified 80/20, 70/30 and 65/35 train-test splits.
2. **LLM-assisted triage:** builds five evidence bundles from Random Forest alerts and has Mistral Large 4 reconstruct each incident (summary, timeline, techniques) with a fixed prompt template and JSON output schema. The code then checks every answer automatically.
3. **Adversary mapping:** maps the validated behavior to MITRE ATT&CK tactics and techniques.
4. **Defense posture:** maps the gaps to CIS Controls v8 safeguards, scores their maturity, and ranks remediation.

**Results:** Random Forest was the best classifier on every split (macro F1 of 0.578 to 0.582) and missed only 2 of 19,403 attacks on the 80/20 split. Human review changed 13 of the LLM's 19 ATT&CK mappings and 13 of its 27 CIS safeguard citations. No safeguard scored above maturity level 1, so logging, central alerting and closing exposed services rank first in the remediation plan.

## What's inside

Everything is in [`CSYS6683_Graduate_Final_Project/`](CSYS6683_Graduate_Final_Project/). Its `README.txt` maps each deliverable (D1–D6) to the exact files and report sections.

| Folder | Contents |
| --- | --- |
| `1_Final_Report/` | The final report (Word): abstract, implementation, results, conclusion, and appendices with the LLM prompts and extra notebook screenshots. |
| `2_D1_Experimental_Design_and_Threat_Model/` | D1: scope, threat vectors, data profiling and class imbalance. |
| `3_D4_ATTACK_and_CIS_Mapping/` | D4: the integrated ATT&CK and CIS matrix, the mapping workbooks (Excel), and the report figures. |
| `4_D2_D3_D6_Code_Repository/` | D2, D3 and D6: the four notebooks (`phase2`–`phase5`), the prompt template, output schema, evidence bundles and LLM answers, the exported mappings, and the 12 trained models (`models/`). |

## Running the notebooks

From `CSYS6683_Graduate_Final_Project/4_D2_D3_D6_Code_Repository/`:

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

1. **Get the dataset.** Download NF-UNSW-NB15-v3 from the [University of Queensland NIDS datasets page](https://staff.itee.uq.edu.au/marius/NIDS_datasets/) and save it in this folder as `NF-UNSW-NB15-v3.csv`. It isn't included here because the file is 577 MB, and GitHub blocks files over 100 MB.
2. **Optional API key.** Copy `.env.example` to `.env` and add a Mistral API key. The saved LLM answers in `phase3/outputs/` are reused, so the API is only called for a bundle whose answer file is missing.
3. **Run the notebooks in order:** `phase2.ipynb`, `phase3.ipynb`, then `phase4.ipynb` and `phase5.ipynb`. The last two only need the `phase3/` folder, so they run without the dataset or an API key.

The trained models in `models/` load with scikit-learn 1.9.1; `models/manifest.json` lists each model's split, macro F1 and input features.

## Dataset citation

M. Luay, S. Layeghy, S. Hosseininoorbin, M. Sarhan, N. Moustafa and M. Portmann, "Temporal Analysis of NetFlow Datasets for Network Intrusion Detection Systems," arXiv:2503.04404, 2025.

---

*Archived coursework, shared as part of my portfolio. If you're taking this course now, please follow your instructor's academic integrity policy.*
