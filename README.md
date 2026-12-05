# Django SMS Application

## Project Description

This project is a Django-based SMS application that allows users to send SMS messages through a web-based form. It integrates an SMS provider API to process and deliver messages.

The application includes input validation and error handling to ensure that users provide the required information before sending an SMS.

## Features

- User-friendly SMS form
- SMS provider API integration
- SMS message sending functionality
- Input validation
- Error handling and feedback
- Secure storage of API credentials

## Technologies Used

- Python
- Django
- HTML and CSS
- [Name of SMS Provider]
- [Other technologies used]

## Requirements

Before running the project, make sure you have:

- Python installed
- pip package manager
- Git
- An account with the SMS provider
- API credentials from your SMS provider

## Installation and Setup

### 1. Clone the Repository

git clone https://github.com/cathbantilan/SMS_Project_Activity

### 2. Navigate to the Project Folder

cd desktop SMS_Project_Activity

### 3. Create a Virtual Environment

python -m venv venv

### 4. Activate the Virtual Environment

Windows:

venv\Scripts\activate

### 5. Install Dependencies

pip install -r requirements.txt

### 6. Configure API Credentials

Configure your SMS provider API credentials using environment variables.

Do not upload your actual API keys or secret credentials to GitHub.

### 7. Apply Database Migrations

python manage.py migrate

### 8. Run the Django Server

python manage.py runserver

### 9. Open the Application

Visit the following URL in your browser:

http://127.0.0.1:8000/

## How to Use

1. Open the Django application in your browser.
2. Navigate to the SMS form.
3. Enter the recipient's phone number.
4. Type the SMS message.
5. Click the Send SMS button.
6. Check the displayed response to determine whether the message was successfully sent or encountered an error.

## Testing

The application can be tested by performing the following:

1. Run the Django development server.
2. Open the SMS form.
3. Submit a valid phone number and message.
4. Verify the SMS provider response.
5. Test the form using empty or invalid inputs.
6. Verify that appropriate error messages are displayed.

## Security

- API credentials are stored securely.
- Sensitive credentials should not be committed to GitHub.
- Input validation is implemented to prevent invalid submissions.

## Project Repository

GitHub: https://github.com/cathbantilan/SMS_Project_Activity

## Demonstration Video

Video Link: https://drive.google.com/file/d/1IIkTwHO3QZYj4wMD2IM9JZMFafGrBmn3/view?usp=sharing

## Contributors

- Catherine Bantilan
- Jedd Torralba
- Diannah Sajulga

All group members contributed to the development and completion of the project.
