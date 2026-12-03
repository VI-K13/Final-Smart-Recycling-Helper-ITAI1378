# Smart Recycling Helper

**ITAI 1378 Computer Vision and AI**  
**Final Project | The Build**  
**Project Tier | Tier 1 – Core Project**

## Team Members

- Abraham Barreto
- Tien Manh Nguyen
- Viktoriya Kurmisheva

## Project Overview

Smart Recycling Helper is a computer vision proof of concept that classifies a photo of one waste item into six categories: **cardboard, glass, metal, paper, plastic, or trash**. We wanted to explore whether an image classifier could make it easier for people to identify materials that sometimes look similar.

We built the system using a pretrained EfficientNet B0 model and a Gradio interface. Users can upload a photo and see the predicted category and its confidence score. If the model's highest confidence score is below 50%, the application displays **"Not sure"** instead of confidently naming a category.

Our project recognizes the visual category of an item. It does **not** determine whether a local recycling program accepts that item, and it does not control a physical sorting machine.

## How the Application Works

1. A user uploads a photo of a single waste item to the Gradio application.
2. The application converts the image to RGB, resizes it to **224 × 224 pixels**, and applies ImageNet normalization.
3. Our trained EfficientNet B0 model calculates scores for all six categories.
4. The application displays the category with the highest score and its confidence.
5. If the highest confidence is below **50%**, it displays **"Not sure"**.

This interface makes it possible to test the model without writing or running prediction code manually.

## Technical Approach

We used **transfer learning** with EfficientNet B0, a convolutional neural network pretrained on ImageNet. Rather than creating a model from scratch, we replaced its final classifier with a six-category output layer and trained it for our TrashNet dataset.

We developed the project in **Python** using **PyTorch**, **Torchvision**, **Google Colab**, and **Gradio**. We used training augmentation to help the model learn from more varied examples, while validation and test images followed a consistent preprocessing process. During training, we monitored validation performance and saved the best checkpoint instead of automatically using the final epoch.

## Dataset and Preparation

We used the [TrashNet dataset](https://github.com/garythung/trashnet) created by Gary Thung and Mindy Yang. The original dataset contains **2,527 images** across six categories.

Before splitting the dataset, we checked image quality and used SHA256 hashes to identify exact duplicate files with conflicting category labels. We excluded **six images** involved in those conflicts, leaving **2,521 images** for training and evaluation.

### Dataset Split

| Split | Images | Approximate share |
| --- | ---: | ---: |
| Training | 1,765 | 70% |
| Validation | 378 | 15% |
| Testing | 378 | 15% |
| **Total** | **2,521** | **100%** |

We used training images to learn the classification task, validation images to monitor performance and choose the best model, and the held-out test set for final evaluation. We applied image augmentation only to the training set.

## Training and Improvements

We trained the model in two stages.

1. **Classifier training – 6 epochs.** We froze EfficientNet B0's pretrained feature layers and trained the new six-category classifier.
2. **Fine-tuning – 15 epochs.** We unfroze the last two feature blocks and continued training the classifier while making smaller, careful adjustments to the pretrained features.

Our first training version reached **86.24% test accuracy**. After reviewing the training behavior, we improved the configuration. We gave the classifier more time to learn, kept frozen layers' BatchNorm statistics from changing during fine-tuning, corrected the early-stopping logic so the two stages had separate stopping conditions, and used gradual learning-rate adjustments.

The updated model reached **88.89% test accuracy**. We made several changes together, so we cannot attribute the full improvement to any one change.

We used class-weighted loss to give mistakes involving less common categories more attention. We saved the best-performing model checkpoint based on validation macro F1, rather than assuming the last epoch was the best one.

## Final Results

We evaluated our final model on **378 held-out test images** and compared the results with our Midterm Blueprint goals.

| Metric | Blueprint goal | Final result | Status |
| --- | --- | --- | --- |
| Test accuracy | At least 90% | **88.89%** | Below goal |
| Macro F1 | At least 0.85 | **0.865** | Met |
| GPU inference time | At most 1 second per image | **0.015 seconds per image** | Met |

The model classified **336 of 378** test images correctly and made **42 mistakes**. We met two of our three original targets. Our accuracy improved from the first version but remained slightly below the 90% goal.

We examined the confusion matrix, individual class metrics, and incorrect predictions to better understand these results. **Trash was the hardest category**, with a recall of approximately **57.1%**. Some paper and cardboard images were also difficult to distinguish because of their similar visual features.

The GPU inference measurement reflects our test environment, not a promise that every user or computer will receive the same response time.

### Testing the Gradio Application

We tested the interface using photos of common items, including bottles, cans, paper, and other objects. We saved example predictions in [`results/demo_predictions.csv`](results/demo_predictions.csv) and kept demonstration images in [`results/demo/`](results/demo/).

Not every prediction was correct. For example, the model classified one paper photo as cardboard with **51.0% confidence**, and it marked another unfamiliar image as **"Not sure"**. We included these examples because understanding mistakes is part of evaluating the system honestly.

## Changes From the Midterm Blueprint

We kept our original Tier 1 scope, the TrashNet dataset, and the EfficientNet B0 transfer-learning approach. Our main goal stayed the same: build an image classifier for six waste categories and demonstrate it through an application.

During development, we improved dataset cleaning, adjusted the training process, evaluated the model with multiple metrics, and added the 50% confidence threshold. We also went beyond the original plan by adding basic security and monitoring features to the Gradio demonstration.

## Security and Monitoring

We took inspiration from a Microsoft guest presentation about security and applied a few practical ideas to our classroom application.

- **Password-protected Gradio link.** The app requires a username and password when it creates a public share link. The default username is `recycler`.
- **Password handling.** The notebook looks for credentials in Google Colab Secrets. If a password is not available, it securely asks us to enter a temporary one for that session rather than hardcoding it in the notebook.
- **Model integrity check.** We saved a SHA256 fingerprint alongside the trained `.pth` checkpoint and verify that the file matches its recorded fingerprint.
- **Photo privacy.** The code removes hidden EXIF metadata from saved demonstration images.
- **Upload and queue limits.** The application limits uploads to **10 MB** and the request queue to **20**.
- **Security checklist and usage report.** The notebook checks key settings before launch and summarizes stored demonstration results and usage information.

These features provide basic safeguards for a classroom project. They do not constitute a complete production security system, and our application does **not** implement role-based access control (RBAC).

## Challenges and Limitations

Our first challenge was cleaning the dataset. We found conflicting duplicate labels and excluded the affected images rather than guessing which labels were correct. We also had to troubleshoot training behavior so frozen layers and early stopping worked as intended.

A second challenge involved visually similar materials and the small number of examples in some classes. The Trash category remained difficult for the final model. We also observed that unfamiliar backgrounds, lighting, angles, and objects could lead to incorrect or uncertain predictions.

Our test results measure performance on the TrashNet test split. They do not guarantee the same accuracy for every real-world photo. The application predicts a material category, not local recycling eligibility.

## Lessons Learned

This project showed us that building a computer vision application involves much more than choosing a neural network. We learned to clean a dataset, use transfer learning, monitor validation metrics, troubleshoot training, test unfamiliar images, and connect a trained model to an application.

We also learned why accuracy is not enough by itself. Macro F1, class-level recall, the confusion matrix, and examples of wrong predictions helped us explain the model's strengths and weaknesses. Finally, we practiced documenting our decisions and considering security and privacy while building an AI application.

## Future Improvements

With more time, we would collect more real-world photos with varied backgrounds and lighting, especially for categories that the model finds difficult. We would also improve the explanations shown for uncertain predictions and test the system with a wider range of objects.

A future version could add local recycling guidance, but that would require reliable location-specific recycling information. It is outside the scope of our current classifier.

## Repository Contents

| Path | Contents |
| --- | --- |
| [`README.md`](README.md) | Project overview, methods, results, limitations, and instructions |
| [`notebooks/`](notebooks/) | Google Colab notebook and notebook instructions |
| [`models/`](models/) | Saved EfficientNet B0 checkpoint and SHA256 fingerprint |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`docs/`](docs/) | Final presentation PDF, Canva link, and AI usage log |
| [`results/`](results/) | Metrics, charts, confusion matrix, prediction records, and demo images |

