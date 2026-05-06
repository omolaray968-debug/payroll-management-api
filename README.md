# payroll-management-api
Payroll Management System API

A RESTful backend application built with Node.js and Express for managing payroll operations, including user authentication, role-based access control, and secure data handling.



   Features
	  User registration and login
		JWT-based authentication
		Role-based access control (Admin, Staff, User)
		Secure password hashing
		CRUD operations for payroll data
	  Input validation and error handling
	  Structured backend architecture


 Tech Stack
	Node.js
	Express.js
	MongoDB 
	JWT (Authentication)
	bcrypt (Password hashing)

Project Structure 

src/
├── controllers
├── routes
├── services
├── models
├── middlewares
├── utils

installation and setup 
# Clone the repository
https://github.com/omolaray968-debug/payroll-management-api.git

# Navigate into the project
cd payroll-management-api

# Install dependencies
npm install

# Start the server
npm run dev


API Endpoint 
Method.      Endpoint.        Description 
POST.    /api/auth/register   Register user 
POST.     /api/auth/login.    Login user 
GET.      /api/payroll.       Get Payroll
POST.     /api/payroll.       Create Payroll


Team Collaboration

This project was developed as part of a team of 20 during a backend development capstone project . My contributions included:
		Implementing authentication and JWT security
		Hashing passwords using bcrypt
	  Building and testing API endpoints
		Contributing to backend structure and debugging
    Implemented JWT authentication
Added password hashing with bcrypt
Created payroll CRUD endpoints

