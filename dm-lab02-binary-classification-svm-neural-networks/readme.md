# **Binary Classification Using SVMs and Neural Networks**

This project performs a comparative analysis of three machine learning models for binary classification:
- Linear SVM
- RBF SVM (Gaussian Kernel)
- Neural Network (MLP Classifier)

The models are evaluated on their test accuracies, classification reports, and 95% confidence intervals to determine the most effective model for this classification task.

---

## **Dataset**

The dataset used in this project is the Fashion MNIST dataset, specifically for the binary classification of classes:
- Class 5: Sandal (labeled as 0)
- Class 7: Sneaker (labeled as 1)

Due to computational constraints, a reduced set of 500 samples per class was used.

---

## **Project Structure**

- **Data Preprocessing:**
  - Normalization of pixel values.
  - Flattening of images for input into the models.
  - Filtering and labeling of binary classes (5 → 0, 7 → 1).
  - Balanced downsampling to 500 samples per class.

- **Model Training and Tuning:**
  - **Linear SVM**:
    - Hyperparameter: Regularization parameter (C)
    - GridSearchCV for hyperparameter tuning.
  - **RBF SVM**:
    - Hyperparameters: C and Gamma
    - GridSearchCV for optimal parameter selection.
  - **Neural Network (MLP Classifier)**:
    - Hyperparameters: Hidden Layer Size and Activation Function
    - GridSearchCV for selecting the best architecture.

- **Model Evaluation:**
  - Test Accuracy
  - Precision, Recall, F1-Score (Classification Report)
  - 95% Confidence Intervals for Test Accuracies
  - Comparison Plot for Test Accuracies

- **Error Analysis:**
  - Training and Test Error plots for each model to analyze overfitting and underfitting.
  - Confidence interval calculations to assess significance of performance differences.

---

## **Results**

- **Test Accuracies:**
  - Linear SVM: 49.8%
  - RBF SVM: 49.1%
  - Neural Network: 50.75%

- **95% Confidence Intervals:**
  - Linear SVM: (0.476, 0.519)
  - RBF SVM: (0.469, 0.513)
  - Neural Network: (0.486, 0.529)

- **Key Observations:**
  - Neural Network showed the highest accuracy, but confidence intervals for all models overlap, indicating no statistically significant difference.
  - Linear SVM and RBF SVM performed similarly, with Linear SVM slightly outperforming RBF SVM.
  - Models struggled to generalize, as indicated by the consistent gap between training and test accuracies.

---

## **Challenges and Limitations**

- **Computational Constraints**: The system was unable to handle training on the full dataset of 1000 samples per class, so training was conducted on 500 samples per class.
- **Class Imbalance and Generalization**: Models displayed similar performance, suggesting challenges in distinguishing between the two classes.
- **Overfitting**: Observed in RBF SVM and Neural Network models.

---

## **Conclusion**

- The **Neural Network** performed slightly better in terms of accuracy but not significantly.
- **Linear SVM** is a viable alternative due to its simplicity and comparable performance.
- No model demonstrated a decisive advantage, suggesting the need for more complex architectures or feature engineering for better performance.

---

## **Future Work**

1. **Data Augmentation**: To improve generalization.
2. **Feature Engineering**: Advanced techniques to extract more relevant features.
3. **Advanced Architectures**: Implementing Convolutional Neural Networks (CNNs) for improved performance.
4. **Regularization Techniques**: To reduce overfitting in Neural Network and RBF SVM.

---

## **AI Assistance**

This project utilized AI tools to assist in understanding complex machine learning concepts, optimizing hyperparameters, and analyzing model performance. AI provided valuable insights into error analysis, confidence interval calculations, and general guidance throughout the project.

---

## **Requirements**

- Python 3.x
- Libraries:
  - `numpy`
  - `scikit-learn`
  - `matplotlib`
  - `scipy`

---

## **Usage**

1. **Download the req files**

2. **Install Required Packages:**
    ```bash
    pip install -r requirements.txt
    ```

3. **Run the Jupyter Notebook:**
    ```bash
    jupyter notebook Assignment_2.ipynb
    ```

4. **Review Outputs:**
    - Test accuracies, classification reports, and confidence intervals will be displayed.
    - Plots comparing training and test errors for each model.

---

## **Contact Information**

For any inquiries or issues related to the project, please contact:
- **Author**: Janhvi Pandya
- **Email**: pandyajanhvi00@gmail.com
- **LinkedIn**: [LinkedIn Profile](https://www.linkedin.com/in/janhvi-pandya-585a051b6)
- **GitHub**: [GitHub Profile](https://github.com/Janhvi-Pandya)

---

## **Acknowledgments**

Special thanks to the University of Victoria for the learning resources.
