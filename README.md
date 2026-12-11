# AR Dog: Personalization and Physical Embedding

Data, code, and materials for an exploratory study with children and adolescents (ages 11 to 16) on the use of an AR dog. The study examines how the **personalizability** of the AR dog and its **physical embedding** (a dog bed) affect user experience, attachment, and affect.

## Titel
ARDog – The influence of personalization and physical embedding on the user experience of an AR dog among children and adolescents

> **Status (December 2026):** Data collection is ongoing. It started on 4 December 2026 and is planned to run until March 2027. The study was preregistered on OSF on 2 December 2026 (https://osf.io/xwqmb) and has ethics approval (see [Ethics and data protection](#ethics-and-data-protection)).
>
> Analysis scripts, the randomization code, and the datasets are not yet available in this repository. They will be made available later, around the publication of the results, which is planned for autumn 2027.

## Keywords
- Augmented Reality
- AR
- AAI
- children
- dog
- adolescents


## Abstract
The aim of this exploratory study is to gain initial insights into how children and adolescents experience an augmented reality dog (AR dog) in an augmented reality app (AR app), and which differences in user experience, emotional experience, and perceived attachment to the virtual dog arise under different degrees of personalizability and physical embedding. To this end, a mixed-methods approach is used that combines a randomized 2 × 2 factorial experimental design with qualitative interviews and a creative drawing task. Two factors are varied: (1) the personalizability of the AR dog (barely vs. highly personalizable) and (2) physical embedding through a real dog bed (with vs. without dog bed). Possible differences between the conditions, as well as the interplay of the two design features, are examined in an exploratory manner.

Children and adolescents aged 11 to 16 years take part in the study. After written consent has been obtained from parents or legal guardians and the participants have given their assent, they are randomly assigned to one of four experimental conditions. Before using the AR app, current emotional experience is assessed with the Positive and Negative Affect Schedule for Children (PANAS-C). Participants then interact with the AR dog for about 15 minutes. After use, emotional experience is assessed again, together with attachment to the virtual dog and user experience, using standardized questionnaires. Semi-structured interviews and a creative drawing task serve to capture subjective experiences and suggestions for improvement.

The study serves the exploratory description and estimation of possible differences and the development and refinement of hypotheses for future studies. Confirmatory hypothesis testing is not planned. The results are intended in particular to support the further development of the AR app and the planning of subsequent research. Participation involves no foreseeable risks beyond those of everyday use of digital apps. Minor burdens may arise from completing the questionnaires and from using a smartphone. Participation is voluntary and can be ended at any time without giving reasons.


## Introduction
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX


## Contents

- [Study overview](#study-overview)
- [Conditions](#conditions)
- [Measures](#measures)
- [Repository structure](#repository-structure)
- [Data](#data)
- [Reproducing the analysis](#reproducing-the-analysis)
- [Randomization](#randomization)
- [Ethics and data protection](#ethics-and-data-protection)
- [License](#license)
- [Citation](#citation)
- [Contact](#contact)

## Study overview

- **Design:** randomized 2 × 2 factorial between-subjects design (personalization × dog bed)
- **Sample:** target of 160 to 192 children and adolescents (ages 11 to 16), about 40 to 48 per condition
- **Procedure:** individual sessions of about 57 minutes, run by students; 15 minutes of interaction with the AR dog
- **Nature of the study:** exploratory. The focus is on effect estimates with 95% confidence intervals, not confirmatory tests. Analyses that were not preregistered are labeled as such.
- **Research questions:** differences in user experience, attachment, and change in affect between the personalization conditions and between the dog-bed conditions, plus indications of an interplay between the two factors
- **Qualitative component:** interviews and drawings from all participants, to inform further development of the app

The full analysis plan is in [`01_docs/AnalysisPlan.pdf`](01_docs/AnalysisPlan.pdf) and in the OSF preregistration.

## Conditions

| Condition | Personalization of the AR dog | Physical dog bed |
|-----------|-------------------------------|------------------|
| A | highly personalizable | with dog bed |
| B | highly personalizable | without dog bed |
| C | barely personalizable | with dog bed |
| D | barely personalizable | without dog bed |

## Measures

| Construct | Instrument | Timing |
|-----------|-----------|--------|
| Positive and negative affect | PANAS-C (27 items, 5-point; German translation, adapted to self-report) | before and after the interaction |
| Attachment to the AR dog | LAPS, adapted short version (5 items, 4-point) | after the interaction |
| User experience | UEQ, simplified version for children (26 items, 7-point, six scales) | after the interaction |
| Intention to use | 3 items based on the Technology Acceptance Model (7-point) | after the interaction |
| Manipulation check | Experimenter rating (2 items) | after the session |
| Demographics | Questionnaire (age, gender, pets, experience with dogs and technology, etc.) | before the interaction |

The item wording of all questionnaires, the manipulation check and the interview guide is documented in `01_docs/materials/Items.md`. Because of the rights to the instruments, this file is not part of the public repository; it is available from the authors on request.

## Repository structure

```
.
├── README.md / 
├── ARDog_R.Rproj
├── renv/ · renv.lock · .Rprofile      # R environment (do not edit)
├── 01_docs/
│   ├── AnalysisPlan.pdf               # preregistered analysis plan
│   └── materials/
│       ├── Codebook.md                # variable descriptions
│       ├── Deviations.md              # deviations from the preregistration (generated)
│       └── Items.md                   # item wording and interview guide (not public)
├── 02_ARDog_Random/                   # R/Shiny allocation application
├── 03_data/
│   ├── rohdaten/                      # not published (see Data section)
│   └── daten/                         # anonymized output of 01_DatenZusammen.R
├── 04_analysis/
│   ├── 01_DatenZusammen.R             # import, merging, data preparation
│   └── 02_Analysis_ARDog.R            # main and sensitivity models
└── 05_output/                         # figures and tables
```

## Data

The quantitative data will be published in **pseudonymized form** once data collection and analysis are complete (planned for autumn 2027, around the publication of the results). They are not yet included in this repository.

**Not included:**
- Date of birth
- Timestamps (derived variables such as the flag for implausible questionnaires and the approximated interaction duration are included)
- Free-text responses
- Experimenter initials (replaced by an anonymous code)
- Interview recordings, transcripts, and drawings

Participants are identified by a study ID that links to the allocation log. Variables are described in the [codebook](01_docs/materials/Codebook.md). Exclusion codes in the recruitment list:

| Code | Reason |
|------|--------|
| 1 | Screening failure |
| 2 | Self-exclusion |
| 3 | Drop-out |
| 4 | De-duplication |
| 5 | Researcher exclusion |

## Reproducing the analysis

The analysis scripts will be added to this repository together with the data (planned for autumn 2027). The steps below describe how the analysis can be reproduced once they are available.

Requirements: R [version] and the packages recorded in `renv.lock`.

```r
# Restore packages
install.packages("renv")
renv::restore()

# Run the analysis
source("04_analysis/01_DatenZusammen.R")   # requires access to the raw data or to Qualtrics
source("04_analysis/02_Analysis_ARDog.R")
```

Without access to the raw data, you can run `02_Analysis_ARDog.R` directly on the dataset in `03_data/daten/`.

The models (core model and sensitivity models with experimenter, covariates, robust methods, and multiple imputation) are described in the analysis plan. Deviations from the plan are justified and documented in [`01_docs/materials/Deviations.md`](01_docs/materials/Deviations.md); this file is generated automatically from the deviation log `04_analysis/Abweichungsprotokoll.xlsx` whenever the report `04_analysis/03_Bericht_Manuskript.qmd` is rendered.

## Randomization

Allocation uses a web application (R/Shiny) with block randomization within two age blocks (11 to 13 and 14 to 16 years), with randomly chosen block sizes of 8, 12, or 16 (only 8 toward the end). Allocation runs continuously across all experimenters. The experimenter sees the condition only after entering the study ID and age. The code is in [`02_ARDog_Random/`](02_ARDog_Random/) and will be made available together with the analysis scripts.

## Ethics and data protection

- Ethics approval: Project IRB #2026-027
- Participation only with written consent of parents or legal guardians
- Original consent forms and data are retained for ten years; access is restricted to the research team
- The published data contain no directly identifying information. Please do not attempt to re-identify participants.

## License

- Code: CC BY 4.0
- Data and materials: CC BY 4.0

## Citation

[Schreiner, L., Hediger, K.] ([year]). *AR Dog: Personalization and Physical Embedding* [dataset and code]. (https://osf.io/xwqmb)/GitHub. [DOI or URL]

## Contact

Schreiner Leonie, leonie.schreiner@unilu.ch, https://orcid.org/0009-0005-5063-7338
University of Lucerne
