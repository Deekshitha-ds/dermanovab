# DermaNova AI – Backend

### AI-Powered Facial Skin Analysis and Personalized Skincare Recommendation Platform

DermaNova AI is an intelligent skincare platform that combines computer vision, machine learning, and backend technologies to analyze facial skin concerns and provide personalized skincare recommendations.



This repository contains the Python backend responsible for application logic, API development, database operations, facial skin analysis, and recommendation-related services.

## Key Features

- **Facial Skin Analysis:** Processes facial images to identify visible skin concerns.
- **AI-Based Detection:** Integrates YOLO object detection to identify skin conditions such as blackheads, dark spots, nodules, papules, pustules, and whiteheads.
- **Image Processing:** Uses OpenCV, MediaPipe, and NumPy for image processing and facial analysis.
- **REST API Development:** Provides API endpoints for communication between the frontend and backend.
- **Database Management:** Uses MySQL and SQLAlchemy ORM to manage user profiles, scan results, and scan history.
- **Personalized Recommendations:** Supports skincare recommendation functionality based on analysis results.

## Technology Stack

| Category             | Technologies       |
| -------------------- | ------------------ |
| Programming Language | Python             |
| Backend Framework    | FastAPI            |
| Database             | MySQL              |
| ORM                  | SQLAlchemy         |
| Object Detection     | YOLO (Ultralytics) |
| Image Processing     | OpenCV, NumPy      |
| Facial Processing    | MediaPipe          |
| API Documentation    | Swagger / OpenAPI  |

## System Architecture

The backend acts as the central processing layer between the React frontend, database, and AI/ML components.
```
       React Frontend
             |
             v
        REST APIs
             |
             v
       FastAPI Backend
             |
       +-----+------+
       |            |
       v            v
   MySQL DB     AI/ML Models
       |            |
       |        YOLO / OpenCV
       |        MediaPipe
       |            |
       +-----+------+
             |
             v
      Analysis Results
             |
             v
   Personalized Recommendations
```

## Project Structure

The backend is organized into application modules for handling API operations, database interactions, and machine learning functionality.
The exact directory structure may vary according to the current implementation.


## Related Repository

**Frontend:** [DermaNova AI – React.js](https://github.com/Deekshitha-ds/DermaNova)

## Project Objective

The objective of DermaNova AI is to combine modern backend engineering and AI-based image analysis to build a practical skincare intelligence platform.



The project demonstrates hands-on experience with Python programming, backend development, REST API integration, relational database management, ORM, and computer vision.

## Developer

**Deekshitha M**



GitHub: [Deekshitha-ds](https://github.com/Deekshitha-ds)

---

*Developed as a full-stack AI-powered skincare platform.like this give me for frontend without that satrting with*
