# Project Notebooks

This folder contains the Google Colab notebook we used to build and test Smart Recycling Helper. It covers the complete development process, from preparing the TrashNet dataset to creating a working Gradio application.

## Section 1. Data Preparation

We downloaded the TrashNet dataset, checked the images for problems and duplicates, and removed six images with conflicting labels. We then divided the remaining 2,521 images into training, validation, and testing sets.

## Section 2. Model Training

We used transfer learning with EfficientNet B0 to recognize six waste categories. The notebook includes image preprocessing, augmentation, and two training stages. We monitored the model using validation results and saved the best checkpoint.

We also added a confidence threshold so the application could recognize when it was uncertain about a prediction.

This section now includes an optional cell that loads our saved model checkpoint. It helps us start a live demonstration without repeating the training process. The cell is turned off by default, so it does not affect a normal full run of the notebook.

## Section 3. Model Evaluation

We tested the final model on 378 images and compared the results with our Midterm Blueprint targets. This section includes accuracy, macro F1 score, inference time, a confusion matrix, and examples of incorrect predictions.

Our final model achieved 88.89% test accuracy, a macro F1 score of 0.865, and an average GPU inference time of 0.015 seconds per image.

## Section 4. Gradio Application

We created a simple interface where users can upload an image and receive a prediction with confidence scores. The application recognizes six waste categories and displays "Not sure" when the highest confidence falls below 50%.

We also added an option to save example images and predictions for further analysis.

## Section 4b. Security and Monitoring

We expanded our application with several security features inspired by a Microsoft guest presentation. These include password protection, model integrity checks using SHA256, removal of hidden EXIF information from photos, upload limits, and application monitoring.

This section also contains the security checklist and the code that launches the Gradio application.

## Section 5. Saving Our Results

The final section organizes and exports our work, including the trained model, dataset split records, evaluation metrics, training graphs, and saved demonstration examples.

These files help us document our results and prepare the project for GitHub and the final presentation.

## Engineering Judgment and Improvements

Our Midterm Blueprint proposed a simple image classification application using TrashNet and EfficientNet B0. We followed this main idea but made several improvements after testing the first version.

Our initial model reached 86.24% accuracy. After reviewing the training process, we identified problems with the runtime settings, frozen model layers, and early stopping. We improved the training configuration, adjusted how the model handles frozen layers, and gave the training stages separate stopping conditions. The updated version reached 88.89% accuracy.

We also improved dataset preparation, added a confidence threshold, and expanded the application with security and monitoring features.

Rather than changing the project into a more complicated system, we kept our original Tier 1 scope and focused on improving what we had already built. This allowed us to spend more time testing the classifier, understanding its mistakes, and developing a working application.

## Running the Notebook

We developed the project in Google Colab using Python, PyTorch, Torchvision, and Gradio. The notebook contains the code and instructions needed to prepare the data, train the model, evaluate its performance, and launch the application.

### Full Training and Evaluation

For a complete run, leave `USE_SAVED_MODEL = False`, which is the default setting. Run the notebook from the beginning with a GPU runtime to prepare TrashNet, train the model, evaluate its performance, and export the results. The optional checkpoint-loading cell will skip itself.

### Quick Gradio Demonstration With Our Saved Model

We can reuse our trained EfficientNet B0 model without repeating the training process. The `models/` folder in the main repository contains the files needed for this shortcut.

1. Open the updated notebook in Google Colab and select a GPU runtime if available.
2. Upload `efficientnet_b0_trashnet_best.pth` and `efficientnet_b0_trashnet_best.sha256` into Colab's `/content/` folder.
3. Run the workspace setup cell in Section 1, followed by the PyTorch setup and image transformations cells in Section 2.
4. Change the optional loading cell to `USE_SAVED_MODEL = True` and run it. The cell verifies the model fingerprint and loads our trained checkpoint.
5. Skip the remaining dataset, training, and evaluation cells. Run the Gradio setup, prediction, and interface cells in Section 4, then the security and launch cells in Section 4b.
6. Open the Gradio link, sign in, and upload a photo to see the prediction.

For this quick demonstration, do not use **Run all**. The optional switch only controls its own cell and does not automatically skip the training cells below it. The Usage Report and final export cells also depend on variables from the full training and evaluation run, so we skip them during a fresh demo-only session.

Loading the saved checkpoint does not change our original training process or reported evaluation results. We also do not need to download the full TrashNet dataset just to classify new photos.

## What We Learned

This project helped us understand the full process of developing a computer vision application. We learned that preparing data, fixing training problems, evaluating results, and testing real images are just as important as selecting a model.

We also learned how to improve an existing system without making the project unnecessarily complicated. Our final application does not solve every waste classification problem, but it demonstrates the main idea from our Blueprint and shows measurable improvements.
