# Structure-Informed Adaptive Metaheuristics for Continuous Optimization

This repository contains supplementary results for the master's thesis **Structure-Informed Adaptive Metaheuristics for Continuous Optimization** at Nanjing University of Science and Technology.

**Author:** [Muhammad Asad Lal](https://asadlal.tech/)  
**Supervised by:** [Professor Bo Huang](https://huang-njust.github.io/)

> **Notice:** This repository is provided solely for thesis review. Any use, reproduction, or distribution of its contents for other purposes requires prior permission from the thesis author. For inquiries or permission requests, please contact [asad@njust.edu.cn](mailto:asad@njust.edu.cn).

The results are organized by chapter. [FIM](#chapter-3--fim) covers the Father-Inspired Metaheuristic. [AFRC-SHADE](#chapter-4--afrc-shade) covers Augmented Forman-Ricci Curvature-Guided SHADE and its application to multilevel Otsu thresholding of fundus images.

## 📂 Repository Structure

Both chapters use 29 IEEE CEC2017 benchmark functions (F1 and F3–F30) in 10, 30, and 50 dimensions. The Excel workbooks report results for individual functions. The PDF plots show how the algorithms performed during the search.

### Chapter 3 — FIM

📂 [FIM supplementary material](FIM/Supplementary%20Material)

| Thesis section | Supplementary results | Files |
|---|---|---|
| 3.5.1 | Parameter sensitivity in 10D | [K](FIM/Supplementary%20Material/Parameter%20Sensitivity/K.xlsx) · [M](FIM/Supplementary%20Material/Parameter%20Sensitivity/M.xlsx) · [β₀](FIM/Supplementary%20Material/Parameter%20Sensitivity/Beta_0.xlsx) · [N](FIM/Supplementary%20Material/Parameter%20Sensitivity/N.xlsx) |
| 3.5.2 | Best, average, and standard deviation of objective errors | [10D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-%2010D/IEEE%20CEC2017%20-%2010D.xlsx) · [30D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-%2030D/IEEE%20CEC2017%20-%2030D.xlsx) · [50D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-50D/IEEE%20CEC2017%20-%2050D.xlsx) |
| 3.5.4 | Convergence curves for each benchmark function | [10D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-%2010D/Convergence%20curves%20graph%20-%2010D) · [30D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-%2030D/Convergence%20curves%20graph%20-%2030D) · [50D](FIM/Supplementary%20Material/IEEE%20CEC2017%20-50D/Convergence%20curves%20graph%20-%2050D) |
| 3.5.5 | Comparison of FIM with FIM-1 through FIM-4 in 10D | [Ablation.xlsx](FIM/Supplementary%20Material/Ablation/Ablation.xlsx) |

The sensitivity study varies the neighborhood size **K**, the number of weak neighbors **M**, the initial repulsion strength **β₀**, and the population size **N**.

---

### Chapter 4 — AFRC-SHADE

📂 [IEEE CEC2017 Benchmark](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark)

| Thesis section | Supplementary results | Files |
|---|---|---|
| 4.4.2 | Best, mean, and standard deviation of objective errors | [10D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_10D/CEC2017_10D.xlsx) · [30D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_30D/CEC2017_30D.xlsx) · [50D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_50D/CEC2017_50D.xlsx) |
| 4.4.3 | Convergence curves | [10D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_10D/Convergence%20Curve%20Graphs) · [30D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_30D/Convergence%20Curve%20Graphs) · [50D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_50D/Convergence%20Curve%20Graphs) |
| 4.4.3 | Boxplots across independent runs | [10D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_10D/BoxPlots) · [30D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_30D/BoxPlots) · [50D](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/CEC2017_50D/BoxPlots) |
| 4.4.5 | Comparison of AFRC-SHADE with its three variants in 10D | [Ablation results](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/Ablation/CEC2017_10D%20%28Ablation%29.xlsx) |
| 4.4.6 | Parameter sensitivity in 10D, 30D, and 50D | [K](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/Parameter%20Sensitivity/K.xlsx) · [F_min](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/Parameter%20Sensitivity/F_min.xlsx) · [λ](AFRC-SHADE/Supplementary%20Material/IEEE%20CEC2017%20Benchmark/Parameter%20Sensitivity/lambda.xlsx) |

The ablation study compares the full algorithm with three variants. AFRC-SHADE-1 removes curvature guidance, AFRC-SHADE-2 uses only positive-curvature support, and AFRC-SHADE-3 uses only bridge pressure.

The sensitivity study varies the neighborhood size **K**, the minimum scale factor **F_min**, and the strength of the curvature adjustment **λ**.

#### 📂 [Threshold-based Fundus Segmentation](AFRC-SHADE/Supplementary%20Material/Threshold-based%20Fundus%20Segmentation)

Section 4.5 compares six algorithms on eight fundus images from the MESSIDOR dataset. Each image was tested with 6, 12, 15, 20, and 30 thresholds.

- 📄 [Thresholds.xlsx](AFRC-SHADE/Supplementary%20Material/Threshold-based%20Fundus%20Segmentation/Threshold%20values/Thresholds.xlsx) contains 240 best threshold sets. Each worksheet covers one algorithm and all 40 image and threshold combinations.
- 📂 [Histograms](AFRC-SHADE/Supplementary%20Material/Threshold-based%20Fundus%20Segmentation/Histogram) show pixel intensity distributions with and without the selected thresholds.
- 📂 [Segmented Fundus Images](AFRC-SHADE/Supplementary%20Material/Threshold-based%20Fundus%20Segmentation/Segmented%20Fundus%20Images) show the results for each algorithm, image, and threshold count.

The experiment evaluates threshold selection and image reconstruction. It does not establish clinical segmentation accuracy.

---

## 📧 Contact

For any questions about the thesis or supplementary material, please contact [asad@njust.edu.cn](mailto:asad@njust.edu.cn) or [huangbo@njust.edu.cn](mailto:huangbo@njust.edu.cn).
