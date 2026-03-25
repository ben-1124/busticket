# Bus Ticket Booking Website

## Project Overview
This project is a full-stack bus ticket booking website aimed at providing an easy-to-use platform for users to book bus tickets online. The application leverages a React TypeScript frontend for a responsive user interface and a Spring Boot Java backend to handle the server-side logic and database interactions.

## Tech Stack
- **Frontend:** React, TypeScript
- **Backend:** Spring Boot (Java)
- **Database:** MySQL

## Setup Instructions
1. **Clone the repository:**  
   ```bash
   git clone https://github.com/ben-1124/busticket.git
   cd busticket
   ```

2. **Frontend Setup:**  
   - Navigate to the `frontend` directory:  
     ```bash
     cd frontend
     ```  
   - Install the necessary dependencies:  
     ```bash
     npm install
     ```  
   - Start the frontend server:  
     ```bash
     npm start
     ```  

3. **Backend Setup:**  
   - Navigate to the `backend` directory:  
     ```bash
     cd ..\backend
     ```  
   - Ensure you have Java and Maven installed, then build the backend:  
     ```bash
     mvn clean install
     ```  
   - Start the backend server:  
     ```bash
     mvn spring-boot:run
     ```  

4. **Database Setup:**  
   - Ensure you have MySQL installed and running.  
   - Create a new database for the project and import the schema from the `db` folder (if provided).

5. **Testing the Application:**  
   - Once both the frontend and backend are running, navigate to `http://localhost:3000` in your browser to access the application.

## Contributing
Please feel free to submit issues, feature requests, and pull requests.  
Let's work together to improve this project!  

## License
This project is licensed under the MIT License.