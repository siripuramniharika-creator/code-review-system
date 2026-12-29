# AI-Powered Code Review Assistant

An AI-powered code review application that analyzes source code, identifies potential issues, and provides intelligent code review suggestions using Large Language Models (LLMs).

The application is developed using Angular, Tailwind CSS, Python, and FastAPI, with MySQL for database management. It integrates Ollama with the Qwen2.5-Coder model to perform AI-based code analysis and support code reviews across 10 programming languages.

## About the Project

Code reviews play an important role in software development by improving code quality, identifying potential bugs, and maintaining coding standards.

Traditional code review processes can be time-consuming and require developers to manually inspect source code to identify errors, inefficient implementations, and potential improvements.

This project aims to simplify the code review process by integrating artificial intelligence and Large Language Models to automatically analyze source code and generate meaningful review suggestions.

The application provides a web-based interface where users can submit source code, receive AI-generated feedback, and manage their previous code reviews.

The system uses Angular and Tailwind CSS for the frontend, FastAPI for backend API development, MySQL for persistent data storage, and Ollama with Qwen2.5-Coder for local AI-powered code analysis.

## Project Objectives

- Develop an AI-powered automated code review application.
- Integrate Large Language Models for intelligent source code analysis.
- Identify potential bugs, coding issues, and inefficient implementations.
- Generate meaningful code improvement suggestions.
- Support code reviews across multiple programming languages.
- Provide a user-friendly interface for submitting and reviewing source code.
- Maintain code review records for future reference.
- Implement secure user authentication and API access.

## Key Features

- User Registration and Login
- JWT-Based Authentication
- Password Hashing
- AI-Powered Code Analysis
- Integration with Ollama
- Qwen2.5-Coder LLM Integration
- Support for 10 Programming Languages
- Automated Code Review Suggestions
- Code Quality Analysis
- Potential Issue Identification
- Review History Management
- MySQL Database Integration
- RESTful API Communication
- Angular-Based User Interface

## Technology Stack

### Frontend
- Angular
- TypeScript
- HTML5
- CSS3
- Tailwind CSS

### Backend
- Python
- FastAPI
- RESTful APIs

### Artificial Intelligence and LLM
- Ollama
- Qwen2.5-Coder
- Large Language Models (LLMs)
- AI-Based Code Analysis

### Database
- MySQL

### Security
- JSON Web Token (JWT)
- Password Hashing
- CORS Configuration

### Development Tools
- Visual Studio Code
- Git
- GitHub
- Postman

## System Architecture

The application follows a client-server architecture in which the Angular frontend communicates with the FastAPI backend through RESTful APIs.

The backend handles user authentication, code review requests, AI model integration, database operations, and review history management.

Ollama runs the Qwen2.5-Coder model locally and processes the submitted source code to generate AI-based review feedback.

### System Workflow

1. The user accesses the application through the Angular frontend.
2. The user registers or logs in using valid credentials.
3. The backend authenticates the user and generates a JWT token.
4. The authenticated user submits source code for review.
5. The frontend sends the code and programming language to the FastAPI backend.
6. The backend prepares the code review request and communicates with the Ollama model.
7. Qwen2.5-Coder analyzes the submitted source code.
8. The AI model generates code review feedback and improvement suggestions.
9. The backend processes the response and stores the review information in MySQL.
10. The frontend displays the generated review results to the user.

## AI Implementation

The project integrates the Qwen2.5-Coder Large Language Model through Ollama to perform intelligent code analysis.

The model receives source code along with instructions describing the expected code review output.

The AI-based code review process involves:

1. Accepting source code from the user.
2. Identifying the selected programming language.
3. Preparing a structured prompt for code analysis.
4. Sending the prompt to the locally running Ollama model.
5. Processing the model-generated response.
6. Returning code review feedback to the frontend.
7. Storing the review results for future reference.

### Code Review Capabilities

The AI model is used to analyze submitted code and provide feedback on areas such as:

- Potential bugs and logical errors.
- Code readability and maintainability.
- Inefficient code implementations.
- Coding practices and improvements.
- Possible edge cases.
- Suggestions for better implementations.

*Note: AI-generated feedback should be reviewed by a developer and is not guaranteed to identify every defect or security vulnerability.*

## Large Language Model Integration

The application uses Ollama to run the Qwen2.5-Coder model locally.

### Why Ollama?

- Enables local execution of supported language models.
- Provides an interface for interacting with LLMs.
- Avoids requiring a third-party hosted LLM API for local inference.
- Allows integration with backend applications.

### Why Qwen2.5-Coder?

Qwen2.5-Coder is a code-focused language model designed to understand and generate programming code.

It is integrated into this application to analyze source code and provide relevant code review suggestions.

## Authentication and Security

The application implements authentication and security mechanisms to protect user accounts and authenticated API endpoints.

