# AI Usage Log

## Viktoriya Kurmisheva

### Entry 1. Turning Our Blueprint Into a Working Project

**AI Tool**

ChatGPT

**Purpose**

I used ChatGPT to understand how to turn our Midterm Blueprint into an actual computer vision application. It helped explain where to start, how to organize the notebook, and how different parts of the project should work together.

**What I Kept or Changed**

The suggestions helped us organize the development process, starting with dataset preparation and moving toward training, testing, and the application interface. We followed this general approach while keeping our original EfficientNet B0 model and TrashNet dataset instead of changing the project idea.

**What I Learned**

Having a clear development plan makes a complicated project easier to manage. I learned how the different stages of a computer vision application connect and why each one matters.

### Entry 2. Troubleshooting Problems in Our Code

**AI Tool**

ChatGPT

**Purpose**

ChatGPT helped explain errors that appeared while working with our Python notebook. One important issue involved duplicate images that appeared under different category labels. It suggested checking image hashes to identify conflicting copies.

**What I Kept or Changed**

Instead of guessing which label was correct, our cleaning process removed six conflicting images. We kept the rest of the dataset and continued with 2,521 images. This approach helped us resolve the problem without manually changing uncertain labels.

**What I Learned**

Code errors sometimes reveal problems with the data rather than the program itself. I learned why checking image files and duplicate labels is important before training a model.

### Entry 3. Improving Our Model and Predictions

**AI Tool**

ChatGPT

**Purpose**

I used AI to better understand the training results and explore ways to improve the classifier. It helped explain transfer learning, validation performance, early stopping, and confidence thresholds.

**What I Kept or Changed**

We continued using EfficientNet B0 rather than switching to another model. After improving the training process, our test accuracy increased from 86.24% to 88.89%. We also kept a 50% confidence threshold in the Gradio application so the system could display "Not sure" when it lacked confidence.

**What I Learned**

Training a model for more epochs does not always guarantee better results. I learned that examining validation performance and prediction confidence helps us make better decisions about the final application.

### Entry 4. Adding Security and Monitoring Features

**AI Tool**

ChatGPT

**Purpose**

It helped explain how basic security features could fit into our classroom application. It provided coding assistance and explanations for protecting access to Gradio, checking model integrity, handling uploaded images, and monitoring application usage.

**What I Kept or Changed**

We kept the security features practical for Google Colab instead of developing a separate security system. Our notebook includes password protection, Google Colab Secrets support, SHA256 model checks, EXIF removal, upload restrictions, and a usage report. We focused on features that made sense for our existing application.

**What I Learned**

An AI project needs more than a model that makes predictions. I learned that protecting uploaded images, managing access, and checking important files are additional responsibilities when developing an application.

### Entry 5. Getting Ideas for Our Presentation Design

**AI Tool**

ChatGPT

**Purpose**

I used ChatGPT to brainstorm ideas for the final presentation, including color combinations, illustrations, slide layouts, and ways to display our technical results. It helped review whether my slides included the information required.

**What I Kept or Changed**

I wanted the presentation to look friendly and match our recycling theme, so I chose green colors and small waste illustrations. Some suggested designs were too complicated or did not match what I wanted, so I asked for simpler layouts. For our results slide, I initially used three separate metric cards but later chose a compact comparison table to follow the assignment requirements more closely.

**What I Learned**

AI can provide useful design ideas, but the final layout still depends on human judgment. I learned how to balance decorations with readability and how to present technical information without overcrowding a slide.

### Entry 6. Organizing Our GitHub Documentation

**AI Tool**

ChatGPT

**Purpose**

I used ChatGPT to get ideas for organizing our GitHub documentation and explaining the final project clearly. It suggested what information to include in the README, where to place different sections, and how to describe our results, improvements, and challenges.

**What I Kept or Changed**

I kept the main structure of our Midterm README and updated it to reflect the completed project. ChatGPT suggested ways to organize the information, but I decided which sections to include and how to arrange them. I also added a separate section for our security improvements so readers could understand what we added during development.

**What I Learned**

Good documentation should explain what the project actually does rather than only describe the original plan. I learned how to organize technical information in a way that makes the project easier to understand and navigate.



## Tien Manh Nguyen

### Entry 1. Understanding the Model and Preparing the Demo

**AI Tool**

ChatGPT

**Purpose**

I used ChatGPT to help understand parts of our EfficientNet-B0 implementation, including transfer learning, fine-tuning, and the six-class classification layer. I also used it to brainstorm ways to explain the project during our final demo.

**What I Kept or Changed**

I kept some explanations and presentation suggestions to help organize my demo. I reviewed the actual Google Colab code and used our application's real prediction results and screenshots rather than relying on AI-generated examples.

**What I Learned**

I learned how to explain our model architecture in simpler terms and connect the technical implementation to the actual application. It also helped me understand how to present successful predictions and model limitations honestly.

### Entry 2. Preparing and Explaining Application Tests

**AI Tool**

ChatGPT

**Purpose**

I used ChatGPT to help organize the testing section of our final demonstration. It suggested using different everyday objects, such as plastic bottles, cardboard boxes, metal cans, and glass bottles, along with an unrelated image to demonstrate the model's limitations.

**What I Kept or Changed**

I used the suggested testing approach with our actual Gradio application. I kept the real prediction results and confidence scores, including uncertain predictions, instead of changing results to make the model appear more accurate.

**What I Learned**

I learned that testing an image classifier requires more than showing successful examples. Testing unfamiliar images and reviewing confidence scores helps demonstrate where a model performs well and where it still has limitations.

## Abraham Barreto

### Entry 1. Exploring Login Protection and Access Control

**AI Tool**

Claude

**Purpose**

I used Claude to understand how login protection and access control could work in our Gradio application. It helped me explore ways to limit access to the shared demonstration.

**What I Kept or Changed**

Our final application uses a simple username and password instead of a full role-based access control system. The notebook can retrieve a password from Google Colab Secrets or ask for a temporary one. We focused on basic authentication because it was more practical for our classroom project.

**What I Learned**

I learned that password authentication and role-based access control are different. Authentication checks whether someone can access an application, while RBAC assigns different permissions to different users. Our project uses basic authentication rather than separate user roles.

### Entry 2. Understanding Code errors and Organizing.

**AI Tool**

Claude

**Purpose**

I used Claude to help organize the code of our final product. It suggested using a skill to organize the code and reviewing all the mistakes it occurs at the moment where the Model tries to predict animals, cables, etc... 

**What I Kept or Changed**

I reviewed Claude's suggestions for organizing the notebook and removing unnecessary code. We kept the important training and prediction functions so the model would continue to recognize all six waste categories.

**What I Learned**

I learned that organizing code is more important at the time when it come to testing, having lot of things mixed up could result in mistakes we could make without knowing what really we could have done.
