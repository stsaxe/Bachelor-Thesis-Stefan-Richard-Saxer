# Dataset Generation and Feature Extraction for High-Traffic Environment Personal Tracker Identification

![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![License](https://img.shields.io/badge/License-Apache--2.0-green)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-blue)
![Thesis](https://img.shields.io/badge/UZH-Bachelor%20Thesis-lightgrey)

This repository contains the source code, Jupyter notebooks, figures, trained artifacts, and dataset links for my Bachelor thesis at the **Communication Systems Group, Department of Informatics, University of Zurich**.

The thesis investigates whether **Bluetooth Low Energy (BLE) tracking devices** (such as Apple's AirTag) and their operating states can be identified from their transmitted BLE packets in **high-traffic real-world environments**. The project covers the full applied machine-learning workflow: packet capture, packet dissection, data cleaning, labeling, feature extraction, exploratory analysis, supervised classification, model comparison, and inference on real-world BLE traffic.

The **written thesis as a PDF** can be found here:  
[Bachelor Thesis Stefan Richard Saxer.pdf](./Bachelor%20Thesis%20Stefan%20Richard%20Saxer.pdf)

This thesis was awarded the [**KuVS Prize for Best Bachelor Thesis 2024**](https://kuvs.de/netsys/2025/program) at NetSys 2025. The follow-up Master thesis repository can be found under the following link. It expands the Bachelor thesis approach by incorporating byte-level packet inspection with novel, scalable transformer architectures for traffic classification.   
[Master-Thesis-Stefan-Richard-Saxer](https://github.com/stsaxe/Master-Thesis-Stefan-Richard-Saxer)

## Repository map

| Path | Contents |
|---|---|
| [`notebooks`](./notebooks) | Main Jupyter notebooks covered in the written thesis |
| [`notebooks_final_presentation`](./notebooks_final_presentation) | Notebooks used for the final presentation |
| [`src`](./src) | Python source code, helper functions, tests, plotting utilities, and the Task-Group-Framework |
| [`src/pre_processing`](./src/pre_processing) | Custom data-processing framework: tasks, task groups, flags, executors, interfaces, and queue logic |
| [`src/plotting`](./src/plotting) | Plotting utilities used throughout the notebooks |
| [`src/tests`](./src/tests) | Tests for the Python source code |
| [`plots`](./plots) | All generated plots from the thesis notebooks |
| [`plots/modeling`](./plots/modeling) | Model-level plots, including confusion matrices and feature-importance plots |
| [`plots/modeling_plots`](./plots/modeling_plots) | Feature-distribution plots for the final modeling classes |
| [`plots/inference`](./plots/inference) | Plots generated for the real-world inference dataset |
| [`tables/modeling`](./tables/modeling) | Classification reports for the final machine-learning models |
| [`pickle_objects`](./pickle_objects) | Pickled models, scalers, and pipeline objects used by the notebooks |
| [`wireshark_profile`](./wireshark_profile) | Wireshark profile used to export captured packets from PCAP to CSV |
| [`LICENSE.md`](./LICENSE.md) | Apache 2.0 license |

The data folder is not part of the GitHub repository because the dataset is too large. It is instead hosted on Kaggle:

[BLE Packets from Tracking Devices](https://www.kaggle.com/datasets/stefansaxer/ble-packets-from-tracking-devices)

To execute the notebooks locally, download the Kaggle dataset and place the extracted `data` folder in the top-level repository directory. Local execution requires **Python 3.12 or later**.

## Technical problem

Personal BLE trackers such as AirTags, SmartTags, and Tile trackers are designed to be small, energy-efficient devices that can be located through vendor-specific tracking networks. They typically do not contain GPS or cellular modems. Instead, they periodically broadcast BLE advertising packets. Nearby finder devices, usually smartphones belonging to the same tracking ecosystem, can receive these BLE packets and help upload encrypted location reports to the vendor's backend.

This creates a privacy-relevant detection problem: if a potentially unwanted tracker is hidden nearby, it may be difficult to find physically, but it still has to emit BLE packets to be located by its tracking network. The central idea of this thesis is therefore to treat tracker detection as a **machine-learning classification problem on BLE packet features**.

The thesis does not merely distinguish between "tracker" and "non-tracker". It extends the task to **categorical classification** of tracker types and states, because the privacy relevance of a device depends on its state. For example, a tracker in a `lost` state (far away from the owner's iPhone) is more suspicious than a tracker in a `nearby` state (very close to the owner's iPhone), because the latter is likely close to its legitimate owner device, and therefore the tracker belonging to the invidiual (no privacy risk)

## Domain model

The project uses a broad definition of BLE trackers. A "tracker" is any device that is trackable through a Bluetooth-based tracking network. This includes conventional tracking tags such as AirTags and SmartTags, but also Apple devices that participate in Apple's Find My ecosystem.

The final modeling classes are:

| Class | Interpretation |
|---|---|
| `FindMy Tracker (lost)` | Find My-compatible tracker away from its owner device |
| `FindMy Tracker (nearby)` | Find My-compatible tracker close to its owner device |
| `FindMy Tracker (unpaired)` | Find My-compatible tracker not yet paired |
| `SmartTag (lost)` | Samsung SmartTag in lost state |
| `SmartTag (nearby)` | Samsung SmartTag close to owner device |
| `Tile (lost)` | Tile tracker in lost state |
| `iDevice` | Apple device class without additional Find My state split |
| `iDevice FindMy offline` | Apple device with Find My behavior while offline |
| `iDevice FindMy online` | Apple device with Find My behavior while online |
| `other Device` | Non-tracker / background BLE device class |

A practical complication is that BLE classification is not always physical-device classification. BLE packets contain **source addresses**, but a single physical device can use multiple source addresses. Therefore, the thesis models packets and source addresses, then aggregates predictions where needed.

## BLE packet features

The feature-engineering step relies on the BLE advertising packet structure. For this project, the relevant information is mainly contained in the **Advertising Physical Channel PDU**, especially its header, payload, advertisement data types, manufacturer-specific data, service UUIDs, and service data.

Examples of extracted or derived feature groups include:

- PDU type
- BLE advertising channel
- packet length
- header length
- manufacturer-specific data length
- service data length
- advertisement data types
- company identifiers
- service UUIDs
- Apple Continuity type features
- SmartTag-specific type features
- source address
- timestamps and packet-rate-derived features

The analysis notebooks use these features to understand class separability before modeling. The corresponding feature-distribution plots are stored in [`plots/modeling_plots`](./plots/modeling_plots), for example:

- [`Company ID - Modeling Classes.png`](./plots/modeling_plots/Company%20ID%20-%20Modeling%20Classes.png)
- [`PDU Type - Modeling Classes.png`](./plots/modeling_plots/PDU%20Type%20-%20Modeling%20Classes.png)
- [`Average Packet Rate - Modeling Classes.png`](./plots/modeling_plots/Average%20Packet%20Rate%20-%20Modeling%20Classes.png)
- [`UUIDs - Modeling Classes.png`](./plots/modeling_plots/UUIDs%20-%20Modeling%20Classes.png)

## Dataset

The dataset was generated specifically for this thesis because no suitable public dataset was available for categorical BLE tracker classification.

High-level dataset characteristics:

| Property                      | Description                                                                                       |
|-------------------------------|---------------------------------------------------------------------------------------------------|
| Size                          | More than 600 hours of BLE traffic                                                                |
| Packet count                  | More than 30 million captured Bluetooth packets                                                   |
| Capture hardware              | nRF52840 DK Bluetooth sniffer                                                                     |
| Packet dissection             | Wireshark                                                                                         |
| Controlled captures           | Devices were captured in an isolated setting (Faraday-cage)                                       |
| Device coverage               | Find My trackers, Samsung SmartTag, Tile, AirPods, iPhones, iPads, MacBooks, and other BLE devices |
| Device/Tracker state coverage | Relevant tracker states such as lost, nearby, unpaired, online, and offline                       |
| Real-world inference data     | BLE traffic captured at Zurich main station during afternoon rush hour                            |

The public dataset is available here:

[https://www.kaggle.com/datasets/stefansaxer/ble-packets-from-tracking-devices](https://www.kaggle.com/datasets/stefansaxer/ble-packets-from-tracking-devices)

## Processing architecture: Task-Group-Framework

A large part of the project is not only the ML model itself, but the data-processing infrastructure around it. The thesis required repeated execution of similar but not identical preprocessing pipelines across many devices, states, and experimental variants. Implementing a separate pipeline for every combination would have produced a large amount of duplicated and hard-to-maintain code.

For that reason, this repository contains a custom **Task-Group-Framework** in [`src/pre_processing`](./src/pre_processing). It provides a lightweight abstraction for runtime-configurable data pipelines.

The framework consists of four main structural elements:

| Element | Role |
|---|---|
| `Executor` | Executes concrete processing logic |
| `Task` | Atomic processing step |
| `TaskGroup` | Nested group of tasks and/or other task groups |
| `Flag` | Runtime switch that activates or deactivates parts of the pipeline |

The most important design choice is that one pipeline can be reused across many configurations by switching individual tasks on or off at runtime. This was useful for analysis, modeling, inference, and repeated experiments with different preprocessing variants.

The introductory notebook to the framework can be found here:

[`IntroductionToTaskGroupFramework.ipynb`](./notebooks/IntroductionToTaskGroupFramework.ipynb)

## Notebook workflow

A useful technical reading order / execution order is:

| Step | Notebook | Purpose |
|---:|---|---|
| 1 | [`Introduction.ipynb`](./notebooks/Introduction.ipynb) | Initial feasibility experiments and early feature analysis |
| 2 | [`AnalysisPipeline.ipynb`](./notebooks/AnalysisPipeline.ipynb) | Construction and execution of the analysis preprocessing pipeline |
| 3 | [`AnalysisPlots.ipynb`](./notebooks/AnalysisPlots.ipynb) | Exploratory analysis of BLE packet features by device and state |
| 4 | [`IntroductionToTaskGroupFramework.ipynb`](./notebooks/IntroductionToTaskGroupFramework.ipynb) | Standalone explanation of the custom pipeline framework |
| 5 | [`ModelingPipeline.ipynb`](./notebooks/ModelingPipeline.ipynb) | Preprocessing, labeling, and feature construction for modeling |
| 6 | [`Modeling.ipynb`](./notebooks/Modeling.ipynb) | Training and evaluation of the machine-learning models |
| 7 | [`ModelingPlots.ipynb`](./notebooks/ModelingPlots.ipynb) | Analysis of features of modeling classes |
| 8 | [`Inference.ipynb`](./notebooks/Inference.ipynb) | Application of the selected model to real-world BLE traffic|

## Modeling approaches

The thesis compares several modeling strategies:

### 1. Packet classification

Each BLE packet is transformed into a feature vector and classified individually. This is the most direct and practically applicable approach because a single packet can already be classified. It also avoids the need for long observation windows.

### 2. Aggregated packet-rate classification

Packets are grouped by source address and resampled over time windows. This incorporates packet-rate information, but it introduces a practical trade-off: longer windows contain more temporal information, but fewer source addresses can be classified because many real-world devices are observed only briefly.

## ML model architectures

### 1. Neural-network classifier

A feed-forward neural network is trained on the engineered packet-level feature vectors. This model can output class probabilities, which is useful for confidence-based thresholding during inference.

### 2. Self-training classifier

A semi-supervised self-training variant extends the neural-network approach. This model was selected for real-world inference because it combines strong closed-set performance with probability outputs that can be used for thresholding uncertain predictions.

### 3. Decision tree

The decision tree performs very well and is interpretable through feature importance and tree visualization. However, the thesis selects the self-training classifier for inference because probability/confidence behavior is more useful for handling uncertain real-world samples.

### 4. Packet-rate model

The packet-rate model explicitly incorporates temporal packet-rate information, using the approach 2 from modeling approaches. It performs well after filtering generated zero rows, but it is less practically applicable because it cannot classify all source addresses in the same way as simple packet-level models.

## Results

The final closed-set evaluation uses balanced test sets. The classification reports are stored in [`tables/modeling`](./tables/modeling), and the matching confusion matrices are stored in [`plots/modeling`](./plots/modeling).

| Model | Accuracy | Report | Confusion matrix |
|---|---:|---|---|
| Neural Network | 0.997 | [`Classification Report - Neural Network.csv`](./tables/modeling/Classification%20Report%20-%20Neural%20Network.csv) | [`Confusion Matrix - Neural Network.png`](./plots/modeling/Confusion%20Matrix%20-%20Neural%20Network.png) |
| Neural Network with synthetic data | 0.997 | [`Classification Report - Neural Network with synthetic Data.csv`](./tables/modeling/Classification%20Report%20-%20Neural%20Network%20with%20synthetic%20Data.csv) | [`Confusion Matrix - Neural Network with synthetic Data.png`](./plots/modeling/Confusion%20Matrix%20-%20Neural%20Network%20with%20synthetic%20Data.png) |
| Self-training classifier | 0.998 | [`Classification Report - SelfTrainer.csv`](./tables/modeling/Classification%20Report%20-%20SelfTrainer.csv) | [`Confusion Matrix - SelfTrainer.png`](./plots/modeling/Confusion%20Matrix%20-%20SelfTrainer.png) |
| Decision tree | 0.998 | [`Classification Report - Decision Tree.csv`](./tables/modeling/Classification%20Report%20-%20Decision%20Tree.csv) | [`Confusion Matrix - Decision Tree.png`](./plots/modeling/Confusion%20Matrix%20-%20Decision%20Tree.png) |
| Packet-rate model | 0.969 | [`Classification Report - Rate Model.csv`](./tables/modeling/Classification%20Report%20-%20Rate%20Model.csv) | [`Confusion Matrix - Rate Model.png`](./plots/modeling/Confusion%20Matrix%20-%20Rate%20Model.png) |
| Packet-rate model, filtered | 0.996 | [`Classification Report - Rate Model (filtered).csv`](./tables/modeling/Classification%20Report%20-%20Rate%20Model%20(filtered).csv) | [`Confusion Matrix - Rate Model (filtered).png`](./plots/modeling/Confusion%20Matrix%20-%20Rate%20Model%20(filtered).png) |

The strongest closed-set models are the **self-training classifier** and the **decision tree**, both reaching **0.998 accuracy**. The neural-network variants reach **0.997 accuracy**. The unfiltered packet-rate model performs worse, mainly because temporal aggregation introduces additional constraints and generated zero rows; after filtering, the rate model improves to **0.996 accuracy**.

### Self-training classifier confusion matrix

The self-training classifier was selected for inference because it combines high closed-set accuracy with confidence outputs useful for thresholding uncertain predictions.

<p align="center">
  <img src="./plots/modeling/Confusion%20Matrix%20-%20SelfTrainer.png" width="700" alt="Confusion matrix of the self-training classifier">
</p>

### Decision-tree feature importance

The decision tree is useful as an interpretability baseline because feature-importance plots make it easier to inspect which engineered BLE features drive the classification.

<p align="center">
  <img src="./plots/modeling/Feature%20Importance%20-%20Decision%20Tree.png" width="700" alt="Decision-tree feature importance">
</p>

The complete model plots are available in [`plots/modeling`](./plots/modeling).

## Real-world inference

The final inference experiment applies the selected model to BLE packets captured at **Zurich main station** during afternoon rush hour. Unlike the closed-set test data, this setting has no complete ground-truth labels, so the evaluation is qualitative rather than confusion-matrix based.

The inference analysis checks whether the predicted classes show plausible BLE feature distributions. For example, packets predicted as Samsung SmartTag should show Samsung-related UUIDs or company identifiers rather than unrelated vendor features. The plots used for this analysis are available in [`plots/inference`](./plots/inference).

Useful inference plots include:

- [`Device Count - Inference.png`](./plots/inference/Device%20Count%20-%20Inference.png)
- [`Company ID - Inference.png`](./plots/inference/Company%20ID%20-%20Inference.png)
- [`PDU Type - Inference.png`](./plots/inference/PDU%20Type%20-%20Inference.png)
- [`Average Packet Rate - Inference.png`](./plots/inference/Average%20Packet%20Rate%20-%20Inference.png)
- [`UUIDs - Inference.png`](./plots/inference/UUIDs%20-%20Inference.png)

<p align="center">
  <img src="./plots/inference/Device%20Count%20-%20Inference.png" width="700" alt="Predicted device count by class in the Zurich HB inference data">
</p>

## Main technical contributions

1. **Large BLE tracker dataset**  
   More than 600 hours and more than 30 million BLE packets were captured, processed, and published.

2. **Categorical BLE tracker/state classification**  
   The project extends binary tracker detection toward multi-class classification of tracker types and states.

3. **Domain-specific feature engineering**  
   BLE protocol structure was converted into ML-ready features, including PDU-level, advertisement-data-level, manufacturer-level, UUID-level, and packet-rate features.

4. **Custom runtime-configurable pipeline framework**  
   The Task-Group-Framework supports flexible reuse of preprocessing logic across many device/state/modeling configurations.

5. **Model comparison with practical inference criteria**  
   Models were compared not only by closed-set accuracy but also by applicability to real-world high-traffic inference.

6. **Real-world evaluation setting**  
   The selected classifier was applied to BLE traffic captured at Zurich main station, with qualitative validation through feature-distribution plots.


## License

This repository is released under the [Apache License 2.0](./LICENSE.md).

## Author

**Stefan Richard Saxer**  
Bachelor thesis, University of Zurich  
Department of Informatics, Communication Systems Group  
Supervisor: Katharina O.E. Müller, Weijie Niu, Prof. Dr. Burkhard Stiller
