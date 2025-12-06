Student Subscription Churn Analysis & Retention Strategy
📌 Project Overview

This project focuses on analyzing student engagement and subscription behavior to understand the key factors responsible for student subscription cancellations (churn). Using data analysis and statistical techniques, we identify major churn drivers and design a churn risk scoring model to help predict and reduce student drop-offs.

The goal of this project is to help an online education platform:

Detect at-risk students early

Improve student engagement

Reduce revenue loss

Improve retention strategies

📂 Dataset Description

The dataset contains behavioral and subscription-related data of students enrolled in multiple courses.

Key Features:

student_id – Unique student identifier

course_id – Course enrolled

watch_time (hrs) – Time spent watching lectures

mock_tests_taken – Total mock tests attempted

feedback_rating – Student feedback score (1–5)

subscription_plan – Pro / Plus

emi_plan – Payment through EMI (Yes / No)

teacher_interaction_count – Number of teacher interactions

subscription_status – Active / Canceled

🛠 Tools & Technologies Used

Python

Pandas – Data handling

NumPy – Numerical operations

Matplotlib & Seaborn – Data visualization

SciPy – Statistical testing

Jupyter Notebook – Project execution and presentation

📈 Key Analysis Performed

Exploratory Data Analysis (EDA)

Churn behavior comparison (Active vs Canceled students)

Correlation analysis between engagement metrics and churn

Hypothesis testing using t-test

Standard deviation & variance analysis

EMI vs churn behavior study

Subscription plan behavior analysis

🧠 Churn Risk Scoring Model

A rule-based churn risk score was designed using the following behavioral triggers:

Low watch time

Low mock test participation

Poor feedback rating

Low teacher interaction

EMI-based payment

Each factor contributes to the overall churn probability score, helping in identifying high-risk students.

✅ Key Business Insights

Students with low watch time show significantly higher cancellation rates

EMI users demonstrate higher financial churn pressure

Teacher interaction plays a strong role in retention

Students with poor feedback ratings are highly likely to cancel

Low participation in mock tests reflects disengagement

🧾 Business Recommendations

Introduce early warning systems for low-engagement students

Improve mentor-teacher interaction programs

Provide mock-test incentives and gamification

Offer flexible EMI options and financial counseling

Actively monitor students with low feedback ratings

⚠ Project Limitations

The dataset is small and manually generated

The churn model is rule-based (not machine learning)

No demographic or personal background features used

Real-time student activity not included

🔮 Future Scope

Build ML-based churn prediction models

Add real-time behavioral tracking

Deploy churn dashboard for business teams

Integrate student profile & learning history

Perform A/B testing on retention strategies

Project Structure
Churn_Analysis_Project/
│
├── churn_analysis.ipynb
├── dataset.csv
├── README.md

🏁 Final Conclusion

This project demonstrates how data-driven analytics can be used to understand student behavior, predict churn risk, and design effective business strategies for improving student retention and revenue sustainability.