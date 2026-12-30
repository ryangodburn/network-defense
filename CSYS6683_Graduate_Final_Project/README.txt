BUILDING AN AI-ASSISTED NETWORK DEFENSE POSTURE
Graduate Project, CSYS 6683 Network Defense, Fall 2026 (Dr. Tirthankar Ghosh)

Dataset:      NF-UNSW-NB15-v3
Classifiers:  Random Forest, Naive Bayes, linear SVM, C4.5-style decision tree
LLM:          Mistral Large 4
Frameworks:   MITRE ATT&CK Enterprise, CIS Controls v8


START HERE
1_Final_Report/Graduate_Final_Project_Report.docx

The final report follows the course outline (Abstract, Introduction, Implementation,
Conclusion, References) and explains deliverables D1 to D6. The LLM prompts are in
Appendix A (A.7 lists the other LLM use), the reproducibility repository is described in
Appendix B, and Appendix D holds six more notebook screenshots.


WHERE EACH DELIVERABLE IS
D1  Experimental design and threat model
      Report sections 2.2 and 2.3 (Screenshots 7 to 9 in Appendix D)
      2_D1_Experimental_Design_and_Threat_Model/D1_Experimental_Design_and_Threat_Model.docx
      (scope, threat vectors, data profiling, class imbalance)
      Data profiling output: 4_D2_D3_D6_Code_Repository/phase2.ipynb, "Data Profiling" cell

D2  ML classifier benchmark package (RF, NB, SVM, J48/C4.5 on 80/20, 70/30 and 65/35 splits)
      Code with outputs:  4_D2_D3_D6_Code_Repository/phase2.ipynb
      Results:            Report section 2.4 and Appendix C (Tables C1-C3, Figures C1-C4)

