# Results

This folder contains the results from our Smart Recycling Helper project, including dataset preparation, model training, final evaluation, and predictions from the Gradio application. We kept the original results so we can review both successful predictions and mistakes.

## Final Model Performance

We evaluated our final EfficientNet B0 model on 378 held-out test images. It correctly classified 336 images and made 42 incorrect predictions, reaching **88.89% test accuracy**, a **0.865 macro F1 score**, and an average **0.015 seconds per image on a GPU**. The model met two of the three targets from our Midterm Blueprint.

- `final_metrics.json` records our final metrics.
- `blueprint_vs_results.csv` compares our Blueprint goals with the final results.

## Evaluation Results

- `test_confusion_matrix.png` shows which waste categories the model confused.
- `test_classification_report.csv` includes precision, recall, and F1 scores for each category.
- `test_predictions.csv` contains the individual held-out test predictions.
- `test_prediction_examples.png` shows example predictions visually.
- `test_top_mixups.csv` summarizes common mistakes.
- `unsure_threshold_validation.csv` records the confidence-threshold evaluation.

## Training Results

- `training_curves.png` shows how training and validation performance changed.
- `training_history.csv` records the training history.

## Dataset Preparation

- `class_distribution.png` and `split_counts.csv` describe the class distribution and dataset splits.
- `dataset_examples.png` provides sample TrashNet images.
- `image_quality_report.csv` records image checks.
- `exact_duplicates.csv` and `cross_label_conflicts.csv` document duplicate and conflicting-label checks.

We excluded six images with conflicting labels and used the remaining 2,521 images in our final dataset.

## Gradio Application Testing

- `demo_predictions.csv` records our seven manually labeled demonstration tests, including predicted categories, confidence scores, and whether the model was unsure.
- [`demo/`](demo/) contains the seven corresponding example photos under descriptive filenames, as well as additional demonstration images.
- `usage_report.csv` summarizes the original saved-demo session.

The seven rows in `demo_predictions.csv` refer to the descriptive filenames inside `results/demo/`. These are the same original example images from our test session. They have not been relabeled or evaluated again.

## What We Learned

Our final accuracy improved from 86.24% to 88.89%, although it remained slightly below our 90% goal. Similar-looking materials and the smaller Trash category were challenging. We kept examples of both successful and incorrect predictions because they help us understand the model's limitations, especially on photos that look different from the TrashNet dataset.
