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
- AI-generated meal plans for Free users  
- Manually curated meal plans by verified dietitians for Premium users  

The primary goal is to provide a flexible, intuitive, and effective platform for dietary planning and healthy lifestyle support.

---

## 🚀 Implementation Plan

### 🔐 User Authentication  
- **Firebase Authentication**  
  - Email/Password  
- **Role-Based Access**  
  - **Regular Users**: Access onboarding, AI meal plans, recipes, reminders  
  - **Premium Users**: Access chat with dietitians and personalized meal plans  
  - **Dietitians**: Manage Premium users, curate plans, give feedback  

---

### 🍽 Meal Plan Management  
- **AI-Generated Plans (Free Users)**  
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
  - Meal history  
  - Preferences  
- Formats: **CSV** and **PDF**  

---

### 💬 Chat & Feedback *(Future Scope)*  
- Secure messaging between Premium Users and Dietitians  

---

### 📊 Analytics Dashboard *(Future Scope)*  
- Visual progress tracking via charts (MPAndroidChart)

---

## 🛠 Tools & Configuration Management

- **Version Control**: GitHub  
- **Communication**: Discord  
- **Documentation**: Google Docs, GitHub Wiki  
- **Database**: Firebase Firestore  
- **PDF Generation**: AndroidPdfLibrary  

---

## 🗃 Database Implementation

### Firestore Collections  
- **Users**  
  - `userId`, `email`, `role`, `subscriptionStatus`, `lastLogin`, `preferences`  
- **MealPlans**  
  - `planId`, `userId`, `type`, `goal`, `meals`, `startDate`, `endDate`, `feedback`  
- **Recipes**  
  - `recipeId`, `title`, `ingredients`, `instructions`, `nutritionInfo`, `imageURL`  
- **Notifications**  
  - `notificationId`, `userId`, `type`, `time`, `isActive`  
- **Subscriptions**  
  - `subscriptionId`, `userId`, `planType`, `startDate`, `expiryDate`  

### Firebase Suite Used  
- **Authentication**: Email/Password, Google  
- **Cloud Messaging**: Notifications  
- **Cloud Functions**: Plan generation, notifications, PDFs  
- **Storage**: Profile pics, recipes, exports  

---

## 📈 Scalability Boundaries

### ✅ In Scope  
- Role-based access  
- Real-time meal updates  
- AI + dietitian meal plans  
- Notifications and PDF export  

### ❌ Out of Scope  
- Online payments  
- Fitness device sync  
- Video/chat calls  
- Medical diagnostics  

---

## 🧾 Meeting Minutes – *27 May 2025*

### 👤 **Sanchita**  
- **Q1:** Finalized idea (diet plan app chosen)  
- **Q2:** Will give rough meal plan structure  
- **Q3:** Might need help with AI generation (currently okay)

---

### 👤 **Surekha Jaidka**  
- **Q1:** Finalized idea (diet plan app chosen)  
- **Q2:** Will share Figma survey structure (age, weight, goals, allergies)  
- **Q3:** No current blockers

---

### 👤 **Maheep**  
- **Q1:** Finalized idea (diet plan chosen over notes/library apps)  
- **Q2:** Will provide login and sign-up screens  
- **Q3:** No blockers right now

---

## 🧩 User Stories

### 🔁 Sprint 1

| User Story                                  | Person   | Weight |
|--------------------------------------------|----------|--------|
| Sign up/Login via Email or Google          | Maheep   | 3      |
| Complete onboarding survey                 | Surekha  | 3      |
| View weekly AI-generated meal plan         | Sanchita | 4      |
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
