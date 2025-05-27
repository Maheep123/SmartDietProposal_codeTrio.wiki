# 📱 Project Proposal - CSTP 2205

## 📝 Project Title  
**Smart Diet – Personalized Diet Plan App**

---

## 📌 Project Scope

### 🔍 Overview  
Smart Diet is a mobile application aimed at helping users achieve their health goals through personalized meal planning. It supports two main user types:  
- **Regular Users** (Free and Premium)  
- **Dietitians**

The app offers:
- meal plans for Free users  
- Manually curated meal plans by verified dietitians for Premium users  

The primary goal is to provide a flexible, intuitive, and effective platform for dietary planning and healthy lifestyle support.

---

## 🚀 Implementation Plan

### 🔐 User Authentication  
- **Firebase Authentication**  
  - Email/Password  
- **Role-Based Access**  
  - **Regular Users**: Access onboarding,  meal plans, recipes, reminders  
  - **Premium Users**: Access chat with dietitians and personalized meal plans  
  - **Dietitians**: Manage Premium users, curate plans, give feedback  

---

### 🍽 Meal Plan Management  
- **Generated Meal Plans (Free Users)**  
  - Based on goals, preferences, allergies using predefined logic or Nutrition API  
- **Dietitian-Curated Plans (Premium Users)**  
  - Created via dietitian dashboard with editing, tracking, and feedback features  

---

### 🥘 Recipe Integration  
- Fetched via Nutrition APIs  
- Search by diet type, time, and ingredients  
- Nutritional info + “Add to Meal Plan” button  

---

### 🔔 Reminders & Notifications  
- Push notifications using Firebase Cloud Messaging  
  - Meal reminders (Breakfast, Lunch, Dinner, Snacks)  

---

### 📤 PDF Generation and Data Export  
- Users can export:  
  - Health data  
- Formats: **PDF**  

---

### 💬 Chat & Feedback *(Future Scope)*  
- Secure messaging between Premium Users and Dietitians  

---

### 📊 Analytics Dashboard *(Future Scope)*  
- Visual progress tracking via charts 

---

## 🛠 Tools & Configuration Management

- **Version Control**: GitHub  
- **Communication**: Discord  
- **Documentation**: GitHub Wiki  
- **Database**: Firebase Firestore   

---

## 🗃 Database Implementation

### Firestore Collections  
- **Users**  
  - `userId`, `email`, `role`, `subscriptionStatus`, `lastLogin`, `preferences`  
- **MealPlans**  
  - `planId`, `userId`, `type`, `goal`, `meals`, `startDate`, `endDate`, `feedback`  
- **Recipes**  
  - `recipeId`, `title`, `ingredients`, `instructions`, `nutritionInfo`, `imageURL`  

### Firebase Suite Used  
- **Authentication**: Email/Password
- **Cloud Messaging**: Notifications  
- **Cloud Functions**: Plan generation, notifications, PDFs  
- **Storage**: Recipes, exports  

---

## 📈 Scalability Boundaries

### ✅ In Scope  
- Role-based access  
- Real-time meal updates  
- dietitian meal plans  
- Notifications and PDF export  

## 🧾 Meeting Minutes – *27 May 2025*

## 🧾 Meeting Minutes – 27 May 2025

### 👤 Sanchita

- **Q1: What have I contributed since the last time we met?**  
  A1: Finalized the project idea (considered diet plan, notes app, and library app — chose diet plan).

- **Q2: What will I contribute before the next meeting?**  
  A2: Provide a rough structure of the meal plan.

- **Q3: What am I stuck with that the team can help me with?**  
  A3: Need to explore generation diet plans. So far, everything is going well.

---

### 👤 Surekha Jaidka

- **Q1: What have I contributed since the last meeting?**  
  A1: Finalized the project idea (considered diet plan, notes app, and library app — chose diet plan).

- **Q2: What will I contribute before the next meeting?**  
  A2: Share a Figma structure where the user fills out a survey (age, weight, goals, allergies) to personalize their meal plans.

- **Q3: What am I stuck with that the team can help me with?**  
  A3: No blockers at the moment — everything is going smoothly.

---

### 👤 Maheep

- **Q1: What have I contributed since the last meeting?**  
  A1: Finalized the project idea (considered diet plan, notes app, and library app — initially leaned towards library app).

- **Q2: What will I contribute before the next meeting?**  
  A2: I will design and implement the login and sign-up pages.

- **Q3: What am I stuck with that the team can help me with?**  
  A3: Everything is going fine so far. Confident in building the login and sign-up features.

---

## 🧩 User Stories

### 🔁 Sprint 1

| User Story                                  | Person   | Weight |
|--------------------------------------------|----------|--------|
| Sign up/Login via Email or Google          | Maheep   | 3      |
| Complete onboarding survey                 | Surekha  | 3      |
| View weekly generated meal plan            | Sanchita | 4      |
| **Total**                                  |          | **10** |

---

### 🔁 Sprint 2

| User Story                                         | Person   | Weight |
|---------------------------------------------------|----------|--------|
| Upgrade to Premium and connect with dietitian     | Surekha  | 4      |
| Dietitian assigns custom meal plans               | Sanchita | 3      |
| User receives meal/water/activity reminders       | Maheep   | 3      |
| **Total**                                         |          | **10** |

---

### 🔁 Sprint 3

| User Story                                          | Person   | Weight |
|----------------------------------------------------|----------|--------|
| Browse recipes by filters                          | Sanchita | 3      |
| Export plans/data as PDF                           | Maheep   | 4      |
| Edit profile and dietary preferences               | Surekha  | 3      |
| **Total**                                          |          | **10** |
