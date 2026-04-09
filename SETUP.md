# Setup and Installation Guide for EHA-Hub-Portal

This guide provides step-by-step instructions for setting up a development environment for the EHA-Hub-Portal application, installing dependencies, and running the application locally.

## Prerequisites

Before you begin, ensure you have the following software installed:
- [Node.js](https://nodejs.org/) (version 14 or higher)
- [npm](https://www.npmjs.com/) (Node Package Manager, usually installed with Node.js)
- [Git](https://git-scm.com/)  

## Step 1: Clone the Repository

Open your terminal and run the following command to clone the EHA-Hub-Portal repository:
```bash
git clone https://github.com/daysofthespirit-afk/EHA-Hub-Portal.git
```

Navigate into the cloned repository:
```bash
cd EHA-Hub-Portal
```

## Step 2: Install Dependencies

Once inside the project directory, install the necessary dependencies using npm:
```bash
npm install
```

This command will read the `package.json` file in the project and install all required packages.

## Step 3: Configure Environment Variables

Create a `.env` file in the root of the project directory. You can create this file by copying the example file:
```bash
cp .env.example .env
```

Open the `.env` file and set the necessary environment variables. Ensure to replace the placeholder values with your actual configuration.

## Step 4: Run the Application Locally

To start the application in development mode, use the following command:
```bash
npm start
```

The application will start and should be accessible at `http://localhost:3000`. You may adjust the port in your `.env` file if needed.

## Step 5: Accessing the Application

Open your web browser and navigate to `http://localhost:3000` to see the application in action. You can begin developing and testing features from here.

## Additional Information

- Be sure to check the `README.md` file for any additional setup instructions or notes specific to the project.
- For development purposes, consider using tools like [nodemon](https://nodemon.io/) for automatic server restarts on changes.

---

This guide aims to facilitate a smooth setup process for your development environment. Happy coding!