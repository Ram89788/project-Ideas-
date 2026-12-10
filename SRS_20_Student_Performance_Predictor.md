# Software Requirements Specification (SRS)
## Project 20: Student Performance Predictor Dashboard

### 1. Project Description
An analytics-heavy dashboard designed for school administrators and guidance counselors. It aggregates historical grades, attendance records, and demographic data to predict future student performance. It utilizes a combination of statistical models to flag students who are likely to drop out or fail a major exam, allowing for proactive intervention.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Extensive use of Recharts/Chart.js, DataGrids).
- **Backend:** Java Spring Boot (Data aggregation, Scheduled tasks, Prediction algorithms).
- **Scope:** Heavy data processing, complex mathematical algorithms, and high-level administrative reporting.

### 3. Functionalities (Minimum 25)

#### Data Aggregation & Algorithms (Backend)
1. **Bulk Data Import:** API endpoints to accept massive CSV uploads of past student data (grades, attendance, disciplinary records).
2. **Data Cleansing Service:** Java logic to handle missing data points (e.g., replacing a null previous test score with the class average) before running predictions.
3. **Linear Regression Algorithm:** Implement basic statistical modeling in Java to project a student's final grade based on the trend of their first 3 assignments.
4. **Risk Threshold Configuration:** Admins can define what constitutes "High Risk" (e.g., Predicted Grade < 60% AND Attendance < 85%).
5. **Nightly Recalculation:** A Spring `@Scheduled` job that recalculates predictions for all 5,000+ students at 2:00 AM to avoid locking the database during school hours.

#### Admin Dashboard (React + MaterialUI)
6. **The "Watchlist":** The primary landing page showing a MaterialUI DataGrid of the top 50 students with the highest "Risk of Failure" scores.
7. **School-Wide Health Metrics:** High-level gauge charts showing the overall predicted pass rate for the upcoming state exams.
8. **Cohort Filtering:** Filter the dashboard by Grade Level, Specific Teacher, or Specific Subject.
9. **Trend Line Charts:** Visual graphs comparing the school's historical performance in past years to the AI's predicted performance for this year.
10. **Export Reports:** Generate a detailed Excel spreadsheet of the Watchlist for the counseling department.

#### Individual Student Profiling
11. **Student Deep-Dive View:** Clicking a student opens a detailed profile showing all historical data points that influenced their prediction score.
12. **Impact Factors List:** A UI component explaining *why* a student is at risk (e.g., "Factor 1: 5 Consecutive Absences. Factor 2: Failed Midterm").
13. **Intervention Logging:** A form for counselors to log actions taken (e.g., "Met with parents on Oct 12").
14. **"Post-Intervention" Tracking:** A specific graph that tracks if the student's actual trajectory improved after a logged intervention.

#### Alerts & Communication
15. **Automated Counselor Alerts:** Send an internal email to a specific counselor when a student assigned to them drops into the "High Risk" tier.
16. **Parent Nudge System:** Generate a boilerplate email draft for the counselor to send to the parents of at-risk students.
17. **Milestone Celebrations:** Flag students who were previously "High Risk" but have successfully improved to "Safe," prompting the counselor to congratulate them.

#### System Security & Architecture
18. **Strict Role-Based Access:** Spring Security ensuring teachers can only see data for students currently enrolled in their specific classes, while Admins see everyone.
19. **Anonymization Mode:** A toggle that hides student names and photos, displaying only ID numbers, useful when presenting dashboard data during staff meetings.
20. **Audit Logging:** Comprehensive tracking of who viewed which student's sensitive academic profile.
21. **Database Read Replicas:** (Architecture configuration) Route the heavy analytical queries to a read-replica database so standard CRUD operations aren't slowed down.
22. **CORS Policy:** Strict cross-origin resource sharing rules to prevent data leakage.
23. **Session Timeout:** Automatically log users out after 15 minutes of inactivity to protect FERPA-regulated data.

#### Advanced Features
24. **Scenario Simulator:** A tool allowing admins to see how changing a policy (e.g., "What if we mandate tutoring for anyone under 75%?") affects the overall predicted pass rate.
25. **Historical Accuracy Checker:** An endpoint that compares last year's *predictions* against last year's *actual final grades* to output a system accuracy percentage.
