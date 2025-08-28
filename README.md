

<!-- PROJECT LOGO -->
<br />
<p align="center">
  <a href="https://github.com/MadhuMadhav123/Snap-Receipts">
    <img src="snap_receipts_frontend/assets/icon/launcher_icon.png" alt="Logo" width="100" height="100">
  </a>

  <h3 align="center">SNAP RECEIPT</h3>

  <p align="center">
    Automate the Receipt
    <br />
    <a href="https://github.com/MadhuMadhav123/Snap-Receipts"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="">View Demo</a>
    ·
    <a href="https://github.com/MadhuMadhav123/Snap-Receipts/issues">Report Bug</a>
    ·
    <a href="https://github.com/MadhuMadhav123/Snap-Receipts/issues">Request Feature</a>
  </p>
</p>

---

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#project-structure">Project Structure</a></li>
        <li><a href="#setup-instructions">Setup Instructions</a></li>
      </ul>
    </li>
    <li><a href="#testing-the-apis">Testing the APIs</a></li>
    <li><a href="#troubleshooting">Troubleshooting</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#application-screenshots">Application Screenshots </a></li>
  </ol>
</details>

---

## About The Project
 
**Snap Receipts**  A cross-platform receipt scanning application to help users track and analyze their spending.*  

The application uses **OCR** for text extraction and **Machine Learning (Python)** for category prediction, enabling users to identify their spending trends. With interactive visualizations, it becomes easy to analyze patterns and gain financial insights.  

---

## Features  
- **📸 Receipt Scanning:** Capture or upload receipts for automatic processing.  
- **🔍 Text Extraction:** OCR extracts key details from receipts.  
- **📊 Spending Visualization:** Interactive charts display spending trends.  
- **📂 Category Prediction:** Predict spending categories with machine learning.  

---

## Built With  
The project integrates the following technologies:  

