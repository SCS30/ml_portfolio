# ML portfolio

Machine learning projects on chemical data, by Stuart Smith.

I'm a postdoctoral researcher in synthetic and computational chemistry at Durham University. My research brings together catalysis, computational chemistry, machine learning and high-throughput experimentation. This repository holds self-contained machine learning projects built on public chemistry datasets, each written up so that the reasoning behind every modelling choice is visible, not just the final score.

## Projects

| No. | Project | What it covers |
|-----|---------|----------------|
| 1 | [QSAR biodegradation](project1_qsar_biodegradation/) | Classifying chemicals as readily biodegradable or not from 41 molecular descriptors. Logistic regression, SVM, random forest and XGBoost, cross-validation, class imbalance and SHAP interpretation, compared with the published benchmark. |

## Running the notebooks

Each project folder has its own README, which lists the packages it needs, and a Jupyter notebook that runs from top to bottom. The datasets are downloaded directly from their public sources, so nothing needs to be fetched by hand.
