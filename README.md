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
