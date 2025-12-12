# Human-action-recognition
This repository contains a Human Activity Recognition (HAR) using deep learning diffrent techniques to classify physical activities based on time series data (video inputs).
I have compared several model result, which each model is using a different technique.
The project demonstrates a full end-to-end pipeline for sensor based activity classification and serves as a strong foundation for real world applications.

Human Activity Recognition is the task of identifying physical movements performed by a person.
This project implements a supervised learning pipeline that:
	•	Processes raw motion data
	•	Extracts statistical and temporal features
	•	Trains a classification model
	•	Evaluates performance using standard metrics
	•	Provides an inference interface for real-time or offline predictions

The architecture and dataset can be easily adapted for various HAR tasks.

## techniques 
Data Preprocessing
	•	Scaling/normalization
	•	Windowing and segmentation of sensor signals

	•	Model Architectures
(Choose the correct option for your project; 
	•	Deep Learning: LSTM / GRU networks for time-series, has developed to Bidirectional 
	•	CNN / 3D pose estimation hybrid with LSTM/GRU
	•	Transformers for sequence modeling
	•	Evaluation Metrics
	•	Accuracy
	•	Precision, Recall, F1-Score
	•	Confusion Matrix
	•	Per-class performance breakdown
	•	Deployment-Ready
	•	Modular prediction module
	•	Inference script accepting raw or preprocessed data
	•	Support for real-time predictions (if sensor streaming is enabled)