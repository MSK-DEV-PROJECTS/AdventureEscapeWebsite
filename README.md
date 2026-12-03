<div align="center">ADVENTURE ESCAPE SA

Explore More. Experience Adventure.

Discover South Africa, one adventure at a time.

"HTML" (https://img.shields.io/badge/HTML-71.2%25-A64B2A?style=for-the-badge&logo=html5&logoColor=white)
"CSS" (https://img.shields.io/badge/CSS-15.5%25-6E3828?style=for-the-badge&logo=css3&logoColor=white)
"JavaScript" (https://img.shields.io/badge/JavaScript-13.3%25-D6A84F?style=for-the-badge&logo=javascript&logoColor=24170F)

</div>---

About the Project

Adventure Escape SA is a responsive website designed to showcase adventure activities, destinations, accommodation and travel packages across South Africa.

The website provides visitors with an accessible platform to discover adventure experiences, explore destinations, view accommodation options and access important visitor information.

The platform also includes a booking calculator, customer account functionality and integration with the Expo booking API.

The website follows a warm adventure-inspired design using dark brown, russet and gold colours to create a consistent visual identity.

Brand Identity and Colour Palette

The website uses an earthy colour scheme inspired by adventure, nature and exploration.

Colour| Hex Code| Purpose
Dark Brown| "#2B1B16"| Main backgrounds and headings
Russet| "#A64B2A"| Primary accents and highlights
Warm Gold| "#D6A84F"| Secondary accents and important elements
Warm Cream| "#F4EBDD"| Light backgrounds and text contrast

Main Features

1. Website Navigation

- Home page
- About Adventure Escape SA
- Activities
- Destinations
- Accommodation
- Packages
- Gallery
- Safety information
- Contact information

2. Booking System

- Interactive booking form.
- Activity and accommodation selection.
- Booking fee calculator.
- Activity discount tiers.
- Booking date validation.
- Integration with the Expo booking API.

3. Customer Accounts

- Email and password registration.
- Customer sign-in.
- Email verification.
- Account sign-out.
- Customer booking history.
- Server-side account authentication.

4. Booking Validation

- Uses the "Africa/Johannesburg" time zone.
- Implements a 24-hour activity booking cut-off.
- Validates accommodation date ranges.
- Performs availability checks through the booking API.

5. Responsive Design

- User-friendly website layout.
- Consistent visual styling.
- Responsive presentation across different screen sizes.
- Accessible navigation and website content.

Website Pages

File| Description
"index.html"| Main website landing page
"welcome.html"| Welcome page
"about.html"| About Adventure Escape SA
"activities.html"| Adventure activities
"destinations.html"| Destination information
"accommodation.html"| Accommodation options
"packages.html"| Available packages
"fees.html"| Booking form and fee calculator
"account.html"| Customer registration and login
"gallery.html"| Adventure image gallery
"safety.html"| Safety information
"contact.html"| Contact information

Project Structure

AdventureEscapeWebsite/
│
├── css/
│   └── Website stylesheets
│
├── images/
│   └── Website images and visual assets
│
├── js/
│   └── JavaScript functionality
│
├── scripts/
│   └── Project scripts
│
├── .gitignore
├── README.md
│
├── index.html
├── welcome.html
├── about.html
├── activities.html
├── destinations.html
├── accommodation.html
├── packages.html
├── fees.html
├── account.html
├── gallery.html
├── safety.html
├── contact.html
│
├── render.yaml
└── vercel.json

Technologies Used

Technology| Purpose
HTML5| Website structure and content
CSS3| Styling, layouts and responsive design
JavaScript| Interactive functionality and API communication
Expo| Mobile application and shared booking functionality
Vercel| Website deployment configuration
Render| Deployment configuration

Installation and Setup

Requirements

Before running the project, ensure that you have:

- Visual Studio Code or another code editor.
- A modern web browser.
- A local development server.
- Access to the deployed booking API for account and booking functionality.

Running the Website Locally

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Open the project directory.
4. Start a local development server.
5. Open "index.html" in your browser through the local server.

You can also open "index.html" directly for basic browsing. However, API-connected features may require an approved website origin and a deployed API.

Booking API Configuration

The booking form requires an explicit HTTPS booking API URL.

The website communicates with the Expo booking API rather than independently processing bookings through static hosting.

For Vercel deployment:

1. Configure the project using "vercel.json".
2. Set the "BOOKING_API_URL" environment variable to the deployed API's HTTPS origin.
3. Configure "EXPO_PUBLIC_BOOKING_API_URL" in the Expo application to use the same API origin.
4. Redeploy the website so the configured API origin is inserted into the generated "fees.html" and "account.html" files.

The API must allow the deployed website's origin.

The API is responsible for:

- Booking validation.
- Availability checks.
- Booking processing.
- Email notifications.

Static hosting alone cannot store or confirm bookings.

Customer Account Configuration

The "account.html" page communicates with the server API to manage customer accounts.

Configuration requirements:

1. Set the "account-api-url" meta tag in "account.html" to the deployed API origin.
2. Add the website origin to the API's "ALLOWED_ORIGINS" configuration.
3. Configure "ACCOUNT_VERIFICATION_URL" on the server to point to the deployed website's account page.
4. Configure "BOOKING_API_URL" in the Vercel project.

Customers must verify their email addresses before signing in.

Authenticated customers can view their booking history. The server validates sessions and ensures that booking history is associated with the correct account.

The website and Expo application share account and booking records when they use the same API origin.

The installable Android APK is built from the Expo application and distributed separately.

Deployment

The repository includes deployment configuration files:

- "vercel.json" – Vercel project configuration.
- "render.yaml" – Render deployment configuration.

Before deploying:

1. Confirm that the deployment configuration is correct.
2. Configure the required environment variables.
3. Ensure that the booking API uses HTTPS.
4. Add the deployed website origin to the API's allowed origins.
5. Test registration, email verification and booking functionality.

Security and Data Protection

Security is important when handling customer accounts and booking information.

The project follows these principles:

- Use HTTPS for API communication.
- Do not expose passwords or private API keys in frontend files.
- Handle authentication through the server API.
- Require email verification before account sign-in.
- Validate booking requests on the server.
- Restrict booking history to authenticated customer sessions.
- Configure allowed website origins.

Future Improvements

Potential improvements for future development include:

- Enhanced booking dashboard.
- Improved customer account management.
- Additional adventure destinations.
- More interactive gallery features.
- Enhanced mobile responsiveness.
- Additional payment integration.
- Improved booking notifications.
- Advanced analytics and reporting.

Contributing

Contributions and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Test the updated website.
5. Submit a pull request explaining your improvements.

---

<div align="center">ADVENTURE ESCAPE SA

EXPLORE MORE. EXPERIENCE ADVENTURE.

Discover South Africa, one adventure at a time.

<br>© 2026 Adventure Escape SA. All Rights Reserved.

<sub>Website documentation | HTML5 | CSS3 | JavaScript</sub>

<br>"Back to Top" (#adventure-escape-sa)

</div>---

Adventure Escape SA – Your journey starts here.
