# AnesthesiaAI - PubMed Latest Papers

**Update Time**: 2026-12-04
**Search Range**: Last 30 days
**Papers Found**: 10

---

## 1. Deep-learning-based postoperative desaturation prediction using spirometry image data.

- **PMID**: [42801411](https://pubmed.ncbi.nlm.nih.gov/42801411/)
- **Journal**: Journal of clinical monitoring and computing
- **Publication Date**: 2026 Sep 27
- **Authors**: Kim Yoon Jung, Jin Juseong, Shin Youmin, Koo Chang-Hoon, Lee Seung-Bo et al.
- **DOI**: https://doi.org/10.1007/s10877-026-01483-3

### Abstract

Postoperative desaturation, a significant concern following laparoscopic and robot-assisted procedures, is associated with increased mortality rates and prolonged stays in the recovery room. Although modern anesthesia workstations offer real-time spirometry pressure-volume loops for each breath, their clinical utility remains limited. This study aimed to develop a deep learning model using a convolutional neural network to analyze spirometry pressure-volume loops in patients undergoing laparoscopic or robot-assisted surgeries and to design a clinically applicable index using gradient-weighted class activation maps to enhance interpretability. This retrospective study was conducted across two tertiary hospitals, involving data from 207 patients who underwent laparoscopic or robot-assisted abdominal surgeries for model training. Data from 45 patients at an independent hospital were used for external validation. Thus, data from a total of 252 patients were used. The primary outcome measure was the model's ability to predict postoperative desaturation. The performance of the model, along with that of the derived clinical index, was evaluated using the area under the receiver operating characteristic curve (AUROC). The deep learning model predicted postoperative desaturation with AUROC (95% confidence interval) values of 0.825 [0.744-0.905] and 0.688 [0.656-0.720] on internal and external validation datasets, respectively. The desaturation predictive index demonstrated moderate predictive performance on both internal and external datasets (AUROC: 0.774 and 0.722, respectively). These findings support the efficacy of both the deep learning model and the predictive index in forecasting postoperative desaturation, thus highlighting the potential of real-time spirometry in postoperative monitoring research.

---

## 2. A Real-Time Automated Deep Learning Workflow for Non-Invasive High-Magnification Imaging of 

- **PMID**: [43087986](https://pubmed.ncbi.nlm.nih.gov/43087986/)
- **Journal**: Bioengineering (Basel, Switzerland)
- **Publication Date**: 2026 Oct 25
- **Authors**: Safaeian Parsa, Mahbub Tasnuva Binte, Tahrin Rhythem, Tanha Mohammad, Pellegrino Mark W et al.
- **DOI**: https://doi.org/10.3390/bioengineering13111261

### Abstract

Caenorhabditis elegans is a premier model organism for aging and neurobiology research, valued for its short lifespan, optical transparency, genetic tractability, and well-mapped nervous system. Automated imaging without immobilization is an important goal because it reduces reliance on anesthesia, restraint, and repeated handling. High-magnification imaging of freely moving worms remains challenging. Increasing magnification narrows the field of view, leading to target loss, motion blur, and focal drift. Immobilization approaches can alter physiology, suppress natural behavior, and limit longitudinal observation. Here, we present a fully automated real-time tracking workflow for imaging individual worms in a microfluidic platform under controlled culture conditions. The system integrates deep-learning-based head detection, image-based autofocus, and rapid motorized-stage feedback to support high-magnification imaging of freely moving worms. Tracking and image acquisition use the same microscope and objective. The platform maintains individually housed worms in a microfluidic environment while preserving animal identity for repeated imaging over time. Built entirely from commercially available equipment and requiring no additional custom tracking hardware, the platform provides modular, user-configurable tracking parameters that can be adapted to specific experimental goals.

---

## 3. Deep learning algorithms for predicting intraoperative hypotension: A systematic review and meta-analysis.

- **PMID**: [42900999](https://pubmed.ncbi.nlm.nih.gov/42900999/)
- **Journal**: Journal of clinical anesthesia
- **Publication Date**: 2026 Oct 20
- **Authors**: Duan Junfeng, Chen Zhengshi, Wang Jiayu
- **DOI**: https://doi.org/10.1016/j.jclinane.2026.112353

### Abstract

**BACKGROUND**: Intraoperative hypotension (IOH) is associated with myocardial injury, acute kidney injury, perioperative stroke, and 30-day mortality. Deep learning (DL) refers to a family of machine-learning methods that learn multiple levels of data representation through nonlinear transformations. In perioperative monitoring, DL models can learn patterns from time-varying physiological signals and combine them with clinical variables to estimate impending IOH risk. DL algorithms applied to continuous physiological waveforms therefore represent a rapidly expanding paradigm for early IOH prediction, but their pooled diagnostic accuracy has not been synthesised within a unified diagnostic-accuracy framework. **OBJECTIVE**: To quantify the pooled diagnostic accuracy of DL-based IOH prediction models and to identify factors that modify their performance. **METHODS**: PubMed, Embase, Web of Science, and the Cochrane Library were searched through March 2026. Methodological quality was appraised with PROBAST+AI and certainty of evidence with GRADE. A bivariate random-effects model generated pooled sensitivity, specificity, and SROC-AUC; heterogeneity was quantified by τ2(Se), τ2(Sp), and ρ. Subgroup analyses (prediction window, DL architecture, modality, IOH reference, analysis unit) and random-effects meta-regression were performed. **RESULTS**: Twelve studies were included; nine contributed 22 validation datasets. Pooled sensitivity was 0.78 (95% CI 0.73-0.81), specificity 0.88 (0.82-0.92), and SROC-AUC 0.87 (0.83-0.90); diagnostic odds ratio 24.7 (16.1-37.9), positive likelihood ratio 6.31, negative likelihood ratio 0.26. Heterogeneity was τ2(Se) = 0.25, τ2(Sp) = 1.04, ρ = -0.28. The 5-min window achieved the highest performance (sensitivity 0.81; specificity 0.91). Meta-regression identified DL architecture as the only significant moderator of specificity (P = 0.02), with hybrid CNN-RNN exceeding pure CNN (β = 1.77, 95% CI 0.45-3.09). Deeks' test was non-significant

---

## 4. Feasibility of Deep Learning Segmentation in Anterior Quadratus Lumborum Ultrasound Imaging: Challenges in Identifying the Injection Plane.

- **PMID**: [42844499](https://pubmed.ncbi.nlm.nih.gov/42844499/)
- **Journal**: Journal of imaging informatics in medicine
- **Publication Date**: 2026 Oct 07
- **Authors**: Bidstrup Daniel, Pareek Anuj, Børglum Jens
- **DOI**: https://doi.org/10.1007/s10278-026-02346-8

### Abstract

Accurate identification of sonoanatomy is essential for successful anterior quadratus lumborum (QL) block performance. Prior work has addressed anatomically distinct muscular and osseous structures, whereas automated segmentation of the anterior QL block injection plane has not been described. In this single-center prospective imaging study, 82 simulated anterior QL block ultrasound recordings from 42 healthy volunteers yielded 460 annotated frames across six classes, including the anterior QL block injection plane. A 2D nnU-Net model was trained using fivefold cross-validation and tested on 23 unseen clinical images acquired during routine clinical practice. Performance was assessed using Dice similarity coefficients, intersection-over-union (IoU), precision, and recall, and compared with a manually tuned 2D U-Net. The mean Dice score across all classes was 0.62, compared with 0.50 for the U-Net baseline. Performance was highest for the vertebral body (0.91) and psoas major muscle (0.86), moderate for the quadratus lumborum muscle (0.69) and transverse abdominal muscle (0.52), and lower for the posterior renal fascia (0.35) and injection plane (0.38). Precision and recall distinguished two failure modes. The posterior renal fascia was frequently missed but accurate when detected (0.74 and 0.31), whereas the injection plane was localized in nearly all cases but imprecisely delineated (0.45 and 0.38). Deep learning was feasible for segmentation of major anatomical landmarks in anterior QL ultrasound images, but remained limited for the interfascial injection plane, where the difficulty lay in boundary precision rather than detection. Further development and external validation are required before clinical application.

---

## 5. Artificial Intelligence-Based Segmentation of Local Anesthetic Spread During Ultrasound-Guided Rectus Sheath Block: An Exploratory Observational Study.

- **PMID**: [43109055](https://pubmed.ncbi.nlm.nih.gov/43109055/)
- **Journal**: Cureus
- **Publication Date**: 2026 Oct
- **Authors**: Ono Sae, Mizukami Takuya, Shakuo Tomoharu, Hirai Ken, Tanimoto Shota et al.
- **DOI**: https://doi.org/10.7759/cureus.118811

### Abstract

Introduction Ultrasound-guided rectus sheath block (RSB) requires local anesthetic spread between the posterior surface of the rectus abdominis muscle and the posterior rectus sheath. Injectate distribution is usually assessed visually, and standardized quantitative assessment methods have not yet been established. Previous artificial intelligence (AI) applications in regional anesthesia have primarily targeted anatomical structures; automatic segmentation of dynamic local anesthetic spread remains underexplored. This exploratory study aimed to develop an AI model for automatic segmentation of local anesthetic spread during RSB and evaluate its performance. Materials and methods This prospective, single-center observational study included 40 adults who underwent abdominal surgery and received ultrasound-guided RSB between April 2025 and February 2026. Still images were extracted at 10 frames per second from left-sided RSB videos. Cases were divided equally between training and test datasets. Experienced anesthesiologists manually segmented the local anesthetic distribution area to create manually annotated reference masks. A Mask R-CNN (region-based convolutional neural network) model implemented in Detectron2 was trained on the training dataset. Predicted masks were compared with reference masks. The primary outcome was the case-level mean Dice coefficient; secondary outcomes were case-level mean sensitivity and precision. Differences in the Dice coefficient among area groups were assessed using a linear mixed-effects model with case as a random effect, followed by pairwise comparisons of estimated marginal means with Holm adjustment. Results The training and test datasets contained 3,808 and 4,218 still images from 20 cases each, respectively. In the test dataset, the median case-level mean Dice coefficient, sensitivity, and precision were 0.822, 0.867, and 0.874, with interquartile ranges (IQRs) of 0.662-0.865, 0.703-0.929, and 0.796-0.911, respectively. The Dice

---

## 6. Artificial Intelligence-Driven Continuous Biosignal Analysis in Anesthesia and Critical Care: Detection, State Assessment, and Adverse-Event Prediction: A Critical Narrative Review.

- **PMID**: [43088118](https://pubmed.ncbi.nlm.nih.gov/43088118/)
- **Journal**: Bioengineering (Basel, Switzerland)
- **Publication Date**: 2026 Nov 20
- **Authors**: Hassine Nesrine Belhadj, Barki Chamseddine, Dergaa Ismail, Ceylan Halil İbrahim, Öztürk Deniz et al.
- **DOI**: https://doi.org/10.3390/bioengineering13111395

### Abstract

**BACKGROUND**: Continuous biosignals contain physiological information that artificial intelligence (AI) may use for adverse-event forecasting, concurrent detection, anesthesia-state classification, and nociception assessment. **OBJECTIVES**: This critical narrative review examined the technical and clinical evidence for AI-driven biosignal analysis in perioperative and critical care settings. **SEARCH STRATEGY**: PubMed and Web of Science were searched through August 2026, supplemented by Google Scholar and citation searching. The documented initial selection retained 18 studies from 529 records. One additional eligible study was added, yielding 19 studies for detailed synthesis: 15 clinical patient cohorts, 3 healthy-volunteer experiments, and 1 EEG architectural benchmark. **KEY FINDINGS**: Performance was heterogeneous and not directly comparable across tasks, horizons, prevalences, and validation designs; reported AUROC values ranged from 0.731 to 0.990. A descriptive, PROBAST-informed appraisal of the 18 task-relevant studies identified recurrent methodological concerns, particularly in analysis and validation; applicability was considered separately. Principal limitations included inconsistent outcome definitions, class imbalance, incomplete calibration and clinical-utility assessment, leakage risks, sensor-related bias, and limited prospective evaluation. **CONCLUSIONS**: Translation requires explicit task definitions and prediction horizons, patient-level validation, representative data, appropriate discrimination and calibration assessment, prospective multicenter evaluation, and evidence of clinical utility.

---

## 7. Artificial Intelligence in Interventional Pain Management: A Review of Practical Implications.

- **PMID**: [43123758](https://pubmed.ncbi.nlm.nih.gov/43123758/)
- **Journal**: Pain physician
- **Publication Date**: 2026 Nov
- **Authors**: Manchikanti Laxmaiah, Soin Amol, Sanapati Mahendra R, Pampati Vidyasagar, Knezevic Nebojsa Nick et al.

### Abstract

**BACKGROUND**: Artificial intelligence (AI) has moved from a theoretical construct in computer science to a set of clinical tools that are beginning to influence how interventional pain physicians diagnose, plan, deliver, and are paid for procedural care. In 2025 and 2026, regulators, payers, and specialty societies issued guidance that directly affects interventional pain practice. **OBJECTIVES**: To review the historical development of AI and its major subtypes, to synthesize current evidence for AI across the diagnostic, procedural, and longitudinal management continuum of interventional pain medicine, and to describe the regulatory, reimbursement, and reporting frameworks that govern its use. **STUDY DESIGN**: Narrative review. **SETTING**: Interventional pain management practice in the United States, with reference to international literature and regulation. **METHODS**: PubMed, Scopus, and Google Scholar were searched from inception through October 2026 for publications addressing artificial intelligence, machine learning, deep learning, computer vision, natural language processing, and large language models in pain medicine, spine intervention, regional anesthesia, and neuromodulation. Regulatory and policy documents were obtained from the US Food and Drug Administration, the Centers for Medicare & Medicaid Services, the Office of the National Coordinator for Health Information Technology, the Federal Register, and the European Union. Representative studies were selected to illustrate the breadth and quality of current evidence. **RESULTS**: AI applications span 4 domains: diagnosis, including automated grading of disc degeneration and spinal stenosis on magnetic resonance imaging, vertebral fracture prediction, and objective pain assessment; procedures, including AI-assisted ultrasound anatomy identification for nerve blocks, fluoroscopic and computed tomography-based segmentation and navigation, and robotic needle guidance; treatment selection and outcome 

---

## 8. Facial Expression-based Pain Detection: Development and Validation in the Post-anesthesia Care Unit.

- **PMID**: [42852162](https://pubmed.ncbi.nlm.nih.gov/42852162/)
- **Journal**: Anesthesiology and pain medicine
- **Publication Date**: 2026 Apr 30
- **Authors**: Tarkhan Fazel, Bijani Ali, Alijanpour Shayan, Hamidi Seyed Hossein
- **DOI**: https://doi.org/10.5812/aapm-171818

### Abstract

**BACKGROUND**: Objective pain assessment in non-communicative patients remains challenging. Facial expressions are valid indicators of pain; however, manual coding is not practical. **OBJECTIVES**: This study aimed to develop and validate a real-time facial pain assessment system (FPAS) for detecting pain using deep learning-based facial expression analysis. **METHODS**: This cross-sectional study enrolled 50 postoperative patients in the post-anesthesia care unit (PACU) of a teaching hospital. The system performed parallel processing of facial action units using FaceMesh and emotion recognition using DeepFace, with individual baseline calibration and temporal stabilization. At 1, 5, 10, 15, and 30 minutes after PACU admission, the system generated a 0 - 10 Visual Analog Scale (VAS) pain score and a four-level categorical classification, which were simultaneously compared with patients' self-reported VAS ratings. Pearson correlation, the intraclass correlation coefficient (ICC), linear mixed-effects models, and classification metrics were used. **RESULTS**: Fifty patients (60% female; mean age, 44.6 years) were enrolled. The Pearson correlation between the FPAS and patient self-reported VAS scores was 0.74 (P < 0.001). The ICC was 0.71 (95% CI: 0.64 - 0.77). Pain scores decreased significantly over time with both methods (P < 0.001), and the time × method interaction was not significant (P = 0.11). Categorical emotion classification showed 56% overall accuracy (Cohen's kappa = 0.43, P < 0.001), with the greatest agreement for the neutral class (sensitivity 72%, specificity 85%). For the four-level pain intensity classification, overall accuracy was 78.5%, with sensitivity ranging from 44% (severe pain) to 85% (no pain). **CONCLUSIONS**: The automated FPAS demonstrated a strong correlation and acceptable agreement with patient self-reported VAS scores for postoperative pain monitoring in the PACU, supporting its potential as an adjunctive assessment tool. However, b

---

## 9. A Pilot Within-Subject Study of the Feasibility, Acceptability, and Preliminary Learning Outcomes of AI-Assisted and Manual Concept Mapping Among Anesthesia Technology Students in Small-Group Settings.

- **PMID**: [43054633](https://pubmed.ncbi.nlm.nih.gov/43054633/)
- **Journal**: Advances in medical education and practice
- **Publication Date**: 2026
- **Authors**: Bahramnejad Sara, Jalalkamali Parinaz, Jalalkamali Elnaz, Aalaa Maryam, Shenaee Ali et al.
- **DOI**: https://doi.org/10.2147/AMEP.S649299

### Abstract

**BACKGROUND**: Concept mapping is an effective strategy for organizing information and promoting deep learning in medical education. However, the feasibility and acceptability of manual vs AI-assisted concept mapping in small-group settings, particularly in anesthesia education, remain unclear. This pilot study aimed to explore the feasibility, acceptability, and preliminary learning outcomes of manual and AI-assisted concept mapping among anesthesia technology students in small-group settings. **METHODS**: In this quasi-experimental pilot study, 25 anesthesia students participated in manual and AI-assisted concept-mapping sessions. Learning outcomes were assessed using pre-test and post-test, and satisfaction using a researcher-developed, validated 13-item questionnaire. Data were analyzed using paired t-tests and a linear mixed-effects model (p < 0.05). **RESULTS**: Learning scores improved significantly in manual concept mapping (3.55 ± 1.44 to 6.95 ± 1.62; p < 0.001; Cohen's d = 1.568), but not in the AI-assisted concept mapping (5.36 ± 2.04 to 6.14 ± 2.10; p = 0.234; d = 0.261). The time-by-condition interaction was significant (B = 2.54, 95% CI: 1.10-3.98; p < 0.001), indicating greater improvement in manual concept mapping. Overall satisfaction did not differ significantly (p = 0.085). **CONCLUSION**: Learning outcomes improved significantly in the manual concept mapping condition, whereas the improvement in the AI-assisted condition was not statistically significant. The mixed-effects analysis also indicated a significantly greater pre-to-post learning gain in the manual concept mapping than in the AI-assisted concept mapping. Satisfaction was comparable between methods. These preliminary findings should be interpreted cautiously because method, topic, and order were confounded.

---

## 10. An attention-enhanced hybrid CNN-BiLSTM framework for multiclass epileptic seizure recognition using EEG signals.

- **PMID**: [42903277](https://pubmed.ncbi.nlm.nih.gov/42903277/)
- **Journal**: Frontiers in computational neuroscience
- **Publication Date**: 2026
- **Authors**: Kaur Bobbinpreet, Middha Sheenam, Ali Aleem, Khan Noman, Alhejaili Reham et al.
- **DOI**: https://doi.org/10.3389/fncom.2026.1949040

### Abstract

**INTRODUCTION**: Electroencephalogram (EEG) signal classification plays a pivotal role in brain-computer interfaces (BCIs) and the diagnosis of neurological disorders. However, the non-stationary, non-linear, and low signal-to-noise ratio characteristics of EEG signals make accurate feature extraction challenging. Conventional deep learning approaches often struggle to simultaneously capture localized transient patterns, deep temporal dependencies, and long-range contextual relationships within EEG signals. **METHODS**: To address these challenges, an optimized end-to-end hybrid deep learning framework, termed CNN-BiLSTM-MHSA, is proposed for multiclass epileptic seizure recognition. The architecture sequentially integrates a multilayer one-dimensional Convolutional Neural Network (CNN) for localized feature extraction, a Bidirectional Long Short-Term Memory (BiLSTM) network for capturing forward and backward temporal dependencies, and a Multi-Head Self-Attention (MHSA) mechanism for dynamically emphasizing discriminative neurological events. Robust preprocessing includes Butterworth bandpass filtering, Z-score normalization, and data augmentation using Gaussian noise injection and amplitude scaling. The framework was evaluated on the UCI/Kaggle Epileptic Seizure Recognition dataset comprising 11,500 EEG segments distributed across five classes. **RESULTS**: The proposed framework achieved an overall accuracy of 98.83%, precision of 98.95%, recall (sensitivity) of 98.84%, F1-score of 98.90%, specificity of 99.71%, balanced accuracy of 98.84%, ROC-AUC of 99.80%, and PR-AUC of 99.72%. Class-wise accuracies exceeded 99% for most categories, with one seizure class achieving perfect recognition. Comparative evaluation further demonstrated that the proposed framework outperformed several recent state-of-the-art EEG seizure classification methods. **DISCUSSION**: The superior performance can be attributed to the complementary representation capabilities of the hybrid arch

---
