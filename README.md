# CAPTCHA-Image-Classification-using-ResNet18
This project was developed as part of the Machine Learning 1 course at KIT. The task is to classify Google reCAPTCHA-like images into 12 categories, such as Bicycle, Car, Bus, etc.  The final model is based on ResNet18 with transfer learning, reaching 81.13% accuracy on the official hidden leaderboard test set.
1. I used ResNet18 as the deep learning model for image classification.
2. ResNet18 is a pre-trained convolutional neural network (CNN), which I used to replace the original custom CNN structure.
3. I applied data augmentation techniques such as random flipping, rotation, and color jittering to improve the model’s generalization ability.
4. The dataset was split into 80% training and 20% validation, and it was loaded using `ImageFolder`.
5. I used AdamW as the optimizer with an initial learning rate of 0.001 and applied `StepLR` to reduce the learning rate every 5 epochs for better training stability.
6. During training, I used CrossEntropyLoss as the loss function and added Dropout to prevent overfitting.
7. The `train_loader` was configured with a batch size of 32, and the model was trained for 30 epochs to ensure sufficient feature learning.
8. After training, I used the trained model to predict images from `test_data/test/` and generated the `submission.csv` file.
9. My final accuracy on the leaderboard is 81.13%, indicating good model performance on the test dataset but with room for improvement.
10. This project helped me learn how to use ResNet for image classification and optimize deep learning training processes.
