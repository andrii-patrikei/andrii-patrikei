### Andrii Patrikei

Data scientist in Vernon, BC, open to data science roles in Canada. I work with time-series and sensor data in
R and Python: feature extraction, XGBoost, self-organizing maps (SOM), dynamic time warping and recurrence
analysis. Before Canada I spent four years in research at IT4Innovations National Supercomputing Center,
VSB-Technical University of Ostrava, Czechia.

#### Now: a small AI research team on two home computers

Local language models propose ideas, test them with real code in a sandbox and review each other's work.
Plain code does the scoring. No cloud model runs in the pipeline.

**[Results page with charts](https://andrii-patrikei.github.io/local-llm-benchmark/results/)** ·
[How it works](https://github.com/andrii-patrikei/local-llm-benchmark/blob/main/agents/README.md) ·
[Code](https://github.com/andrii-patrikei/local-llm-benchmark)

| Question | Result so far |
|---|---|
| Can it judge a claim by experiment? | 26 of 26 claims with known answers right in the first two test sets, [33 of 36](https://github.com/andrii-patrikei/local-llm-benchmark/tree/main/agents/results/evals) in two harder ones |
| Is an experiment better than asking the model? | 13 of 13 right by experiment, 9 of 13 by guessing |
| Does the reviewer model catch mistakes? | 8 of 8 planted ones, but none of the 3 wrong verdicts in the harder sets |
| Can it improve a real method? | One night, 389 ideas on movement data from my 2026 paper. The best hint: compare every child with itself. The paper's map then puts 92% instead of 73% of the recordings into the right group, and it is better for all 27 children that were set aside first |

<a href="https://andrii-patrikei.github.io/local-llm-benchmark/results/"><img src="https://raw.githubusercontent.com/andrii-patrikei/local-llm-benchmark/main/images/agents_results.png" width="100%" alt="Left: share of movement recordings of unseen children in the right group for six methods. Every method gains when a child is compared with itself instead of with all children, the published map from 73% to 92%. Right: forecast against experiment for 359 settings, all close to the diagonal."></a>

*Claude Opus 5.6, a cloud model outside the pipeline, ran the two experiments in the picture and helped me write the code.
For the left one, the local models had proposed nearly the same step three times that night, but could not test it.*

#### Paper

Patrikei, Cuberek, Halfar & Martinovič (2026). Essential time series characteristics for human motion analysis
based on Self-Organizing Map clustering. *Acta Gymnica 56*, e2026.004.
[doi:10.5507/ag.2026.004](https://doi.org/10.5507/ag.2026.004): tsfresh, RQA and spectral features,
XGBoost feature selection, SOM clustering of IMU data.

#### Projects

- [partial_discharge_detection](https://github.com/andrii-patrikei/partial_discharge_detection): faults in power
  lines from 8,712 electrical signals, 6% of them faulty (Python, MCC 0.65). A short list of 15 to 20 features does
  almost as well as all of them
- [movement_classification_v2026](https://github.com/andrii-patrikei/movement_classification_v2026): a robust SOM
  for the paper's pipeline, 8.2 points more accurate on unseen children with the paper's own scaling
  ([interactive report](https://andrii-patrikei.github.io/movement_classification_v2026/))
- [okanagan_biodiversity](https://github.com/andrii-patrikei/okanagan_biodiversity): wildlife records around
  Kalamalka Lake joined with BC park, habitat, road and elevation layers in R
  ([interactive report](https://andrii-patrikei.github.io/okanagan_biodiversity/))
- [sp500_spectral_forecasting](https://github.com/andrii-patrikei/sp500_spectral_forecasting): ARMA, ridge and LSTM
  forecasts under walk-forward validation, and how a common filtering step leaks future data, with unit tests for the leak
- [dtwsom](https://github.com/andrii-patrikei/dtwsom): R package, SOMs for variable-length time series with DTW
- [chaos-rcpp](https://github.com/andrii-patrikei/chaos-rcpp): R package, chaotic systems at controlled precision,
  Lyapunov spectra, RQA, DMD/HAVOK
- [novel_SOM](https://github.com/andrii-patrikei/novel_SOM): 17 SOM variants benchmarked, with a precision ladder
  from fp32 to 256-bit MPFR
- [local-llm-benchmark](https://github.com/andrii-patrikei/local-llm-benchmark): besides the research team, a 3-bit local
  LLM (Qwen4-35B-A3B, one 16 GB GPU) tested as a coding agent on scientific code and compared with Claude

**Tools:** R · Python · C++ (Rcpp) · XGBoost · scikit-learn · PyTorch · tsfresh · SOM (kohonen, aweSOM) · DTW · RQA ·
sf and terra · Git · local LLMs (llama.cpp, MCP)

[ORCID](https://orcid.org/0000-0003-2015-4843) · [LinkedIn](https://www.linkedin.com/in/andrii-patrikei) · andriipatrikei@gmail.com
