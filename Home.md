Welcome to the Turjuman wiki!
Turjuman - Translation Application
Turjuman is a dynamic and user-friendly translation application that allows users to translate text
between different languages, save translations, and optionally mark them as favorites. The
application provides a personalized experience, enabling users to manage their translations
securely.
---
## Features
- Dynamic Translation: Translate single words or entire sentences between multiple languages.
- Favorites Management: Mark translations as favorites for quick access.
- User-Specific Data: Securely save translations for individual users.
- Language Pair Support: Specify source and target languages for precise translations.
- Search and Filters: Retrieve translations based on keywords, languages, or favorites.
- Auto Language Detection: Automatically detect the source language if not specified.
- Export Options: (Planned) Allow users to download their translations in CSV or JSON format.
---
## Tech Stack
- Backend: Node.js with Express.js
- Database: MongoDB (Mongoose ODM)
- Translation API: translate-google npm package
- Authentication: JWT-based authentication for secure user access.
---
## Setup Instructions
Follow these steps to set up the project locally:
### Prerequisites
- Node.js (v20.10.0 or higher)
- MongoDB Atlas or Local MongoDB instance
- Git
- Vercel CLI (optional for deployment)
### Steps to Set Up Locally
1. Clone the repository:
```
git clone https://github.com/Mohamed-Elshesheny/Turjuman.git
cd Turjuman
```
2. Install dependencies:
```
npm install
```
3. Create a .env file:
```
NODE_ENV=development
DB_URL=<Your MongoDB URL>
JWT_SECRET=<Your JWT Secret (32 characters)>
JWT_COOKIE_EXPIRES_IN=10
JWT_EXPIRES_IN=90d
```
4. Start the development server:
```
npm run start:dev
```
5. Access the app at http://localhost:8001.
---
## API Documentation
Base URL: https://turjuman.vercel.app/api/v1
Authentication:
- All routes require authentication via JWT, except the /signup and /login endpoints.
Endpoints:
User Routes:
- POST /users/signup: Sign up a new user.
- POST /users/login: Log in a user.
Translation Routes:
- POST /translate: Translate and save text.
- GET /user-translations: Retrieve user's saved translations.
- GET /favorites: Retrieve user's favorite translations.
- DELETE /translations/:id: Delete a translation by ID.
---
## Roadmap
### v1.1.0 (Upcoming)
- Bulk translation support.
- Improved favorites management.
### v2.0.0 (Future)
- AI-powered contextual translations.
- Speech-to-text and text-to-speech capabilities.
---
## Deployment
The application is deployed on Vercel: [Production URL](https://turjuman.vercel.app)
### Steps to Deploy
1. Install Vercel CLI:
```
npm install -g vercel
```
2. Deploy the project:
```
vercel deploy
```
3. Add environment variables using:
```
vercel env add
```
---
## Contribution Guidelines
1. Fork the repository and create a new branch:
```
git checkout -b feature/your-feature
```
2. Make your changes and commit them:
```
git commit -m "Add your message here"
```
3. Push the branch to your fork:
```
git push origin feature/your-feature
```
4. Create a pull request and link it to an issue (if applicable).
---
## FAQ
Q: How do I add more languages?
- The translate-google library dynamically supports a wide range of languages. No additional setup
is needed.
Q: Can I contribute to the project?
- Yes! Please follow the contribution guidelines above.
Q: How do I report bugs?
- Open an issue in the GitHub repository with the tag bug.
---
Feel free to contribute, suggest features, or provide feedback to make Turjuman even better!