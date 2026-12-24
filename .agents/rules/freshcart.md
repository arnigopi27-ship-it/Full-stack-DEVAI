
# FreshCart - Project Rules

## 1. Project Overview
- Project Name: FreshCart
- Project Type: E-commerce Website
- Description: FreshCart is a fresh grocery shopping platform with an AI-powered recipe assistant.
- Users can browse groceries, add products to their cart and purchase groceries online.
- The AI Recipe Assistant helps users discover recipes using available ingredients.

## 2. Development Approach
- Work in small, manageable steps.
- Explain every change in simple language.
- Do not modify multiple files unnecessarily.
- Test each feature before moving to the next step.
- Write clean, readable and reusable code.

## 3. API Naming
- Follow REST API conventions.
- Use meaningful resource-based endpoint names.
- Use appropriate HTTP methods such as GET, POST, PUT, PATCH and DELETE.

## 4. Data Validation
- Use Zod to validate incoming data.
- Return clear validation error messages.
- Never trust unvalidated user input.

## 5. Security
- Never commit passwords, API keys or secrets.
- Store sensitive values in environment variables.
- Keep .env out of Git.
- Use .env.example to document required environment variables.

## 6. Frontend Guidelines
- Use React and Vite.
- Create reusable components.
- Build a responsive user interface.
- Maintain a consistent design throughout the application.

## 7. Backend Guidelines
- Use Node.js and Express.
- Organize backend code properly.
- Create REST APIs for grocery products, cart and orders.
- Handle errors appropriately.

## 8. AI Recipe Assistant
- Allow users to enter available ingredients.
- Generate relevant recipe suggestions.
- Display recipe names, ingredients and preparation instructions.
- Keep AI integration separate and organized.
