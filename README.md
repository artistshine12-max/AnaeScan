# AnaeScan 

**Non-Invasive Smartphone Anemia Screening**

AnaeScan is a lightweight, mobile-first web application designed to make preliminary anemia-risk screening faster, accessible, and affordable. By turning a smartphone camera into a first-line digital screening aid, this tool is specifically designed for low-resource and community healthcare settings.

> **Disclaimer**: This application is intended as a screening and triage aid. It is not a definitive medical diagnosis and does not replace clinical testing.

## Vision
To enable frontline workers to identify individuals in need of confirmatory hemoglobin testing, enabling earlier referral and better health outcomes without the need for traditional blood sampling, consumables, or specialized infrastructure.

## Key Features
*   **Guided Camera Capture**: Mobile-first workflow with instructions for consistent image acquisition.
*   **Automated Quality Guard**: Validates lighting, focus, and framing before analysis to ensure usable samples.
*   **Non-Invasive ROI Analysis**: Automatically isolates the lower-eye conjunctiva or palm region to extract color-based features.
*   **Instant Risk Stratification**: Translates color features into clear risk categories (Lower, Moderate, Higher) for rapid triage.
*   **Offline-Friendly & Privacy-Aware**: Core processing runs locally on the device, minimizing the need for transmission or storage of sensitive patient images.
*   **Offline PDF Summary**: Generates a shareable screening/referral summary with patient metrics.

## System Architecture
The processing flow follows these stages:
1.  **Capture**: User-guided input with quality validation.
2.  **Analysis**: ROI detection and color feature extraction.
3.  **Output**: Screening index calculation, risk tier assignment, and referral summary generation.

## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React.js / HTML5 | Mobile-first interface & camera integration |
| **Styling** | Tailwind CSS / Bootstrap | Responsive UI design |
| **Computer Vision**| JavaScript Canvas API / OpenCV / NumPy | Pixel sampling & color feature extraction |
| **Report Gen** | jsPDF / pdfmake | Client-side PDF screening report generation |
| **Backend** | FastAPI / Express.js (Optional) | Future API & analytics layer |
| **Model Layer** | Lightweight ML / Configurable Rules | Prototype experimentation |

## Implementation Plan
1.  **Foundation & UI**: Project setup, navigation, and camera access.
2.  **Vision Prototype**: Image quality checks and ROI extraction.
3.  **Risk Engine**: Linking features to the screening index and dashboard.
4.  **PDF Output**: Generating offline referral summaries.
5.  **Testing & Demo**: Usability improvements and demonstration preparation.
