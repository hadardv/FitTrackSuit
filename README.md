# FitTrackSuite

## Overview

The **FitTrackSuite** consists of two Android applications designed to help users manage their fitness and nutrition goals - 
tracking workouts and monitoring daily protein intake.

Both apps share a common library that manages the base activities and core Jetpack Compose UI setups,  
ensuring a consistent structural foundation while allowing for custom, premium visual experiences in each app.

---

## Applications

### Workout Tracker

Helps users stay consistent with their training.  
With a vibrant and modern interface, users can quickly log each workout session and visually track the total number of workouts they've completed.

<img width="357" height="752" alt="image" src="https://github.com/user-attachments/assets/1b8aa343-4ab5-4bd3-9ac7-d9862b55d73b" />

---

### Protein Tracker

Supports users in hitting their daily macronutrient goals.  
The app features a custom amount input and a visual circular progress indicator that tracks protein consumption towards a daily goal of 150g.

<img width="371" height="752" alt="image" src="https://github.com/user-attachments/assets/efef908b-b122-40eb-91cd-788ffb61b2b0" />

---

## Features

- **Shared Common Library**  
  - Abstract base activity powered by Jetpack Compose for both apps  
  - Shared project configurations and dependencies  
  - Scalable architecture for future fitness tools

- **Custom Premium UI per App**  
  Each application has its own stunning visual identity, leveraging dynamic gradients, glassmorphism, and bold typography.

- **Progress Tracking**  
  - **Workout Tracker**: Visual counter tracking total logged workouts  
  - **Protein Tracker**: Circular progress bar tracking protein in grams towards a 150g daily goal

- **Interactive Elements**  
  - **Workout Tracker**: Quick "Log Workout" action button  
  - **Protein Tracker**: Dynamic input field to log custom amounts of protein

---

## App Comparison

| Feature                | Workout Tracker                        | Protein Tracker                            |
|------------------------|----------------------------------------|--------------------------------------------|
| **Purpose**            | Log and count training sessions        | Track daily protein intake                 |
| **Theme Colors**       | Dark blue & teal gradients             | Deep dark with vibrant green accents       |
| **Main Action**        | Log Workout                            | Add Protein                                |
| **Progress Type**      | Total workout count                    | Grams of protein towards daily goal        |
| **Visual Indicators**  | Glassmorphic counter circle            | Circular progress bar                      |
| **Input Method**       | Single tap button                      | Text input field for custom amounts        |
| **Design Style**       | Bold, energetic, modern                | Sleek, premium, data-focused               |

---

## Usage

- **Workout Tracker:**  
  Simply tap the "Log Workout" button after you finish training to increase your workout count and see your dedication grow.

- **Protein Tracker:**  
  Enter the amount of protein (in grams) you just consumed into the text field and tap "Add Protein" to watch your progress bar fill up towards your daily goal!

---