| Security Mechanism | Purpose |
|---|---|
| JWT Authentication | Provides token-based authentication for protected APIs |
| Password Hashing | Protects stored user passwords |
| CORS Configuration | Controls cross-origin frontend and backend communication |
| Protected API Endpoints | Restricts access to authenticated resources |

## Database Design

The application uses MySQL to store user information and code review records.

### Main Database Information

| Component | Purpose |
|---|---|
| User Management | Stores and manages registered user information |
| Authentication | Supports user authentication and access management |
| Code Review Records | Stores submitted code and corresponding review information |
| Review History | Maintains previous code review records for retrieval |

The database is named:

`code_review_system`

## API Implementation

The backend is developed using FastAPI and exposes RESTful endpoints for frontend-backend communication.

The API layer handles:

- User registration.
- User authentication.
- JWT token validation.
- Code review requests.
- AI model communication.
- Review result retrieval.
- Code review history management.

## Installation and Setup

### Prerequisites

- Python 3.x
- Node.js and npm
- Angular CLI
- MySQL Server
- Ollama
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/siripuramniharika-creator/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd code-review-system-service
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE code_review_system;
```

Configure the database connection details in the backend configuration.

Ensure that the MySQL server is running before starting the application.

### 4. Ollama Setup

Install Ollama from its official website:

https://ollama.com/

Pull the Qwen2.5-Coder model:

```bash
ollama pull qwen2.5-coder:latest
```

Start Ollama and ensure that the model is available locally.

### 5. Start the Backend Server

```bash
uvicorn main:app --reload
```

The backend API will be available at:

`http://127.0.0.1:8000/`

### 6. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd code-review-system
```

Install the required dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve
```

Open the application in your browser:

`http://localhost:4200/`

## Testing

The following test scenarios can be used to evaluate the application.

| Test Scenario | Expected Result |
|---|---|
| Valid Registration | User account is created |
| Valid Login Credentials | User is authenticated |
| Invalid Login Credentials | Access is denied |
| Valid JWT Token | Protected API access is granted |
| Invalid JWT Token | Access is denied |
| Valid Source Code | Code review request is processed |
| Supported Programming Language | AI analysis is performed |
| AI Model Response | Code review feedback is generated |
| Database Connection | Review records are stored successfully |
| Review History | Previous code reviews are retrieved |
| Invalid API Request | Appropriate error response is returned |

## Future Enhancements

- Integrate additional code-focused language models.
- Improve code review accuracy and response quality.
- Implement automated code quality scoring.
- Add code vulnerability and security analysis.
- Introduce code complexity analysis.
- Provide side-by-side code comparison.
- Generate optimized code suggestions.
- Add downloadable code review reports.
- Support GitHub repository integration.
- Implement automated pull request reviews.
- Deploy the application to a cloud platform.

## Project Limitations

- AI-generated suggestions may not always be accurate.
- Code analysis quality depends on the selected LLM and its capabilities.
- Local model inference requires sufficient system resources.
- Response time depends on hardware specifications and model size.
- AI-generated feedback does not replace manual code reviews or dedicated security testing.
- The application currently depends on the locally configured Ollama model.

## Application Screenshots

Add screenshots of your application in the following sections to demonstrate its functionality.

### 1. User Registration

Displays the registration interface for new users.

![User Registration](screenshots/registration.png)

### 2. User Login

Provides the login interface for registered users.

![User Login](screenshots/login.png)

### 3. Dashboard

Displays the main application dashboard.

![Dashboard](screenshots/dashboard.png)

### 4. Code Submission

Allows users to select a programming language and submit source code for analysis.

![Code Submission](screenshots/code-submission.png)

### 5. AI Code Review Results

Displays AI-generated code review feedback and improvement suggestions.

![Code Review Results](screenshots/code-review-results.png)

### 6. Review History

Displays previously submitted code reviews and their results.

![Review History](screenshots/review-history.png)

## Author

**Niharika Siripuram**

GitHub: https://github.com/siripuramniharika-creator

---

*AI Code Review Assistant – Making Code Reviews Smarter with Artificial Intelligence.*

<img width="1903" height="840" alt="image" src="https://github.com/user-attachments/assets/43c0b46c-a102-40d4-a751-b88633a7efe0" />
<img width="1890" height="858" alt="image" src="https://github.com/user-attachments/assets/fd5aeb59-e0a3-46e4-a17f-c3d11c29c42c" />
<img width="1888" height="717" alt="image" src="https://github.com/user-attachments/assets/e8730d00-9ee4-4b41-8a55-b4a81fac07ab" />
<img width="1898" height="851" alt="image" src="https://github.com/user-attachments/assets/d7eba27f-9ebe-4afd-867b-5f21791493b0" />
<img width="1893" height="715" alt="image" src="https://github.com/user-attachments/assets/c2efe8d0-bbe2-4c47-b2ff-a6b558f9a751" />
