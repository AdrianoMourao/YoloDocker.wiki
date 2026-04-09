# YOLO Detection System with Docker

## Overview

This project implements an object detection system using YOLO with a containerized architecture based on Docker.

The system is composed of:
- Frontend: Streamlit
- Backend: FastAPI + YOLO
- Database: PostgreSQL

## Objective

Build a modular, scalable and reproducible system capable of:
- Detecting objects in images
- Storing results and metadata
- Providing a simple user interface

## Components

Frontend:
- Image upload
- Class selection
- Result visualization
- Basic dashboard

Backend:
- REST API
- YOLO inference
- Class filtering
- Data persistence

Database:
- Stores detections
- Stores bounding boxes
- Maintains history

## Docker

Services:
- frontend
- backend
- db

Run the system:

docker compose up --build


Network:
- Internal communication via service names (backend, db)

Volumes:
- Image uploads: ./backend/uploads
- Database: postgres_data

## Pipeline

1. Image upload
2. Request to API
3. YOLO inference
4. Class filtering
5. Save results in database
6. Return response

## Database

Table: detections
- id
- filename_original
- filename_result
- target
- found

Table: boxes
- id
- detection_id
- class_name
- confidence
- x1, y1, x2, y2

Relationship:
- One detection has multiple boxes

## API

POST /detect  
Performs inference

GET /detections  
Returns history

GET /image/{filename}  
Returns processed image

## Execution

Requirements:
- Docker
- Docker Compose

Run:

docker compose up --build


Access:
- Frontend: http://localhost:8501
- Backend: http://localhost:8000/docs

## Future Work

- Model quantization (INT8)
- Edge deployment
- Advanced dashboard
- Performance metrics
