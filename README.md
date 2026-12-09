# 🏢 Visitor Management System

A smart, face-recognition-based Visitor Management System designed to digitize and streamline visitor entry and exit processes in offices and organizations. The system enables visitor registration, facial recognition, check-in/check-out tracking, visitor history management, and department-wise occupancy monitoring through a web-based dashboard.

## Project Overview

Traditional visitor management systems rely on manual registers, which can be time-consuming, inefficient, and difficult to maintain.

This project aims to provide a secure and efficient digital solution by integrating face recognition with a web-based visitor management platform.

The system allows administrators to manage visitor records, monitor active visitors, track expected visitors, and maintain a centralized database of visitor information.

## Features

### 👤 Visitor Management
- Register new visitors with their personal details.
- Capture and recognize visitor faces using a webcam.
- Store visitor information and identity document details.
- Support multiple identity document types:
  - Aadhaar Card
  - PAN Card
  - Passport
  - Driving Licence
  - Other

### Check-In / Check-Out
- Record visitor check-in timestamps.
- Track visitor check-out timestamps.
- Maintain a list of currently active visitors.
- Generate visitor tokens for tracking.
- Manage expected and pre-registered visitors.

###  Admin Dashboard
- View visitor statistics.
- Monitor active visitors.
- Track department-wise occupancy.
- Access visitor records and history.

###  Visitor History
- Search visitor records.
- Filter records based on relevant criteria.
- View previous visit details.
- Manage and delete visitor records.

###  Face Recognition
- Webcam-based face detection and recognition.
- Facial feature extraction using InsightFace.
- Face analysis using the `buffalo_l` model.
- Image processing using OpenCV.

### 🐳 Deployment
- Docker-based containerization.
- Docker Compose for managing services.
- Environment variable configuration.
- Production-oriented deployment structure.

##  Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Python | Backend programming |
| Flask | Backend framework and REST API |
| MySQL | Database management |
| SQLite | Initial prototype database |
| InsightFace | Face recognition |
| buffalo_l | Pretrained face analysis model |
| OpenCV | Webcam capture and image processing |
| Docker | Containerization |
| Docker Compose | Multi-container management |
| HTML5, CSS3, JavaScript | Web interface |
| Git & GitHub | Version control |

##  System Architecture

```mermaid
flowchart TD
    A[User / Administrator] --> B[React.js Frontend]
    B --> C[Flask Backend - Python]
    C --> D[Face Recognition Module]
    D --> E[InsightFace - buffalo_l]
    D --> F[OpenCV Webcam Processing]
    C --> G[MySQL Database]
    G --> H[Visitor Records]
    G --> I[Check-in / Check-out History]
    G --> J[Department & Host Details]
```

### Architecture Explanation

- **Frontend:** React.js provides the user interface for visitor registration, dashboard management, and visitor history.
- **Backend:** Flask handles API requests, business logic, visitor operations, and communication with the frontend.
- **Face Recognition Module:** InsightFace and OpenCV are used for facial analysis and webcam-based recognition.
- **Database:** MySQL stores visitor details, visit records, and other relevant information.
- **Deployment:** Docker and Docker Compose help containerize and manage the application services.

## 🔄 Workflow

1. The visitor arrives at the organization.
2. The system captures the visitor's face using a webcam.
3. The face recognition module analyzes the captured image.
4. The system identifies a registered visitor or allows registration of a new visitor.
5. The visitor provides personal information, identity details, host, and purpose of visit.
6. The backend processes the request and stores the visitor information.
7. A check-in record is created.
8. The administrator can monitor active visitors through the dashboard.
9. When the visitor leaves, the check-out time is recorded.
10. The visit is stored in the visitor history for future reference.

## 📁 Project Structure

```text
visitor-management-system/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.js
│   ├── package.json
│   └── .env
│
├── backend/
│   ├──
