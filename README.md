🎓 Automated Student Management System

An automated student registration and management system built using n8n, Google Sheets, and Gmail. This project automates student registration, stores student information, and sends email notifications without manual intervention.

📌 Project Overview

The Automated Student Management System is designed to simplify the student registration process using workflow automation.

Students can submit their details through an online registration form. The n8n workflow automatically collects the information, stores it in Google Sheets, and sends confirmation emails to students and notifications to administrators.

✨ Features
📝 Online student registration form.
👨‍🎓 Collect student personal and academic details.
📊 Automatically store student data in Google Sheets.
📧 Send registration confirmation emails.
🔔 Notify administrators about new registrations.
⚡ Reduce manual data entry using automation.
🔄 Streamline student registration management.
🛠️ Technologies Used
Technology	Purpose
n8n Cloud	Workflow automation
Google Sheets	Student database
Gmail	Email notifications
n8n Form Trigger	Student registration form
🔄 Workflow Architecture
text
       Student Registration Form
                  |
                  v
            n8n Form Trigger
                  |
                  v
             Data Validation
                  |
                  v
            Google Sheets
             (Append Row)
                  |
                  v
          Gmail Confirmation
                  |
                  v
          Admin Notification

📋 Student Information Collected

The system collects the following information:

Field	Description
Student Name	Full name of the student
Student ID	Unique student identification
Email Address	Student email address
Phone Number	Student contact number
Course	Selected academic course
Department	Student department
Year of Study	Current academic year
⚙️ How It Works
A student opens the online registration form.
The student enters the required personal and academic details.
The n8n Form Trigger receives the submitted information.
The workflow validates the submitted data.
Google Sheets automatically stores the student information.
Gmail sends a registration confirmation email to the student.
The administrator receives a notification about the new registration.
🚀 Setup Instructions
Step 1: Create an n8n Account
Visit n8n Cloud.
Create an account or log in.
Create a new workflow.
Step 2: Configure the Registration Form
Add an n8n Form Trigger node.
Create the student registration form.
Add all seven student information fields.
Step 3: Configure Google Sheets
Create a Google spreadsheet named Student Database.
Add the required column headers.
Connect your Google account to n8n.
Add the Google Sheets node.
Select the Append Row operation.
Map the form fields to the spreadsheet
