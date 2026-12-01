# Results

This folder contains the results of our Smart Recycling Helper project. It includes information about dataset preparation, model training, final evaluation, and predictions from our Gradio application. These files help us understand how well the classifier performs and where it still makes mistakes.

## Final Model Performance

We evaluated our final EfficientNet B0 model using 378 test images that it had not seen during training. The model correctly classified 336 images and made 42 incorrect predictions. It achieved 88.89% accuracy, a macro F1 score of 0.865, and an average GPU inference time of 0.015 seconds per image.

The file `final_metrics.json` contains our final evaluation metrics, while `blueprint_vs_results.csv` compares these results with the goals from our Midterm Blueprint.

## Evaluation Results

The file `test_confusion_matrix.png` shows which waste categories the model recognized correctly and which ones it confused.

The file `test_classification_report.csv` contains precision, recall, and F1 scores for each category. We also included `test_predictions.csv`, `test_prediction_examples.png`, and `test_top_mixups.csv` to examine individual predictions and common mistakes.

## Training Results

The files `training_curves.png` and `training_history.csv` show how our model performed during training. These results helped us understand the learning process and compare model performance.

We included `unsure_threshold_validation.csv` to document our confidence threshold evaluation.

## Dataset Preparation

The files `class_distribution.png` and `split_counts.csv` show how we organized the TrashNet dataset. We also included duplicate checks, image quality information, and dataset examples to document our preparation process.

These files help explain why we excluded six images with conflicting labels before creating our final dataset.

## Application Testing

The file `demo_predictions.csv` records predictions from our Gradio application. The `demo_examples` folder contains photos we used to test the classifier with real inputs.

We included `usage_report.csv` to summarize saved examples and application testing results. These records help us examine successful predictions, incorrect classifications, and uncertain results.

## What We Learned

Our final model met two of the three targets from the Blueprint. Although accuracy remained slightly below our original goal of 90%, the model improved from 86.24% to 88.89%.

The results showed that similar materials can confuse the classifier, especially in categories with fewer training examples. By keeping both successful and incorrect predictions, we gained a clearer understanding of the model's strengths and limitations.
