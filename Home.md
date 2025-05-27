
# Project Proposal - CSTP 2205

## Project Title
**Smart Diet – Personalized Diet Plan App**

---

## Project Scope

### Overview
Smart Diet is a mobile application designed to assist users in achieving their health goals through personalized meal planning. It caters to two types of users: Regular Users (Free and Premium) and Dietitians. The app uses AI for auto-generated meal plans and provides personalized, manually curated meal plans via verified dietitians for Premium users. The primary goal is to offer a flexible, user-friendly platform that helps individuals stay on track with their dietary goals, encourages healthy eating habits, and ensures easy communication between users and dietitians.

---

## Implementation Plan

### User Authentication
- **Firebase Authentication:**
  - Secure user login via Email/Password or Google Sign-In.
  - Separate authentication flow for Dietitians (verified access).

- **Role-Based Access:**
  - Regular Users: Access onboarding, meal plans, reminders, and recipes.
  - Premium Users: Unlock chat and personalized dietitian plans.
  - Dietitians: View/manage Premium users, curate meal plans, provide feedback.

### Meal Plan Management
- **AI-Generated Plans (Free Users):**
  - Automatically create weekly meal plans based on user input (goals, preferences, allergies).
  - Uses a predefined logic or Nutrition API with goal-based filters.

- **Dietitian-Curated Plans (Premium Users):**
  - Manual plan entry via Dietitian dashboard.
  - Allows editing, goal tracking, and dietary feedback.

### Recipe Integration
- Recipes fetched from Nutrition APIs.
- Users can search by diet type, cooking time, and ingredients.
- Each recipe includes nutritional breakdown and an “Add to Meal Plan” button.

### Reminders & Notifications
- Push Notifications via Firebase Cloud Messaging for:
  - Mealtimes (Breakfast, Lunch, Dinner, Snacks)
  - Water Intake
  - Activity Check-Ins
- Customizable reminder settings available in the user profile.

### PDF Generation and Data Export
- Users can export health data, meal history, and preferences.
- Export options: CSV and PDF formats.
- PDF generation handled by AndroidPdfLibrary or compatible PDF utility.

### Chat & Feedback (Future Scope)
- Secure messaging between Premium Users and assigned Dietitians.
- Firebase Firestore with message sub-collections and push notification triggers.

### Analytics Dashboard (Future Scope)
- Show user progress over time via graphs (MPAndroidChart).
- Metrics: Calories consumed, weight progress, plan adherence.

---

## Tools & Configuration Management

- **Version Control:**  
  GitHub for code management, version tracking, and team collaboration.

- **Communication & Documentation:**  
  Discord for team communication and coordination.  
  Google Docs and GitHub Wiki for documentation, meeting notes, and user story logs.

- **Firebase Firestore:**  
  Cloud-based NoSQL database used for storing user profiles, meal plans, preferences, and recipe data.

- **AndroidPdfLibrary:**  
  Used for generating personalized PDF health reports and data exports (for Premium users).

---

## Database Implementation

The system utilizes Firebase for secure, real-time data management and app logic:

### Collections:
- **Users:**  
  userId, email, role (User/Dietitian), subscriptionStatus, lastLogin, preferences

- **MealPlans:**  
  planId, userId, type (AI/Dietitian), goal, meals, startDate, endDate, feedback

- **Recipes:**  
  recipeId, title, ingredients, instructions, nutritionInfo, imageURL (linked to Firebase Storage)

- **Notifications:**  
  notificationId, userId, type (Meal/Water/Activity), time, isActive

- **Subscriptions:**  
  subscriptionId, userId, planType, startDate, expiryDate

### Firebase Suite:
- **Authentication:**  
  Secure login system using Firebase Authentication with email/password and Google Sign-In support.

- **Cloud Messaging:**  
  For push notifications regarding meals, water intake, and activity reminders.

- **Cloud Functions:**  
  Server-side logic for handling plan generation, notifications, and PDF creation.

- **Firebase Storage:**  
  Stores user-uploaded profile pictures, custom recipes, and diet plan exports (PDFs).

---

## Scalability Boundaries

**In Scope:**
- Real-time meal plan updates.
- Role-based access (Users and Dietitians)
- AI and dietitian meal planning
- Basic notifications and PDF exports

**Out of Scope:**
- Online payments and subscriptions
- Fitness device integration
- Chat and video calls
- Medical diagnostics and reports

---

## Meeting Minutes – 27 May 2025

### Sanchita
- **Q1:** What have I contributed since the last time we met?  
  **A1:**

- **Q2:** What will I contribute before the next meeting?  
  **A2:**

- **Q3:** What am I stuck with that the team can help me with?  
  **A3:**

### Surekha Jaidka
- **Q1:** What have I contributed since the last meeting?  
  **A1:**

- **Q2:** What will I contribute before the next meeting?  
  **A2:**

- **Q3:** What am I stuck with that the team can help me with?  
  **A3:**

### Maheep
- **Q1:** What have I contributed since the last meeting?  
  **A1:**

- **Q2:** What will I contribute before the next meeting?  
  **A2:**

- **Q3:** What am I stuck with that the team can help me with?  
  **A3:**

---

## User Stories

| Sprint   | User Story                                                                      | Person Responsible | Weight |
|----------|----------------------------------------------------------------------------------|--------------------|--------|
| Sprint 1 | Sign up/Login – A user can register or sign in using Google or email.           | Maheep             | 3      |
| Sprint 1 | Complete Onboarding – A user fills out a survey to personalize meal plans.      | Surekha            | 3      |
| Sprint 1 | View AI Meal Plan – A user receives a weekly AI-generated meal plan.            | Sanchita           | 4      |
|          | **Total Weight (Sprint 1)**                                                     |                    | **10** |

| Sprint 2 | User Story                                                                      | Person Responsible | Weight |
|----------|----------------------------------------------------------------------------------|--------------------|--------|
| Sprint 2 | Upgrade to Premium – A user can connect with a dietitian.                       | Surekha            | 4      |
| Sprint 2 | Dietitian Meal Plan – Dietitian assigns personalized meal plans.                | Sanchita           | 3      |
| Sprint 2 | Notification System – User gets reminders for meals, water, and activity.       | Maheep             | 3      |
|          | **Total Weight (Sprint 2)**                                                     |                    | **10** |

| Sprint 3 | User Story                                                                      | Person Responsible | Weight |
|----------|----------------------------------------------------------------------------------|--------------------|--------|
| Sprint 3 | Recipe Browsing – User can search recipes by filters.                           | Sanchita           | 3      |
| Sprint 3 | PDF Export – User can export meal plans and health info.                        | Maheep             | 4      |
| Sprint 3 | Edit Preferences – User can update profile and diet settings.                   | Surekha            | 3      |
|          | **Total Weight (Sprint 3)**                                                     |                    | **10** |

