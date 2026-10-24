To address the problem statement effectively, your modeling strategy should target three specific analytical layers: forecasting COE premiums, detecting structural shifts/convergence between Category A and B, and simulating counterfactual policy outcomes (merged categories or feebate designs).

1. Premium Forecasting & Convergence Modeling

The task requires evaluating whether Cat A and Cat B premiums are converging and predicting upcoming bidding exercises against simple baselines (like rolling averages).

Vector Autoregression (VAR / VECM): Because Cat A and Cat B premiums interact and react to mutual quota releases and cross-elasticity, a multivariate time-series framework is ideal. If both premium series share an underlying equilibrium, a Vector Error Correction Model (VECM) directly tests for cointegration while isolating whether recent price convergence is a permanent structural state or short-term fluctuation.

LightGBM / XGBoost Regressor (with Lagged Features): Tabular gradient boosting models consistently outperform classical time-series models on competitive bidding data. You can engineer features such as bid-to-quota ratios ($Bids\_Received / Quota$), rolling bid momentum, EV registration shares from Dataset 2, and calendar cycle features.

Structural Break Detection (PELT / Ruptures): To empirically demonstrate when the Cat A/B boundary began failing to separate luxury from mass-market buyers (especially with EV tuning), use change-point detection algorithms (like Pruned Exact Linear Time) on the Cat B–Cat A spread.

2. Market Segmentation & Boundary Failure Assessment

To prove whether the current Cat A threshold (engine size $\le 1600\text{cc}$ and power $\le 110\text{kW} / 150\text{hp}$ for EVs) still cleanly separates mass-market from higher-value cars:

Unsupervised Clustering (Gaussian Mixture Models / K-Means): Cluster newly registered car models across horsepower, kilowatt rating, fuel type, and proxy market tiers. If high-end EV makes (e.g., tuned luxury brands) cluster firmly inside Category A clusters, you have empirical proof of boundary breakdown.

Logistic Regression / Decision Tree Classifier (Audit Tool): Train a shallow decision tree or logistic classifier predicting high-value vehicle makes using only the regulatory threshold variables. High misclassification rates (luxury cars falling into the Cat A bucket) offer an intuitive slide graphic for non-technical policymakers.

3. Policy Counterfactuals & Simulation (Merger vs. Feebates)

The brief specifically asks for a projection of hypothetical merged premiums and an assessment of three-band vs. five-band feebate structures.

Bidding Cleared Price Simulation (Supply-Demand Curve Estimation): Model the aggregate demand curve by estimating price elasticity of bids ($\ln(Bids) \sim \ln(Premium)$). In a merged category scenario, combine Cat A and Cat B quotas ($Quota_{merged} = Quota_A + Quota_B$) and invert the aggregate demand function to simulate what the single clearing price would have been historically.

Quantile Regression for Feebate Banding: Fit quantile regressors on Open Market Value (OMV) and clearing price distributions to determine optimal, data-driven cutoffs for the 3-band or 5-band feebate structure. This balances revenue neutrality while insulating genuine entry-level buyers from luxury surcharges.

Would you like an example workflow or feature engineering pipeline to join the monthly registration data with the bi-weekly COE bidding rounds?

**Network Co-Registration Graphs (Community Detection)**
Construct a dynamic correlation network using `NetworkX` where nodes represent car makes and fuel types from Dataset 2, and edges represent the Pearson or partial correlation of their monthly registration volumes. By applying community detection algorithms (like Louvain or Girvan-Newman) across different time windows, you can mathematically demonstrate if luxury EV brands are migrating into the same topological cluster as mass-market internal combustion engine (ICE) vehicles. Exporting these network topologies via `Gephi` or `matplotlib` into your slide deck directly addresses the 25% judging criteria for Data Visualisation and the 25% criteria for Analytical Rigour. Since all analysis must be strictly produced in Python within `main.ipynb`, ensure your network generation code is fully contained within the notebook.

**Mixed-Integer Linear Programming (MILP) for Feebate Design**
Target the bonus objective of comparing three-band and five-band feebate designs by formulating an optimization problem using `gurobipy`. You can set the objective function to minimize the price variance for mass-market buyers, subject to the explicit policy constraints: the rebate/surcharge is capped at $15,000, the system must maintain revenue neutrality, and the structure is restricted to exactly three or five discrete bands. This provides a mathematically rigorous policy recommendation rather than relying on arbitrary median splits, satisfying the requirement for clear, actionable, data-driven answers.

**Formal Structural Break Testing**
The modelling guidelines explicitly recommend accounting for structural breaks. Instead of visually estimating when Category A and B premiums converged, apply rigorous mathematical tests such as the Chow test or Bai-Perron test on the Cat A-B premium gap. This mathematically isolates the exact month the market dynamics shifted, which you can then cross-reference with the monthly aggregated EV market share from Dataset 2 to prove whether EV tuning is the primary causal driver of the category breakdown.

**Hypothetical Premium Simulation**
Because merged-category premiums are unobservable, the guidelines require you to state clear assumptions and test their sensitivity. Construct a mathematical baseline by calculating the quota-weighted average of Category A and B. To add rigour, you can model the aggregate bidding pressure by combining the quotas and bids received from both categories, and use time-based splits to validate your simulated premium against the baseline historical prices. Be sure to dedicate a slide to separating what the data explicitly shows from these mathematical assumptions and speculations.

Here are specific ways you can apply network science and graph theory to rigorously model the breakdown of the COE system, relying entirely on Python to meet the submission requirements.

**1. Bipartite Link Prediction for Category Migration**
You can structure the market as a bipartite graph where one set of nodes represents car makes and fuel types from Dataset 2, and the other set represents the A/B categories or proxy market tiers. Drawing on approaches used in link prediction models to forecast corporate consolidation or mergers, you can treat the encroachment of luxury EVs into the mass-market space as an evolving temporal network. By training a Graph Neural Network (GNN) on the monthly registration data, you can learn the dynamic node embeddings of these car brands. This allows you to mathematically predict the probability of high-end brands establishing permanent "links" to the mass-market category over time, rigorously forecasting the boundary failure.

**2. Competitive Substitution Networks via Cross-Correlation**
To empirically answer whether the current system still separates mass-market from higher-value cars, model the competitive ecosystem as a weighted, undirected graph. You can utilize clean, vectorized operations to compute a rolling correlation matrix of monthly registration volumes across all car makes. Feed this adjacency matrix into `NetworkX`, where nodes are brands and edge weights represent market substitution effects (e.g., negative correlation when demand shifts between a mass-market ICE vehicle and a tuned EV).

Exporting this topology to `Gephi` to run community detection algorithms (like Louvain) will allow you to generate powerful slide visuals. If the community detection shows luxury EV makes structurally migrating into the exact same topological cluster as traditional mass-market vehicles, you have mathematically proven the boundary breakdown.

**3. Centrality Measures to Identify Market Drivers**
Within that same substitution network, you can compute Eigenvector or Betweenness centrality for each car make. If tuned luxury EVs emerge as highly central nodes that are actively bridging the historical structural gap between the mass-market and luxury clusters, it provides compelling evidence that they are disrupting the ecosystem and pricing out ordinary buyers. This directly supports the narrative needed to evaluate the LTA's proposal, while fulfilling the judging criteria for high analytical rigour.