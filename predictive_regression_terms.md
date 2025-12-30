| Term            | Full name                         | What it measures (plain words)         | Formula                              |
| --------------- | --------------------------------- | -------------------------------------- | ------------------------------------ |
| (f(x))          | Prediction function / model       | The rule that maps inputs → prediction | (f(x_i)=\hat y_i)                    |
| (\hat y_i)      | Predicted value                   | Model’s guess for observation (i)      | (\hat y_i = f(x_i))                  |
| (y_i)           | Observed value                    | Real outcome                           | —                                    |
| (\bar y)        | Mean of (y)                       | Baseline (no model)                    | (\bar y = \frac{1}{n}\sum y_i)       |
| **SSE / RSS**   | Sum of Squared Errors / Residuals | Unexplained variation (errors)         | (\sum (y_i - \hat y_i)^2)            |
| **SSR**         | Sum of Squares due to Regression  | Explained variation                    | (\sum (\hat y_i - \bar y)^2)         |
| **SST**         | Total Sum of Squares              | Total variation in data                | (\sum (y_i - \bar y)^2)              |
| **MSE**         | Mean Squared Error                | Average squared error                  | (\frac{1}{n}\sum (y_i - \hat y_i)^2) |
| **RMSE**        | Root Mean Squared Error           | Error in original units                | (\sqrt{\text{MSE}})                  |
| **(R^2)**       | Coefficient of determination      | Fraction of variance explained         | (\frac{SSR}{SST})                    |
| **Adj. (R^2)**  | Adjusted (R^2)                    | (R^2) penalized for complexity         | (1-\frac{(1-R^2)(n-1)}{n-p-1})       |
| **OLS**         | Ordinary Least Squares            | Fitting method                         | minimize SSE                         |
| **Residual**    | Error term                        | Difference real − predicted            | (e_i = y_i-\hat y_i)                 |
| **F-statistic** | Global model test                 | Does model explain anything?           | (\frac{SSR/p}{SSE/(n-p-1)})          |
