# Trained Model

This folder contains the final EfficientNet-B0 checkpoint for our Smart Recycling Helper project.

- `efficientnet_b0_trashnet_best.pth` stores the trained model parameters, six class labels, and preprocessing metadata.
- `efficientnet_b0_trashnet_best.sha256` stores the SHA256 fingerprint for checking that the checkpoint has not changed.

We trained the model on our cleaned TrashNet dataset and selected the best checkpoint using validation performance. The final model achieved 88.89% test accuracy and a macro F1 score of 0.865 on 378 held-out test images.

## Using the Saved Model

The main notebook includes an optional checkpoint-loading cell. In a fresh Google Colab runtime, upload both model files to `/content/`, run the workspace and PyTorch setup cells plus image transformations, and set `USE_SAVED_MODEL = True`. Then run the optional loading cell and the Gradio setup and launch cells. Skip the training and evaluation cells for this quick demo.

For full retraining, leave `USE_SAVED_MODEL = False` and follow the notebook from the beginning.

The saved-model shortcut does not change the recorded evaluation results. It also does not automatically skip later notebook cells if you select Run all.