D3  LLM attack analysis pipeline
      Code with outputs:  4_D2_D3_D6_Code_Repository/phase3.ipynb
      Prompt template:    phase3/prompt_template.txt
      Output schema:      phase3/output_schema.json
      Evidence bundles:   phase3/bundles/bundle_1.json ... bundle_5.json
      LLM answers:        phase3/outputs/bundle_1.json ... bundle_5.json
      Parsed outputs:     phase3/parsed_outputs.json, llm_techniques.csv, llm_cis_safeguards.csv
      Report section 2.5, Appendix A (A.6: the LLM's summary and timeline for bundle 5)
      and Appendix D (Screenshots 10 and 11)

D4  Integrated ATT&CK and CIS matrix
      3_D4_ATTACK_and_CIS_Mapping/D4_Integrated_Matrix.xlsx
      3_D4_ATTACK_and_CIS_Mapping/MITRE_ATTACK_Mapping.xlsx
      3_D4_ATTACK_and_CIS_Mapping/CIS_Mapping.xlsx
      3_D4_ATTACK_and_CIS_Mapping/figures/
      LLM mappings as CSV and JSON: 4_D2_D3_D6_Code_Repository/phase4/ and phase5/
      (exported by phase4.ipynb and phase5.ipynb)
      Report sections 2.6 and 2.7, Table C4

D5  Executive posture and defense report
      Report section 2.8 (highest-risk attack paths, Table 6 prioritized remediation, Figure 6)
      Report section 2.9 (human-in-the-loop validation and uncertainty, Screenshot 12, Figure C4)

D6  Reproducibility repository
      4_D2_D3_D6_Code_Repository/ (notebooks, requirements.txt, .env.example, seed,
      model checkpoints in models/)
      Report Appendix B


FOLDER CONTENTS
1_Final_Report/
    Graduate_Final_Project_Report.docx

2_D1_Experimental_Design_and_Threat_Model/
    D1_Experimental_Design_and_Threat_Model.docx

3_D4_ATTACK_and_CIS_Mapping/
    D4_Integrated_Matrix.xlsx        Attack stage, tactic, technique, observed evidence,
                                     CIS safeguards and maturity for each validated technique,
                                     plus a row for the cross-cutting safeguards 8.2 and 13.1
    MITRE_ATTACK_Mapping.xlsx        Sheet "P4 ATT&CK Mapping": validated techniques per bundle
                                     with evidence, flow IDs, basis and confidence
                                     Sheet "P4 LLM Technique Check": verdict on each of the 19
                                     LLM technique claims (kept, corrected or dropped)
    CIS_Mapping.xlsx                 Sheet "P5 CIS Mapping": technique-to-safeguard mapping
                                     Sheet "P5 Maturity Matrix": 0-2 scores with evidence and gaps
                                     Sheet "P5 LLM CIS Check": verdict on each of the 27 LLM
                                     safeguard citations
    figures/
        fig1_attack_coverage.png     Validated techniques per bundle, with confidence
                                     (supplementary; not used in the report)
        fig2_llm_vs_analyst.png      LLM mappings compared with reviewer decisions (report Figure 4)
        fig3_maturity_matrix.png     Defense posture maturity matrix (report Figure 5)
        fig4_safeguard_priority.png  CIS v8 safeguards ranked by remediation priority (report Figure 6)

4_D2_D3_D6_Code_Repository/
    requirements.txt                 Package versions used
    .env.example                     Template for the Mistral API key
    NetFlow_v3_Features.csv          Names and descriptions of the 53 NetFlow features
    phase2.ipynb                     Phases 1-2: loading, data profiling, feature engineering,
                                     stratified splits, four classifiers on three splits,
                                     metrics, confusion matrices, FPR/FNR trade-off, calibration
    phase3.ipynb                     Phases 1-3: reruns Phases 1-2, then builds evidence bundles
                                     from Random Forest alerts, calls the LLM, parses and
                                     checks its answers, and saves every trained model to
                                     models/ (Phase 3e)
    phase4.ipynb                     Phase 4: exports the ATT&CK techniques from the parsed
                                     answers to phase4/
    phase5.ipynb                     Phase 5: exports the CIS v8 safeguards from the parsed
                                     answers to phase5/
    phase3/                          Prompt, schema, bundles, LLM answers, parsed outputs
    phase4/                          mitre_attack_by_bundle.csv/.json, mitre_attack_by_technique.csv
    phase5/                          cis_controls_by_bundle.csv/.json, cis_controls_by_safeguard.csv
    models/                          The 12 trained classifiers (4 models x 3 splits) as
                                     xz-compressed joblib files, 111 MB in total (the three
                                     Random Forests are 33-41 MB each, the rest under 0.4 MB),
                                     and manifest.json with each file's model, split, macro F1,
                                     size, input features and library versions. Each file was
                                     reloaded and gave exactly the Phase 2a test predictions.


HOW TO RUN THE CODE
1. From inside 4_D2_D3_D6_Code_Repository/, create an environment and install the packages:
       python -m venv .venv
       .venv\Scripts\activate           (Windows)
       source .venv/bin/activate        (macOS or Linux)
       pip install -r requirements.txt
   Then select the .venv kernel in Jupyter.

2. Copy .env.example to .env and add a Mistral API key. phase3.ipynb reads MISTRAL_API_KEY
   when it creates the LLM client. The saved answers in phase3/outputs are loaded instead of
   calling the API, so a new call is made only for a bundle whose answer file is missing.

3. Run phase2.ipynb, then phase3.ipynb, then phase4.ipynb and phase5.ipynb. phase4.ipynb and
   phase5.ipynb need only the phase3/ folder, so they run without the dataset or an API key.
   phase3.ipynb (Phase 3e) also writes the model checkpoints to models/.

4. To use a checkpoint without retraining (scikit-learn 1.9.1 is needed to load the files):
       import joblib, numpy as np
       rf = joblib.load('models/random_forest_80-20.joblib')
       predicted = rf.predict(np.log1p(flows[features]))
   where flows is a DataFrame of NetFlow records and features is the list of 39 column names
   in models/manifest.json, in that order. Four of those columns are the engineered features
   from Phase 1b (IN_AVG_PKT_LEN, OUT_AVG_PKT_LEN, BYTES_RATIO, PKTS_RATIO), so add them to
   flows first, exactly as the "Feature Engineering and Selection" cell of phase2.ipynb does.

Seed: SEED = 42 is set in the "Random Seed" cell of phase2.ipynb and phase3.ipynb. It controls
the benign sample, the three train-test splits, the Random Forest, SVM and decision tree, the
flows sampled into each bundle and the LLM's random_seed. The trained models are saved in
models/ (report Appendix B.5).

Python: all four notebooks were last run start to finish on Python 3.15.2 with the versions in
requirements.txt. phase3.ipynb loaded the saved LLM answers in that run; the original API calls
were made with mistralai 3.7.0. The rerun reproduced every metric, bundle and export, and the
model checkpoints byte for byte; only the timings changed.


NOT INCLUDED
.env                  Holds a private API key; use .env.example instead
