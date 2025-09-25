# Money Management useing java and spring boot with Microservice

This is a simple money management application built with a React frontend and a Spring Boot backend.

**Keywords:** microservice, java

## Prerequisites

Before you begin, ensure you have the following installed:

*   [Java Development Kit (JDK)](https://adoptium.net/) (Version 17 or later recommended)
*   [Node.js and npm](https://nodejs.org/)

## How to Run the Application

To run this application, you will need to run both the backend and the frontend servers in separate terminals.

### Backend Setup

1.  **Set the `JAVA_HOME` Environment Variable:**

    Open a terminal and set the `JAVA_HOME` environment variable to the path of your JDK installation. Replace "C:\path\to\your\jdk" with your actual JDK path.

    ```powershell
    $env:JAVA_HOME = "C:\path\to\your\jdk"
    ```

2.  **Navigate to the Backend Directory:**

    ```powershell
    cd "c:\Users\lokes\OneDrive\Desktop\my_profile\Money management\backend\money_management"
    ```

3.  **Run the Backend Server:**

    ```powershell
    ./mvnw spring-boot:run
    ```

    The backend server will be running at `http://localhost:8080`.

### Frontend Setup

1.  **Navigate to the Frontend Directory:**

    Open a new terminal and navigate to the frontend directory:

    ```powershell
    cd "c:\Users\lokes\OneDrive\Desktop\my_profile\Money management\frontend\my-react-frontend"
    ```

2.  **Install Dependencies:**

    ```powershell
    npm install
    ```

3.  **Run the Frontend Server:**

    ```powershell
    npm run dev
    ```

    The frontend will be accessible in your browser, likely at `http://localhost:5173`.

---

&copy; 2025 lokeshwar reddy. All Rights Reserved.
