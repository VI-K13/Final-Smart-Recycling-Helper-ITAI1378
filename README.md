# Smart Recycling Helper

**ITAI 1378 Computer Vision and AI**

**Final Project | The Build**

## Team Members
Abraham Barreto

Tien Manh Nguyen

Viktoriya Kurmisheva

## Project Tier

**Tier 1 Core Project**

Our project focuses on one main computer vision task. We built an image classification system that identifies the waste category of a single item from a photo. The goal was to create a working proof of concept rather than a complete automated recycling system.

## Problem Statement

Sorting waste can sometimes be confusing because different materials look similar. People may have trouble identifying whether an item belongs to the cardboard, glass, metal, paper, plastic, or trash category. This can make waste sorting more difficult, especially when people need to identify many items. Our project explores how computer vision could make the identification process easier.

## Solution Overview

Smart Recycling Helper uses a trained EfficientNet B0 model to recognize six common waste categories. Users can upload a photo through our Gradio application, and the system will predict the material and display its confidence score. If the highest confidence falls below 50%, the application shows "Not sure" instead of presenting a confident prediction.

Our application only identifies the visual category of an item. It does not determine whether a local recycling program accepts that item, since recycling rules can vary by location.

## How the System Works

Our application follows a simple process from image upload to prediction.

1. The user uploads a photo of one waste item through Gradio.
2. The application resizes the image to 224 × 224 pixels and normalizes it.
3. The trained EfficientNet B0 model analyzes the image.
4. The model calculates prediction scores for all six categories.
5. The application selects the category with the highest score and displays the result.
6. If the highest confidence is below 50%, the application displays "Not sure."

This process allows users to test the classifier without working directly with Python code.

## Technical Approach

We used image classification with a convolutional neural network to recognize different waste materials. Our model uses EfficientNet B0, which already has pretrained weights from a large image dataset. Instead of building a completely new model, we used transfer learning to adapt it to our six waste categories.

We developed and tested the system with Python, PyTorch, Torchvision, and Google Colab. We used Gradio to create a simple application where users can upload images and view predictions. The project runs as a proof of concept and does not control a physical sorting machine.

## Dataset and Preparation

We used the TrashNet dataset created by Gary Thung and Mindy Yang. The original dataset contains 2,527 images organized into six categories.

**Dataset source**

github.com/garythung/trashnet

**Waste categories**

Cardboard, Glass, Metal, Paper, Plastic, and Trash.

Before training, we checked the dataset for image problems and duplicate conflicts. We excluded six images because they had conflicting labels, leaving 2,521 images for our project. We then divided the cleaned dataset into separate training, validation, and testing groups.

## Dataset Split

| Dataset    | Images | Percentage |
| ---------- | ------ | ---------- |
| Training   | 1,765  | 70%        |
| Validation | 378    | 15%        |
| Testing    | 378    | 15%        |
| Total      | 2,521  | 100%       |

We used training images to teach the model and validation images to monitor its performance and guide improvements. We kept the test images separate until the final evaluation. We applied image augmentation only during training to help the model learn from more varied examples.

## Model Training

We trained our EfficientNet B0 classifier in two stages using transfer learning. The final training process included 21 epochs, and we selected the best model checkpoint based on validation performance. We used six output categories to match the waste labels in TrashNet.

Our first model reached 86.24% accuracy. After additional training and improvements, the final version reached 88.89% accuracy on the test dataset. Although we did not reach every target from our Blueprint, the improved model showed that our approach could recognize most of the test images correctly.

## Results and Evaluation

We evaluated the final model using 378 images that it had not seen during training. We compared the results with the targets we established in our Midterm Blueprint.

| Metric             | Blueprint Goal   | Final Result  | Status       |
| ------------------ | ---------------- | ------------- | ------------ |
| Test Accuracy      | At least 90%     | 88.89%        | Below target |
| Macro F1 Score     | At least 0.85    | 0.865         | Target met   |
| GPU Inference Time | At most 1 second | 0.015 seconds | Target met   |

The model correctly classified 336 images and made 42 incorrect predictions. We met two of our three original targets, including the macro F1 score and GPU inference time. Our final accuracy remained slightly below the 90% goal, but it improved compared with the first version.

We used a confusion matrix and individual class scores to understand where the model struggled. The Trash category was especially difficult, with a recall of approximately 57.1%. Some materials shared similar visual features, which made them harder for the model to distinguish.

## Application Testing

After training, we created a Gradio interface to test the model using uploaded photos. The application displays a predicted category and its confidence score, allowing users to see how the classifier responds to different materials.

We tested the interface with several manually labeled images and documented both successful predictions and mistakes. Some examples showed that the model could confuse visually similar materials or struggle when photos looked different from the original dataset. These results helped us understand the limitations of our application.

## What Changed From Our Midterm Blueprint

Our original Blueprint proposed using EfficientNet B0 with transfer learning, the TrashNet dataset, and a simple image classification workflow. We followed this overall plan and successfully built the application we described.

During development, we made several improvements based on our testing results. We removed images with conflicting labels, trained and improved the classifier, and created a Gradio interface for easier interaction. We added a confidence threshold so the application could display "Not sure" when the model was uncertain.

We kept the project focused on identifying waste categories instead of developing a physical sorting system. This allowed us to spend more time improving the model and understanding its performance.

Additionally, the project went beyond the original plan with new security and monitoring features, including login protection, model integrity checks, photo privacy measures, and application usage limits.

## Security and Monitoring Improvements

We added several security and monitoring features to make our Smart Recycling Helper application more reliable and safer to use. We took inspiration from the Microsoft guest presentation about security and adapted some of those ideas to our Google Colab project. Since our application is a classroom proof of concept, we focused on practical improvements rather than building a complete security system.

