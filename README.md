# Solafune: Construction Cost Prediction

## Overview

Estimating construction costs accurately is essential for urban planning, infrastructure investment, and risk management in both public and private sectors. Traditional cost estimation methods often rely on limited survey data, outdated price indices, or subjective expert judgment, making them slow to update and difficult to scale across regions. At the same time, rapid changes in material prices, labor markets, and development patterns can quickly erode the reliability of static models. Integrating macroeconomic indicators with detailed remote sensing observations—such as land use, building density, and development intensity—offers a new pathway to more granular, timely, and objective estimates of construction cost per square meter. There is a growing need for robust models that can generalize across countries and economic cycles, and that remain stable when exposed to noisy, heterogeneous real-world data.

Solafune's Competition platform invites users worldwide to participate in a unique Construction Cost Per Square Meter Estimation challenge aimed at addressing this critical problem. Using a combination of economic data and satellite-derived features, participants will be tasked with building and validating regression models that produce accurate, spatially aware cost estimates under diverse conditions. The competition encourages innovation at the intersection of machine learning, econometrics, and geospatial analytics, with direct applications in insurance, disaster recovery, infrastructure planning, and housing policy. Evaluation will focus on accuracy, robustness across regions and time periods, and the ability to handle outliers and data sparsity. Top-performing solutions will be recognized and may inform next-generation tools for scalable, data-driven cost assessment in real-world decision-making workflows.

## Evaluation method
The evaluation metric is the Root Mean Squared Logarithmic Error (RMSLE) in the Regression task.

The definition of the evaluation metric is as follows.

```math
RMSLE = \sqrt{(\frac{1}{N}\sum_{i=1}^N{(\log(y_i+1) - \log(\hat{y_i} + 1)})^2}
```

## Data summary
### evaluation_dataset.zip
- File type: zip
- File count: 2049
- Data description: Evaluation set of tabular data and composite data.

### train_dataset.zip
- File type: zip
- File count: 2049
- Data description: Train set of tabular data and composite data.

### sample_submission.csv
- File type: csv
- File count: 1
- Data description:	Sample file for submit
