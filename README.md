# Drive Safe
> Aims to develop a real time system that analyzes driver behavior to detect distraction and enhance road safety.

## Dataset 
> State Farm Distracted Driver Detection dataset containing nearly 22,000 labeled training images categorized into 10 distinct classes.

## Project Structure

1. **Data Cleaning Step 1**
> Checked for Blurry Images from the raw dataset  

> Execution can be found in the file "Data_Cleaning_Step_1_Blurry_Image_Detection.ipynb"

2. **Data Cleaning Step 2**
> Checked for misclassified images  

> Execution can be found in the file "Data_Cleaning_Step_2_Misclassified_Image_Detection.ipynb"

3. **Data Augmentation**
> To improve model robustness  

> Execution can be found in the file  "Data_Processing_Augmentation.ipynb"

4. **Model 1 - MultiTask CNN Training**
> A MultiTask CNN was developed to classify driver behavior resulting in accuracy of 0.26  

> Execution can be found in the file  Model_1_MultiTaskCNN.ipynb

5. **Model 2 - ResNet**
> A pre-trained ResNet model was trained owing to its better feature extraction to detect driver behavior resulting in accuracy of 0.44  

> Execution can be found in the file "Model_2_Resnet.ipynb"

6. **Model 3 - Yolov8**
> Leveraged an advanced single stage detection model to improve the evaluation metrics and accurately classify the driver behavior resulting in an accuracy of 0.9958  

> Execution can be found in the file  "Model_3_yolov8s.ipynb"  




> **Note:** The workflow follows the same order as the steps mentioned above.