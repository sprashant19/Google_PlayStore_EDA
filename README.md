📌 Project Overview

Mobile apps influence almost every part of our lives, and with over 2.56 million apps on the Google Play Store, understanding what drives app popularity is valuable for businesses, developers, and analysts.

This project performs Exploratory Data Analysis (EDA) and Feature Engineering on the Google Play Store dataset to uncover:

The most popular app categories

The apps with the highest number of installs

The largest-sized apps

Rating behavior and distribution

Pricing, content rating, and genre patterns

The dataset is publicly available and contains 20 columns and 10,841 rows of app-level information.

📂 Dataset Information

The dataset includes (but is not limited to) the following features:

Column	Description

App	Name of the application

Category	App category (Education, Art & Design etc.)

Rating	User rating (1–5)

Reviews	Number of user reviews

Size	App size (in MB, kB, or variable)

Installs	Number of installs (with symbols like + or ,)

Type	Free or Paid

Price	Price of the app

Content Rating	Age group rating

Genres	App genre

Last Updated	Last update date

Current Ver	Current version

Android Ver	Minimum Android version required

🛠 Data Cleaning Steps

Major issues identified:

Missing values in Rating, Type, Content Rating, Android Ver

Incorrect review value – “3.0M” (string)

Size column had values like “19M”, “3.5M”, “201k”, and “Varies with device”

Installs and Price contained symbols (+, $, comma)

Visualization

<img width="1810" height="788" alt="image" src="https://github.com/user-attachments/assets/547e4b8d-d9d5-4406-9f38-171216c2746f" />

<img width="1767" height="375" alt="image" src="https://github.com/user-attachments/assets/9057b3a1-c3cf-4d2f-a216-d2ac12f5fcaa" />

<img width="1752" height="930" alt="image" src="https://github.com/user-attachments/assets/3c960798-5bf1-496e-b810-bb0dbf65bb61" />

<img width="505" height="375" alt="image" src="https://github.com/user-attachments/assets/099ab53a-6758-48d8-a60b-94627a696b6d" />

  <img width="1769" height="840" alt="image" src="https://github.com/user-attachments/assets/c5a58fb2-8097-4b9c-92bf-4e9b6ba6b469" />

  <img width="1422" height="869" alt="image" src="https://github.com/user-attachments/assets/5330b995-46bc-4c8c-9e4a-f14f68ee874e" />





