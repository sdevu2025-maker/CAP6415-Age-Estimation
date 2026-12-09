# CAP6415-Age-Estimation
Generative Prompt Age Estimation using Advanced Ensemble Learning – RMSE 4.6234
# CAP6415 – Generative Prompt Age Estimation

**Student Name:** DEVU SAISATHWIKA

## Project Objective

The objective of this competition is to predict the age specified in the prompt used to generate an AI image.

## Dataset

- Training images: 424
- Testing images: 96
- Evaluation metric: Root Mean Squared Error (RMSE)

## Methodology

- DINOv2 feature extraction
- CLIP feature extraction
- ViT age classification
- ONNX age regression
- MiVOLO V2 age estimation
- Support Vector Regression
- Nonlinear residual learning
- Advanced ensemble learning

## Results

| Model | Validation RMSE |
|---|---:|
| Initial SVR | 6.1994 |
| Weighted SVR | 5.1193 |
| MiVOLO Hybrid | 4.8174 |
| Combined Hybrid | 4.6316 |
| Advanced Ensemble | 4.6234 |

## Final Model Performance

- Average validation RMSE: 4.6234
- Lowest validation RMSE: 4.5221
- Total test predictions: 96
- Missing values: 0

These results were obtained through local cross-validation and do not represent the private leaderboard score.

## Reproducibility

1. Open the uploaded notebook in Google Colab.
2. Enable GPU acceleration.
3. Upload the training and testing datasets.
4. Execute the required preprocessing and feature extraction cells.
5. Train and validate the ensemble model.
6. Generate the final submission CSV file.

## Final Submission

The `Advanced_Ensemble_Final.csv` file contains the predicted ages for all 96 test images.

## Conclusion
Leaderboard Position: 4th Place
- Name: Sai Sathwika Devu
- Public leaderboard score: 4.81
- Previous score: 9.47
- Error reduction: 49.21%

The advanced ensemble approach improved age prediction performance by combining multiple pretrained models with regression and residual learning techniques. The validation RMSE was reduced from 6.1994 to 4.6234.

## AI Assistance Disclosure

ChatGPT was used to assist with code development, troubleshooting errors, debugging, and improving model performance.
