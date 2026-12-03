
<div align="center">

<h1 style="color:#D6A84F;">ADVENTURE ESCAPE SA</h1>

<h3>Explore More. Experience Adventure.</h3>

<p>Discover South Africa, one adventure at a time.</p>

<img src="https://img.shields.io/badge/HTML-71.2%25-A64B2A?style=for-the-badge&logo=html5&logoColor=white">
<img src="https://img.shields.io/badge/CSS-15.5%25-6E3828?style=for-the-badge&logo=css3&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-13.3%25-D6A84F?style=for-the-badge&logo=javascript&logoColor=24170F">

</div>

---

## About the Project

**Adventure Escape SA** is a responsive adventure and tourism website designed to showcase adventure activities, destinations, accommodation and travel packages across South Africa.

The platform allows visitors to explore experiences, discover destinations, view accommodation options and access important visitor information.

It also includes a booking calculator, customer account functionality and integration with the Expo booking API.

The website follows a warm adventure-inspired visual identity using dark brown, russet, gold and cream.

## Brand Identity

| Colour | Hex Code | Usage |
|---|---|---|
| Dark Brown | `#2B1B16` | Main backgrounds |
| Russet | `#A64B2A` | Primary accents |
| Warm Gold | `#D6A84F` | Highlights |
| Warm Cream | `#F4EBDD` | Light backgrounds |

## Features

### Website Navigation
- Home page
- About Adventure Escape SA
- Activities
- Destinations
- Accommodation
- Packages
- Gallery
- Safety information
- Contact information

### Booking System
- Interactive booking form
- Activity and accommodation selection
- Booking fee calculator
- Activity discount tiers
- Booking date validation
- Expo booking API integration

### Customer Accounts
- Email and password registration
- Customer login
- Email verification
- Account sign-out
- Customer booking history
- Server-side authentication

### Booking Validation
- South African time zone support (`Africa/Johannesburg`)
- 24-hour activity booking cut-off
- Accommodation date-range validation
- Server-side booking validation

### Responsive Design
- User-friendly layouts
- Consistent website styling
- Responsive page presentation
- Accessible navigation

---

## Website Pages

| File | Description |
|---|---|
| `index.html` | Main landing page |
| `welcome.html` | Welcome page |
| `about.html` | About the business |
| `activities.html` | Adventure activities |
| `destinations.html` | Destination information |
| `accommodation.html` | Accommodation options |
| `packages.html` | Adventure packages |
| `fees.html` | Booking calculator |
| `account.html` | Customer accounts |
| `gallery.html` | Image gallery |
| `safety.html` | Safety information |
| `contact.html` | Contact information |

## Project Structure

```text
AdventureEscapeWebsite/
│
├── css/
│   └── Website stylesheets
│
├── images/
│   └── Images and visual assets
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
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layouts |
| JavaScript | Interactive functionality |
| Expo | Mobile application integration |
| Vercel | Deployment configuration |
| Render | Deployment configuration |

## Installation and Setup

### Requirements

- Visual Studio Code
- Google Chrome or another modern browser
- Local development server
- Access to the deployed booking API for API-connected features

### Run Locally

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Open the project directory.
4. Start a local development server.
5. Open `index.html` through the local server.

Some account and booking features require an approved website origin and a deployed API.

---

## Booking API Configuration

The website uses an HTTPS booking API to process booking requests.

For Vercel deployment:

1. Configure `vercel.json`.
2. Set `BOOKING_API_URL` to the deployed API's HTTPS origin.
3. Set `EXPO_PUBLIC_BOOKING_API_URL` in the Expo application to the same API origin.
4. Redeploy the website.

The API is responsible for:
- Booking validation
- Availability checks
- Booking processing
- Email notifications

Static website hosting does not independently process or confirm bookings.

## Customer Account Configuration

The `account.html` page communicates with the server API.

Configuration requirements:

1. Set the `account-api-url` meta tag in `account.html`.
2. Add the website origin to `ALLOWED_ORIGINS`.
3. Configure `ACCOUNT_VERIFICATION_URL` on the server.
4. Configure `BOOKING_API_URL` in Vercel.

Customers must verify their email addresses before signing in.

Authenticated customers can view their booking history through the server API.

## Deployment

The repository includes:

- `vercel.json` – Vercel deployment configuration.
- `render.yaml` – Render deployment configuration.

Before deployment:

1. Verify the configuration files.
2. Configure the required environment variables.
3. Ensure HTTPS is enabled for the API.
4. Add the website origin to the API's allowed origins.
5. Test the registration and booking processes.

---

## Security and Data Protection

- Use HTTPS for API communication.
- Never expose passwords or private API keys in frontend files.
- Handle authentication through the server API.
- Require email verification.
- Validate booking requests on the server.
- Restrict booking history to authenticated customers.
- Configure allowed website origins.

## Future Improvements

- Enhanced customer dashboard.
- Improved booking management.
- Additional South African destinations.
- Interactive adventure gallery.
- Online payment integration.
- Booking notifications.
- Advanced analytics and reporting.
- Improved mobile experience.

## Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request.

---

<!-- ================= FOOTER ================= -->

<div align="center">

<table width="100%" border="0" cellpadding="20" cellspacing="0">
<tr>
<td align="center" bgcolor="#2B1B16">

<h1>
<font color="#D6A84F">ADVENTURE ESCAPE SA</font>
</h1>

<h3>
<font color="#F4EBDD">EXPLORE MORE. EXPERIENCE ADVENTURE.</font>
</h3>

<p>
<font color="#F4EBDD">
Discover South Africa, one adventure at a time.
</font>
</p>

<br>

<img src="https://img.shields.io/badge/ADVENTURE-RUSSET-A64B2A?style=for-the-badge">
<img src="https://img.shields.io/badge/EXPLORATION-GOLD-D6A84F?style=for-the-badge">
<img src="https://img.shields.io/badge/EXPERIENCE-CREAM-F4EBDD?style=for-the-badge">

<br><br>

<table width="100%" cellpadding="12" cellspacing="0">
<tr>
<td align="center" bgcolor="#A64B2A">
<font color="#FFFFFF">
<b>YOUR JOURNEY STARTS HERE</b>
</font>
</td>
</tr>
</table>

<br>

<font color="#F4EBDD">
© 2026 Adventure Escape SA. All Rights Reserved.
</font>

<br>

<font color="#D6A84F">
Website Documentation | HTML5 | CSS3 | JavaScript
</font>

<br><br>

<a href="#adventure-escape-sa">
<font color="#D6A84F">↑ BACK TO TOP</font>
</a>

</td>
</tr>
</table>

</div>

<!-- =============== END FOOTER =============== -->

---

<div align="center">

**ADVENTURE ESCAPE SA**

*Your journey. Your adventure. Your escape.*

</div>
