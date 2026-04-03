# AML Visual Question Answering System
This project implements a Visual Question Answering (VQA) system for the classification of Acute Myeloid Leukemia (AML) subtypes in White Blood Cell (WBC) images. It leverages a trained attention-based deep learning model to predict AML subtypes and answer natural language questions about the images. The system is exposed via a FastAPI backend for API-driven interactions and also includes a Gradio interface for a quick demo.


# Features
Image Classification: Classifies WBC images into 'Healthy', 'NPM1_flatten', or 'RUNX1_RUNX1T1_flatten' AML subtypes.
Visual Question Answering (VQA): Answers natural language questions about the provided image, such as:
"Is this AML?"
"What subtype is this?"
"Is this healthy?"
"Why is this AML?" (with visual explanation)



# Explainability (Grad-CAM):

Provides visual explanations (heatmaps and circles) showing which regions of the image the model focused on for its predictions.
FastAPI Endpoint: A production-ready API for programmatic access to the VQA system.
Gradio User Interface: An interactive web demo for easy testing and visualization.
Semantic Question Matching: Utilizes Universal Sentence Encoder (USE) for robust matching of user questions to predefined intents.