We added password protection to the Gradio application so users need login information to access the shared interface. We used Google Colab Secrets to keep the password out of the notebook code. The application checks for the required password before creating a shared link.

We also added a SHA256 fingerprint to check the integrity of our trained model. This helps us detect unexpected changes to the model file. To improve photo privacy, we added a function that removes hidden EXIF information from saved demonstration images. Some photos can contain additional details about the device or location where someone took them.

Moreover, we limited photo uploads to 10 MB and set a maximum queue size of 20 requests. We created a security checklist to review important application settings before launch. We added a usage report to summarize saved examples, predictions, and uncertain results.

These additions helped us understand that creating an AI application involves more than training a model. We learned to consider user access, photo privacy, model integrity, and application monitoring. Although these features do not make our project completely secure, they gave us experience with important security practices.

## Challenges and Limitations

One challenge involved preparing the dataset. We found images with conflicting labels and removed them before dividing the data. This helped us avoid using the same visual content under different category labels.

Another challenge was recognizing similar materials. Some images were difficult even for the trained model, especially when different categories shared similar colors or shapes. The Trash category remained one of the weakest classes in our final evaluation.

We noticed another limitation when testing photos outside the original TrashNet dataset. Different backgrounds, lighting conditions, and camera angles could affect predictions. Although our model performed well on the held out test images, that result does not guarantee the same accuracy on every real world photo.

## Lessons Learned

This project helped us understand how much work goes into building a computer vision application beyond choosing a model. We learned how to prepare a dataset, use transfer learning, train and evaluate a classifier, and connect a trained model to a working interface.

We learned that accuracy alone does not explain everything about a model. Examining the confusion matrix, macro F1 score, and mistakes gave us a better understanding of its strengths and weaknesses. We also saw why testing with real photos matters, since a model can behave differently outside its original dataset.

## Future Improvements

With more time, we would like to collect additional images with different backgrounds, lighting conditions, and camera angles. We could use these images to improve the model's ability to recognize objects in more realistic situations. We would pay special attention to the Trash category and other materials that the classifier often confuses.

We would also like to improve how the application explains uncertain predictions. In the future, we could explore connecting the classifier to a system that provides local recycling guidance. However, that would require additional information beyond visual material recognition.

## Repository Contents

The repository will contain the following files and folders as we complete the final submission.

`README.md`

The main project description, workflow, results, limitations, and documentation.

`notebooks/`

The Google Colab notebook containing our model training, testing, Gradio application, and optional saved-model loading cell.

`models/`

The trained model checkpoint `efficientnet_b0_trashnet_best.pth` and its SHA256 fingerprint `efficientnet_b0_trashnet_best.sha256`.

`requirements.txt`

The Python libraries needed to run the project.

`docs/`

The presentation PDF and project documentation.

`docs/AI_usage_log.md`

Our record of how we used AI assistance, which suggestions we accepted or changed, and what we learned.

`results/`

The final evaluation results, confusion matrix, charts, and sample predictions.

## How to Run the Project

Our project uses Google Colab for development and testing. The notebook contains the code for preparing the dataset, training and evaluating the model, and running the Gradio application. We can run it in two ways.

**Full training**

Open the notebook in Google Colab and leave `USE_SAVED_MODEL = False`. The optional checkpoint-loading cell will skip itself, and we can run the original data preparation, training, evaluation, and application steps as usual. The required Python libraries are listed in `requirements.txt`.

**Quick demonstration with our trained model**

Download the `.pth` and `.sha256` files from the `models/` folder and upload both to the Google Colab Files panel. Set `USE_SAVED_MODEL = True` in the optional cell. Run the workspace setup, PyTorch setup, image transformations, and saved-model loading cells. Then skip the remaining training and evaluation cells and run Sections 4 and 4b to start Gradio. Upload a photo through the app to see a prediction and confidence score.

The optional cell does not change our original training results. It only reloads the model we already trained. Choosing `USE_SAVED_MODEL = True` does **not** automatically skip later training cells, so we do not use **Run all** for the quick demonstration.

## Team Contributions

During the Midterm, Viktoriya prepared the first three proposal slides and created the GitHub repository. Abraham prepared slides 4 and 5, while Tien worked on slides 6 through 8.

For the Final Project presentation, Tien is responsible for slides 1 through 4, Viktoriya prepared slides 5 through 7, and Abraham is responsible for slides 8 through 10.

## AI Usage

We used AI assistance during the project for explanations, coding support, troubleshooting, and documentation. We reviewed the suggestions and tested the application to understand whether the proposed solutions worked.

We will document specific examples of this assistance in `docs/AI_usage_log.md`. The log will explain what tools we used, what we changed, and what we learned during development.

## Live Demonstration

We will present Smart Recycling Helper live in class and demonstrate how the application works with real images. The demonstration will show the uploaded input, the model's prediction, and the displayed confidence score. We will also discuss an example where the classifier makes a mistake and explain what may have caused it.

## Project Status

Our team completed the main proof of concept, trained the six category classifier, evaluated its performance, and created a working Gradio application. We have recorded the final results and identified the model's limitations.

The remaining work focuses on completing our documentation, preparing the final presentation, and organizing the GitHub repository for submission.

## References

Thung, Gary, and Mindy Yang. TrashNet. GitHub.

github.com/garythung/trashnet

PyTorch. EfficientNet B0. Torchvision Documentation.

docs.pytorch.org/vision/stable/models/generated/torchvision.models.efficientnet_b0.html
PyTorch. EfficientNet B0. Torchvision Documentation.

docs.pytorch.org/vision/stable/models/generated/torchvision.models.efficientnet_b0.html