[<img src="https://i.pinimg.com/736x/8a/7e/cc/8a7ecc44800a7d19fea8380929cf5757.jpg" alt="Flutter" width="50px" height="50px">](https://flutter.dev/) 
[<img src="https://i.pinimg.com/736x/f2/19/38/f2193882c1afaeef90450e3406eb61d0.jpg" alt="Dart" width="50px" height="50px">](https://dart.dev/) 
[<img src="https://i.pinimg.com/736x/26/16/d2/2616d25baee5c9fbe8661b37948a2c18.jpg" alt="Sprint Boot" width="50px" height="50px">](https://spring.io/projects/spring-boot)
[<img src="https://i.pinimg.com/736x/67/ed/2a/67ed2ac947b9dfcf283521309a304050.jpg" alt="Java" width="50px" height="50px">](https://www.java.com/en/)
[<img src="https://i.pinimg.com/736x/85/6e/45/856e4546b8c202dda03e97771f76f902.jpg" alt="Python" width="50px" height="50px">](https://www.python.org/)
[<img src="https://i.pinimg.com/736x/25/7a/1e/257a1e7655c3fa4f163b641ddbafef38.jpg" alt="Java" width="50px" height="50px">](https://fastapi.tiangolo.com/)

---

## Getting Started  

### Project Structure  
```plaintext  
Snap-Receipts/  
├── snap_receipts_frontend/  # Flutter frontend application  
│   ├── assets/              
├── back-end-main/           # Spring Boot backend  
├── category-prediction/     # Python ML module  
```  

---

### Prerequisites  
Make sure you have the following tools installed:  
- **Flutter:**  
  - Version: `3.24.3`  
  - Check installation:  
    ```bash  
    flutter --version  
    ```  
- **Java:**  
  - Version: `17.0.10`  
  - Check installation:  
    ```bash  
    java --version  
    ```  
- **Python:**  
  - Version: `3.12.2`  

---

### Setup Instructions  

#### 1. Clone the Repository  
```bash  
git clone https://github.com/your-repo-name/snap-receipts.git  
cd snap-receipts  
```

#### 2. Setup Backend (SpringBoot)  
1. Navigate to the `back-end-main` directory:  
   ```bash  
   cd back-end-main  
   ```
2. Set Up the MySQL Database:
   1. Launch XAMPP and start the MySQL server.
   2. Open phpMyAdmin at http://localhost/phpmyadmin.
   3. Create a new database **snapreceipts**.
   4. Update the database connection details in application.properties:
   ```bash
   # Database Configuration
   spring.application.name=Snap Receipts
   spring.datasource.url=jdbc:mysql://localhost:3306/snapreceipts?useSSL=false
   spring.datasource.username=root
   spring.datasource.password=
   spring.datasource.generate-unique-name=false
   server.port=8081
   
   # JPA Configuration
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.servlet.multipart.enabled=true

   # AWS Credentials to save images in S3 Bucket
   cloud.aws.credentials.access-key=API_KEY
   cloud.aws.credentials.secret-key=SECRET_KEY
   cloud.aws.region.static=REGION
   cloud.aws.bucket.folder.static=FOLDER_NAME
   cloud.aws.bucket.static=BUCKET_NAME

   ```
4. Build and Run the Application Using Gradle :  
   ```bash  
   ./gradlew bootRun 
   ```
5. Run the JAR file :
   ```bash  
   java -jar build/libs/<application-name>.jar
   ```
   The application will start on http://localhost:8081.
6. Testing APIs :  
   ```bash  
   Use a tool like Postman or curl to test the APIs
   ```
### API Endpoints

Below is a list of available API endpoints for interacting with the application:

| Method | Endpoint                              | Description                              |
|--------|--------------------------------------|------------------------------------------|
| POST   | `/api/users/user-create`             | Create a new user.                       |
| POST   | `/api/users/user-login`              | Login and fetch user details.            |
| POST   | `/api/ocr/create-expense`            | Create a new expense.                    |
| GET    | `/api/ocr/get-bills-history`         | Retrieve bill history.                   |
| GET    | `/api/ocr/get-categories-price-summary` | Get a category-wise price summary.       |
| GET    | `/api/ocr/spending/category-history` | Retrieve spendings based on filters.     |
| GET    | `/api/ocr/spending/total-spending`   | Get the total spending of a user.        |
| GET    | `/api/ocr/spending/category-wise-spends` | Retrieve spendings for a specific category. |

### Project Structure
```plaintext  
src/main/java
├── com.snap.receipts.ai
│   ├── config                        # Cross-Origin Resource Sharing
│   ├── controller                    # REST API Controllers
│   ├── dao                           # Database Repositories
│   ├── excepction.handler            # Excepction handler class
│   ├── model                         # Entity Classes
│   ├── response                      # Response pojos
│   ├── service                       # Business Logic
│   ├── utils                         # Utility classes
│   └── SnapReceiptsApplication.java  # Main Class 
```
#### 3. Setup Frontend (Flutter)  
1. Navigate to the `snap_receipts_frontend` directory:  
   ```bash  
   cd snap_receipts_frontend  
   ```  
2. Install dependencies:  
   ```bash  
   flutter pub get  
   ```  
3. Add a `.env` file inside the `assets/` directory with the following content:
  - **For production:**
     ```env  
     API_BASE_URL="https://snapreceipt.ddnsgeek.com"  
     ```
  - **For local development** (replace `<your-local-ip>` and `<port>` with your values):
     ```env
     API_BASE_URL="http://<your-local-ip>:8081"
     ```

5. To run on **Web**:  
   ```bash  
   flutter config --enable-web  
   flutter run -d chrome  
   ```  
6. To run on **Android**:  
   ```bash  
   flutter run  
   ```  

#### 4. Setup Machine Learning (Python)  
1. Navigate to the `category-prediction` directory:  
   ```bash  
   cd category-prediction  
   ```  
2. Create and activate a virtual environment:  
   - For Linux/macOS:  
     ```bash  
     python -m venv myenv  
     source myenv/bin/activate  
     ```  
   - For Windows:  
     ```bash  
     python -m venv myenv  
     myenv\Scripts\activate  
     ```  
3. Install dependencies:  
   ```bash  
   pip install -r requirements.txt  
   pip install fastapi uvicorn  
   ```  
4. Run the ML API Service:  
   ```bash  
   uvicorn main:app --reload  
   ```  
5. Open `http://127.0.0.1:8000/docs` in your browser to test APIs using Swagger UI.  

---

## Testing the APIs  

### Python ML Test  
- Use Swagger UI at `http://127.0.0.1:8000/docs`.  
- Example cURL command for `/product-categories`:  
  ```bash  
  curl -X POST "http://127.0.0.1:8000/product-categories" \  
  -H "Content-Type: application/json" \  
  -d '{"name": "example item"}'  
  ```  

---

## Troubleshooting  

### Common Issues  

#### **Flutter**  
- If `flutter pub get` fails:  
  ```bash  
  flutter clean  
  flutter pub get  
  ```  
- Verify Flutter is properly installed with the correct version:  
  ```bash  
  flutter --version  
  ```  

#### **Python**  
- If dependencies are not recognized, ensure the virtual environment is activated:  
  ```bash  
  source myenv/bin/activate  # Linux/macOS  
  myenv\Scripts\activate     # Windows  
  ```  
- If the ML API doesn’t start, ensure `FastAPI` and `Uvicorn` are installed:  
  ```bash  
  pip install fastapi uvicorn  
  ```  

---

## License  
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.  

---

## Application Screenshots
  
<table>
  <tr>
    <td><strong>Home Screen:</strong></td>
    <td><strong>Category Screen:</strong></td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/db43ffc0-401f-4775-b60d-f542056f07e1" alt="Mobile Home Screen" width="200" height="400">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/182ac06f-acb7-4e7a-8815-494d052c460a" alt="Category Screen" width="200" height="400">
    </td>
  </tr>
</table>
  
  ---
  
  ### **Web Application**  

---
# SnapReceipt
