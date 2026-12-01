# Model Results

The MicrobeID project evaluated three approaches for classifying bacterial species: an image-only model, a medium-only model, and a combined model using both image features and growth-medium information.

| Model | Testing Accuracy |
|---|---:|
| Image-only (MobileNetV2) | 93.43% |
| Medium-only (Logistic Regression) | 37.83% |
| Combined | 94.00% |

The combined model achieved the highest testing accuracy at 94.00%, although its improvement over the image-only model was relatively small. The image-only model also performed well, suggesting that visual colony characteristics provided most of the information needed for classification.

The medium-only model performed poorly and predicted all test samples as *E. coli*. This suggests that growth-medium information alone was not sufficient to reliably distinguish the three bacterial species.

Overall, the results indicate that image features were the strongest source of classification information, while adding growth-medium information provided only a small improvement.
