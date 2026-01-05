# Flask Secrets - WTForms & Bootstrap Demo

A Flask web application demonstrating form handling with Flask-WTF, form validation, and Bootstrap 5 styling using Bootstrap-Flask.

## Features

- **Flask-WTF Forms**: Secure form handling with CSRF protection
- **Form Validation**: Email validation and password length requirements
- **Bootstrap 5 Styling**: Modern responsive UI using Bootstrap-Flask
- **Template Inheritance**: Clean Jinja2 template structure with base template

## Tech Stack

- Python 3.10+
- Flask
- Flask-WTF
- WTForms
- Bootstrap-Flask
- Bootstrap 5

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/arvie993/WTF_Forms.git
   cd WTF_Forms
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:
   ```bash
   python main.py
   ```

4. Open http://127.0.0.1:5000 in your browser

## Project Structure

```
├── main.py              # Flask application entry point
├── forms.py             # WTForms form definitions
├── requirements.txt     # Python dependencies
├── templates/
│   ├── base.html        # Base template with Bootstrap
│   ├── index.html       # Home page
│   ├── login.html       # Login form page
│   ├── success.html     # Successful login page
│   └── denied.html      # Access denied page
```

## Usage

1. Navigate to the home page
2. Click "Login" to access the login form
3. Enter credentials:
   - **Email**: Must be a valid email format
   - **Password**: Minimum 8 characters
4. Demo credentials: `admin@email.com` / `12345678`

## Form Validation

The login form includes:
- `DataRequired()` - Fields cannot be empty
- `Email()` - Must be a valid email format
- `Length(min=8)` - Password must be at least 8 characters

## License

This project is part of the 100 Days of Python course.
