📌 API Testing & Automation – Restful Booker

Overview
This project contains API testing and automation for the Restful Booker API, a sample hotel booking system used for practicing REST API testing.

🔗 API Under Test

Base URL: https://restful-booker.herokuapp.com

Documentation: Restful Booker API Docs

⚙️ Tools & Tech

Postman

JavaScript (Postman test scripts)



🧪 What I Tested

I covered the full booking lifecycle:

🔐 Authentication

Generate auth token (POST /auth)

📦 Booking APIs

Get all bookings (GET /booking)

Get booking by ID (GET /booking/{id})

Create booking (POST /booking)

Update booking (PUT /booking/{id})

Delete booking (DELETE /booking/{id})

👉 These endpoints are part of CRUD operations in the API

✅ Test Scenarios

Status code validation (200, 201, 404, etc.)

Response body validation

Schema validation (if you did)

Response time check

Negative testing (invalid data, missing fields)

Auth validation for secured endpoints

🤖 Automation

Wrote test scripts in Postman using JavaScript

Automated validation using:

pm.test()

pm.expect()

Used environment variables for dynamic data



Generated reports
