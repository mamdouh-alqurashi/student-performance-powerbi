# Student Academic Performance Dashboard (Power BI)

An interactive Power BI report that analyzes which factors affect students' exam scores, flags students at risk, and lets you simulate the effect of extra study hours.

**Tools:** Power BI Desktop, DAX

## Dataset

- **Source:** Kaggle, "Student Performance Factors" (author: Laing1), licensed CC0
- **Size:** 6,607 students, 20 variables
- **Target variable:** `Exam_Score`
- **Inputs include:** `Hours_Studied`, `Attendance`, `Tutoring_Sessions`, `Motivation_Level`, `Parental_Involvement`, `Access_to_Resources`, `Teacher_Quality`, `School_Type`, `Learning_Disabilities`, and others

### Data cleaning (8 steps, documented in the report)

1. Filled missing values in 6 numeric columns with the median
2. Removed exact duplicate rows
3. Standardized text casing and trimmed extra spaces
4. to 6. Replaced out-of-range values in three numeric columns with the median
7. Converted numeric columns to the correct data types
8. Checked that the records stayed consistent after removing duplicates

### Derived fields

- **Performance tier:** Struggling (below 60), Passing (60 to 79), Excellent (80 and above)
- **Study segment:** Low (10 hours or fewer per week), Medium (11 to 24), Intensive (25 or more)
- **High-risk flag:** students who study under 15 hours a week and attend under 75%

## Report pages

1. **Overview (نظرة عامة):** total students, average score, pass rate, share of struggling students, and number of high-risk students. Charts show the score distribution by performance tier, the share of each tier, average score by study segment, and how attendance relates to score with a trend line. Slicers filter by motivation level, parental involvement and learning disabilities.
2. **Performance Drivers (محركات الأداء):** a Key Influencers visual on `Exam_Score` covering attendance, study hours, motivation, parental involvement, teacher quality and tutoring sessions. Two matrices show average score by motivation and parental involvement, and by access to resources and teacher quality. Cards show the attendance gap and the study-hours gap.
3. **Decision Simulator (محاكي القرار):** a what-if slider for extra weekly study hours. Each extra hour adds about 0.78 points, based on a regression slope. It shows the current versus expected average score by number of tutoring sessions, and a table of student groups by risk level, school type and learning disabilities.
4. **About the Data (عن البيانات):** the data source, the variable map and the cleaning steps.

Navigation buttons on every page move between the four pages.

## How to open

1. Install Power BI Desktop (free, Windows).
2. Download `student-performance-dashboard.pbix` from this repository.
3. Open it in Power BI Desktop. The data is already included in the file, so no connection setup is needed.

## ملخص بالعربي

تقرير Power BI تفاعلي يحلل العوامل المؤثرة على درجات اختبار الطلاب، باستخدام بيانات Student Performance Factors من Kaggle (6,607 طالب و20 متغير). التقرير فيه أربع صفحات: نظرة عامة على الأداء ونسب النجاح والتعثر، ومحركات الأداء لتحديد أكثر العوامل تأثيراً، ومحاكي قرار يوضح أثر زيادة ساعات الدراسة على الدرجة المتوقعة، وصفحة عن البيانات وخطوات تنظيفها. الأدوات: Power BI وDAX.