The trained checkpoint is [`models/efficientnet_b0_trashnet_best.pth`](models/efficientnet_b0_trashnet_best.pth), and the corresponding fingerprint is [`models/efficientnet_b0_trashnet_best.sha256`](models/efficientnet_b0_trashnet_best.sha256).

## How to Run the Project

We developed and tested the notebook in Google Colab. See [`notebooks/README.md`](notebooks/README.md) for more detailed instructions.

### Option 1 – Full Training and Evaluation

1. Open [`notebooks/FP_FishVision_ITAI1378.ipynb`](notebooks/FP_FishVision_ITAI1378.ipynb) in Google Colab.
2. Select a GPU runtime if one is available.
3. Leave `USE_SAVED_MODEL = False`, its default setting.
4. Run the notebook normally to prepare the dataset, train the model, evaluate the results, and launch the app.

### Option 2 – Quick Demo With Our Saved Model

1. Download the `.pth` and `.sha256` files from [`models/`](models/) and upload them into Colab's `/content/` folder.
2. Run the workspace setup, PyTorch setup, and image transformation cells.
3. Set `USE_SAVED_MODEL = True` in the optional model-loading cell and run that cell. It verifies the fingerprint and restores the trained weights.
4. **Manually skip** the remaining dataset, training, and evaluation cells.
5. Run the Gradio setup and application cells in Section 4, followed by the security and launch cells in Section 4b.
6. Open the generated Gradio link and sign in with the demo credentials. Upload an image smaller than 10 MB to test the classifier.

**Important:** `USE_SAVED_MODEL = True` controls only the optional loading cell. It does not automatically skip the later training cells, so do **not** use **Run all** for a demo-only session. The usage report and export cells also require variables created during a full training and evaluation run, so skip them during a fresh quick demo.

## Team Contributions

For the Midterm presentation, Viktoriya prepared slides 1–3 and created the GitHub repository, Abraham prepared slides 4–5, and Tien worked on slides 6–8.

For the Final Project presentation, Tien prepared slides 1–4, Viktoriya prepared slides 5–7, and Abraham prepared slides 8–10.

## AI Usage

We used AI tools for explanations, coding support, troubleshooting, testing ideas, presentation planning, and documentation. We reviewed the suggestions, checked them against our actual code and results, and decided which changes to keep.

Our completed [`AI Usage Log`](docs/AI_usage_log.md) includes individual entries from **Viktoriya Kurmisheva, Tien Manh Nguyen, and Abraham Barreto**. Each member describes the tools they used, their decisions, and what they learned.

## Presentation and Live Demonstration

Our [final presentation and documentation](docs/) explain the model, our development process, and the results. We will demonstrate the Gradio application with real uploaded photos, including a successful prediction and a case that shows its limitations.

## Project Status

**Completed proof of concept.** Our team prepared the dataset, trained and evaluated EfficientNet B0, saved the best model checkpoint, built the Gradio application, added basic security and monitoring checks, and organized the final notebook, results, presentation, and AI usage log in this repository.

## References

- Thung, Gary, and Mindy Yang. [TrashNet](https://github.com/garythung/trashnet). GitHub.
- PyTorch. [EfficientNet B0 — Torchvision Documentation](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.efficientnet_b0.html).
