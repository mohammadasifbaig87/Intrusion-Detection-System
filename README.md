DoS Attack Detection and Mitigation System using AWS Cloud
Project Description

This project presents an intelligent cloud-based Intrusion Detection and Prevention System (IDPS) designed to detect and mitigate Denial of Service (DoS) attacks in real time using Machine Learning and AWS cloud services.

The system is trained using the NSL-KDD dataset and focuses on extracting VPC-compatible network traffic features such as protocol type, destination port, packet count, bytes transferred, and connection duration. Multiple Machine Learning algorithms including XGBoost, Random Forest, K-Nearest Neighbors (KNN), Artificial Neural Networks (ANN), and Deep Neural Networks (DNN) were evaluated for intrusion detection performance.

Among the tested models, XGBoost was selected as the primary deployment model due to its high detection accuracy, faster prediction speed, and suitability for real-time cloud environments.

The trained model is deployed on AWS using a serverless architecture. AWS Lambda processes VPC Flow Logs in real time, transforms the logs into machine learning features, and predicts whether the traffic is normal or malicious. When an attack is detected, the system automatically blocks the attacker IP address using Network ACL rules and sends security alerts through Amazon SNS.

This project demonstrates the integration of Machine Learning, Cybersecurity, and Cloud Computing to build a scalable and automated cloud-native intrusion detection solution.


Key Features
Real-time DoS attack detection
AWS VPC Flow Log monitoring
Machine Learning-based intrusion analysis
Automatic malicious IP blocking using Network ACLs
Email alert system using Amazon SNS
Cloud-native serverless deployment using AWS Lambda
Scalable and automated security architecture


Technologies Used
Python
Scikit-learn
XGBoost
TensorFlow/Keras
Pandas & NumPy
AWS Lambda
AWS S3
AWS SNS
AWS VPC Flow Logs
AWS CloudWatch
AWS Network ACL




Machine Learning Models Evaluated
XGBoost
Random Forest
Logistic Regression
K-Nearest Neighbors (KNN)
Artificial Neural Network (ANN)
Deep Neural Network (DNN)





Dataset Used
NSL-KDD Dataset




Workflow



NSL-KDD Dataset
        ↓
Feature Extraction & Preprocessing
        ↓
Machine Learning Model Training
        ↓
Model Deployment on AWS
        ↓
VPC Flow Log Monitoring
        ↓
Real-Time Attack Prediction
        ↓
Automatic IP Blocking & Alerting
