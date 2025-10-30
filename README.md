# ✈️ Flight Delay Prediction using Artificial Neural Networks (ANN)

## 📘 Overview
This project predicts whether a flight will be **delayed or on time** using an **Artificial Neural Network (ANN)**.  
It involves **data preprocessing**, **feature encoding**, and **neural network modeling** with Keras.  
The model learns patterns from historical flight data to classify flights efficiently.

---

## 🧠 Objectives
- Build a predictive model to classify flight delays  
- Apply data preprocessing, encoding, and feature scaling  
- Train and evaluate an ANN for binary classification  
- Visualize airline performance and delay trends  

---

## 🧩 Project Workflow
1. **Data Loading and Cleaning**
   - Imported dataset (`flight_delay_predict.csv`)  
   - Checked and handled missing values  
   - Removed duplicate entries  

2. **Feature Engineering**
   - Encoded categorical features (`Reporting_Airline`, `Origin`, `Dest`, etc.) using `LabelEncoder`  
   - Applied `StandardScaler` for feature normalization  

3. **Model Building**
   - Built a **Sequential ANN** using **Keras**  
   - Architecture: 2 hidden layers with ReLU activation and Dropout (0.1 rate)  
   - Output layer with Sigmoid activation for binary classification  

4. **Model Evaluation**
   - Evaluated model using **Confusion Matrix** and **Accuracy score**  
   - Achieved **100% accuracy** on the test dataset (based on confusion matrix results)  
   - Visualized results using a **heatmap**  

5. **Visualization**
   - Created a **bar chart** showing **average arrival delay by airline** to identify carriers with frequent delays  

---

## 📈 Results
- **ANN achieved 100% accuracy** on the test dataset (based on confusion matrix results)  
- Identified key delay patterns by airline  
- Successfully demonstrated the use of neural networks for binary classification in real-world flight data  

---

## 🧰 Tools & Libraries
- **Python**  
- **Pandas, NumPy** – Data handling and preprocessing  
- **Scikit-learn** – Encoding, scaling, and evaluation metrics  
- **TensorFlow / Keras** – Model building and training  
- **Seaborn, Matplotlib** – Data visualization  

---

## 💡 Key Skills Demonstrated
- Artificial Neural Networks (ANN) with Keras  
- Data preprocessing and feature encoding  
- Model training and evaluation using confusion matrix  
- Data visualization and storytelling  

---

## 📁 Files
- `Flight_delay_predict.ipynb` – Full Jupyter Notebook with preprocessing, model training, and evaluation  
- `flight_delay_predict.csv` – Dataset used for training and testing (not uploaded due to size limits)  
- `README.md` – Project documentation  

---

## 👩‍💻 Author
**Aswani Sol**  
Master’s in Data Analytics – Berlin, Germany  
[LinkedIn](https://www.linkedin.com/in/aswani-sol-663483210)

