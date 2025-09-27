# Agriculture Consultation Website

A modern, responsive website for Mr Farmer Co, providing agriculture consultation services.

## Features

- Responsive design with smooth scrolling navigation
- Hero section with parallax background
- Services showcase
- Booking form with backend email submission
- Image gallery
- Client testimonials
- Contact information with embedded map

## Setup and Installation

1. Clone the repository or download the files.

2. Install Node.js if not already installed (https://nodejs.org/).

3. Navigate to the project directory and install dependencies:
   ```
   npm install
   ```

4. Set up email configuration:
   - Open `.env` file
   - Replace `your-email@gmail.com` with your Gmail address
   - Replace `your-app-password` with your Gmail app password (not your regular password)
     - To get an app password: Go to Google Account settings > Security > 2-Step Verification > App passwords
     - Generate a new app password for "Mail"

5. Run the server:
   ```
   npm start
   ```
   Or for development with auto-restart:
   ```
   npm run dev
   ```

6. Open your browser and go to `http://localhost:3000`

## Usage

- Navigate through the site using the menu
- Fill out the booking form to request a consultation
- Form submissions will be sent via email to the configured address

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Node.js
- Express.js
- Nodemailer

## License

ISC
# agriculture-consultation-2
