# Rwanda Polytechnic Multi-Campus Education Data Preprocessing Pipeline

## Project Overview
**Duration:** 1 week  
**Team Size:** 3 students  
**Presentation Date:** February 16, 2026  
**Total Marks:** 100

## Project Structure
```
rp_project/
├── raw_data/                          # Raw CSV files from 3 campuses
│   ├── huye_students.csv
│   ├── huye_courses.csv
│   ├── huye_assessments.csv
│   ├── kigali_students.csv
│   ├── kigali_courses.csv
│   ├── kigali_assessments.csv
│   ├── musanze_students.csv
│   ├── musanze_courses.csv
│   └── musanze_assessments.csv
│
├── notebooks/                         # Jupyter notebooks for each phase
│   ├── 01_load_and_profile.ipynb     # ✓ COMPLETED
│   ├── 02_cleaning_pipeline.ipynb     # Phase 2 - 30 marks
│   ├── 03_transformation.ipynb        # Phase 3 - 15 marks
│   ├── 04_integration.ipynb           # Phase 4 - 20 marks
│   ├── 05_reduction.ipynb             # Phase 5 - 10 marks
│   └── 06_feature_engineering.ipynb   # Phase 6 - 10 marks
│
├── outputs/                           # Cleaned datasets
│   ├── silver_transformed.csv
│   ├── gold_integrated.csv
│   ├── gold_reduced.csv
│   └── gold_features.csv
│
├── report/                            # Final report (4-6 pages)
│   └── Final_Report.pdf
│
└── presentation/                      # Presentation (8-10 slides)
    └── Final_Presentation.pptx
```

---

## Phase 1: Data Collection & Loading ✓ COMPLETED (10 marks)

### What We Created:
1. **3 Campus Datasets** (IPRC Huye, IPRC Kigali, IPRC Musanze)
2. **9 CSV Files Total** (3 per campus: Students, Courses, Assessments)
3. **Intentional Data Quality Issues:**
   - Missing values: 15+ instances
   - Duplicate records: 3 instances
   - Outliers: 5 instances (marks < 0, marks > 100)
   - Inconsistent formats: 25+ instances
   - Noisy data: 10+ instances

### Campus Details:
| Campus | Students | Courses | Assessments |
|--------|----------|---------|-------------|
| IPRC Huye | 16 | 20 | 25 |
| IPRC Kigali | 15 | 18 | 20 |
| IPRC Musanze | 14 | 16 | 18 |
| **TOTAL** | **45** | **54** | **63** |

### Data Quality Issues Summary:
- **Missing Values:** 30 total across all datasets
- **Duplicates:** 3 student IDs
- **Outliers:** 5 invalid marks
- **Format Issues:** ~25 inconsistencies

---

## Phase 2: Data Cleaning Pipeline (30 marks)

### Tasks:

#### 1. Missing Data Handling (8 marks)
**Strategy:**
- **Critical fields (Student_ID, Course_Code):** DROP rows
- **Names:** Fill with "UNKNOWN" + Student_ID
- **Gender:** Impute with mode
- **Phone/Email:** Leave as missing (not critical for analysis)
- **Marks:** Impute with median by course
- **Dates:** Fill with mode or use assessment period rules

**Code Pattern:**
```python
# Drop rows with missing critical identifiers
df_clean = df.dropna(subset=['Student_ID', 'Course_Code'])

# Impute missing marks with course median
for course in df_clean['Course_Code'].unique():
    mask = df_clean['Course_Code'] == course
    median_mark = df_clean.loc[mask, 'Mark'].median()
    df_clean.loc[mask, 'Mark'] = df_clean.loc[mask, 'Mark'].fillna(median_mark)

# Fill missing gender with mode
df_clean['Gender'].fillna(df_clean['Gender'].mode()[0], inplace=True)
```

#### 2. Duplicate Removal (7 marks)
**Strategy:**
- **Student duplicates:** Keep first occurrence
- **Assessment duplicates:** Keep record with latest upload date
- **Course enrollment duplicates:** Remove exact duplicates

**Code Pattern:**
```python
# Remove duplicate students
df_students_clean = df_students.drop_duplicates(subset=['Student_ID'], keep='first')

# Remove duplicate assessments (keep latest)
df_assessments_clean = df_assessments.sort_values('Upload_Date', ascending=False)
df_assessments_clean = df_assessments_clean.drop_duplicates(
    subset=['Student_ID', 'Course_Code', 'Assessment_Type', 'Academic_Year', 'Semester'], 
    keep='first'
)
```

#### 3. Outlier Treatment (8 marks)
**Detection Methods:**
- **IQR Method** for marks distribution
- **Domain Knowledge:** Marks must be 0-100

**Treatment Strategy:**
- Mark < 0 → Set to NaN, then impute
- Mark > 100 → Set to NaN, then impute
- Mark = 0 (if suspicious) → Investigate and possibly impute

**Code Pattern:**
```python
# Detect outliers using domain rules
df_clean.loc[df_clean['Mark'] < 0, 'Mark'] = np.nan
df_clean.loc[df_clean['Mark'] > 100, 'Mark'] = np.nan

# Impute outliers with course median
for course in df_clean['Course_Code'].unique():
    mask = df_clean['Course_Code'] == course
    median_mark = df_clean.loc[mask, 'Mark'].median()
    df_clean.loc[mask, 'Mark'] = df_clean.loc[mask, 'Mark'].fillna(median_mark)
```

#### 4. Format Standardization (5 marks)
**Text Standardization:**
- Names → Title Case
- Gender → M/F only
- Program names → Title Case
- Course codes → Uppercase, standardized format
- Campus names → Title Case

**Date Standardization:**
- Convert all dates to YYYY-MM-DD format

**Semester Standardization:**
- Convert all to "Semester 1" or "Semester 2"

**Code Pattern:**
```python
# Standardize text fields
df_clean['First_Name'] = df_clean['First_Name'].str.strip().str.title()
df_clean['Last_Name'] = df_clean['Last_Name'].str.strip().str.title()
df_clean['Program'] = df_clean['Program'].str.strip().str.title()
df_clean['Campus_Name'] = df_clean['Campus_Name'].str.strip().str.title()

# Standardize gender
df_clean['Gender'] = df_clean['Gender'].str.upper().map({'M': 'M', 'MALE': 'M', 'F': 'F', 'FEMALE': 'F'})

# Standardize course codes
df_clean['Course_Code'] = df_clean['Course_Code'].str.replace('-', '').str.upper()

# Standardize dates
df_clean['DOB'] = pd.to_datetime(df_clean['DOB'], errors='coerce')
df_clean['Assessment_Date'] = pd.to_datetime(df_clean['Assessment_Date'], errors='coerce')

# Standardize semester
semester_map = {'S1': 'Semester 1', 'SEM 1': 'Semester 1', 'SEM1': 'Semester 1'}
df_clean['Semester'] = df_clean['Semester'].replace(semester_map)
```

#### 5. Noisy Data Cleaning (2 marks)
**Validation Rules:**
- Remove special characters from names
- Validate phone numbers (10 digits, starts with 078/079/072/073)
- Validate email format
- Trim whitespace

**Code Pattern:**
```python
import re

# Remove extra spaces
df_clean['First_Name'] = df_clean['First_Name'].str.replace(r'\s+', ' ', regex=True).str.strip()

# Validate phone numbers
def validate_phone(phone):
    if pd.isna(phone):
        return phone
    phone = str(phone).replace(' ', '')
    if re.match(r'^07[2378]\d{7}$', phone):
        return phone
    return np.nan

df_clean['Phone'] = df_clean['Phone'].apply(validate_phone)

# Validate mark range
df_clean.loc[(df_clean['Mark'] < 0) | (df_clean['Mark'] > 100), 'Mark'] = np.nan
```

---

## Phase 3: Data Transformation (15 marks)

### Tasks:

#### 1. Scaling/Standardization (5 marks)
```python
from sklearn.preprocessing import StandardScaler

# Standardize attendance rate
scaler = StandardScaler()
df['Attendance_Rate_Scaled'] = scaler.fit_transform(df[['Attendance_Rate']])
```

#### 2. Encoding (5 marks)
```python
# One-hot encode categorical variables
df_encoded = pd.get_dummies(df, columns=['Campus_Name', 'Program', 'Assessment_Type'], prefix=['Campus', 'Prog', 'Assess'])
```

#### 3. Binning (5 marks)
```python
# Bin marks into performance bands
def mark_to_grade(mark):
    if pd.isna(mark) or mark < 50:
        return 'Fail'
    elif mark < 60:
        return 'Pass'
    elif mark < 70:
        return 'Credit'
    else:
        return 'Distinction'

df['Grade_Band'] = df['Mark'].apply(mark_to_grade)
```

---

## Phase 4: Data Integration (20 marks)

### Merging Strategy:
```python
# Merge students with courses
df_student_courses = pd.merge(
    df_students_clean,
    df_courses_clean,
    on=['Student_ID', 'Academic_Year', 'Semester'],
    how='inner'
)

# Merge with assessments
df_integrated = pd.merge(
    df_student_courses,
    df_assessments_clean,
    on=['Student_ID', 'Course_Code', 'Academic_Year', 'Semester'],
    how='left'
)
```

### Conflict Resolution:
- **Name spelling differences:** Use first occurrence, log conflicts
- **Course code mismatches:** Standardize before merging

---

## Phase 5: Data Reduction (10 marks)

### Remove Irrelevant Columns:
```python
# Drop columns not needed for analysis
columns_to_drop = ['Source_Campus_File', 'Upload_Date', 'Email']
df_reduced = df_integrated.drop(columns=columns_to_drop)

# Drop high missing columns (>50% missing)
missing_pct = df_reduced.isnull().sum() / len(df_reduced)
cols_to_drop = missing_pct[missing_pct > 0.5].index
df_reduced = df_reduced.drop(columns=cols_to_drop)
```

---

## Phase 6: Feature Engineering (10 marks)

### Required Features (8 minimum):

#### A) Date-Time Features (3):
```python
df['Assessment_Month'] = df['Assessment_Date'].dt.month
df['Assessment_Weekday'] = df['Assessment_Date'].dt.day_name()
df['Is_Weekend_Assessment'] = df['Assessment_Date'].dt.dayofweek >= 5
```

#### B) Student Performance Features (5):
```python
# Aggregate by student
student_stats = df.groupby('Student_ID').agg({
    'Course_Code': 'count',           # student_course_count
    'Mark': ['mean', 'max'],          # student_avg_mark, student_max_mark
    'Credits': 'sum'                  # student_total_credits_earned
}).reset_index()

student_stats.columns = ['Student_ID', 'student_course_count', 'student_avg_mark', 
                         'student_max_mark', 'student_total_credits_earned']

# Count failures
df['is_fail'] = df['Mark'] < 50
student_fails = df.groupby('Student_ID')['is_fail'].sum().reset_index()
student_fails.columns = ['Student_ID', 'student_fail_count']
```

#### C) Risk Flags (2):
```python
# At-risk flag
student_stats['is_at_risk'] = (
    (student_stats['student_avg_mark'] < 60) | 
    (student_fails['student_fail_count'] >= 2)
)

# Low attendance flag
df['low_attendance_flag'] = df['Attendance_Rate'] < 75
```

---

## Marking Breakdown (100 marks)

| Phase | Task | Marks |
|-------|------|-------|
| Phase 1 | Data creation (3 campuses) + realism | 10 |
| Phase 2 | Missing data | 8 |
| | Duplicates | 7 |
| | Outliers | 8 |
| | Format standardization | 5 |
| | Noisy data cleaning | 2 |
| **Phase 2 Subtotal** | | **30** |
| Phase 3 | Scaling/standardization | 5 |
| | Encoding | 5 |
| | Binning | 5 |
| **Phase 3 Subtotal** | | **15** |
| Phase 4 | Integration correctness | 15 |
| | Conflict resolution | 5 |
| **Phase 4 Subtotal** | | **20** |
| Phase 5 | Reduction + justification | 10 |
| Phase 6 | Feature engineering (8+ features) | 10 |
| Final | Report (4-6 pages) | 3 |
| | Presentation (8-10 slides) | 2 |
| **TOTAL** | | **100** |

---

## Expected Outputs

### 1. Datasets:
- `gold_integrated.csv` - Cleaned and merged dataset
- `gold_features.csv` - Final dataset with engineered features

### 2. Code:
- 6 Jupyter notebooks (one per phase)
- Well-commented and organized

### 3. Report (4-6 pages):
- Issues found + evidence (tables, charts)
- Cleaning justification
- Integration keys + conflict handling
- Feature engineering list with descriptions
- Conclusion and insights

### 4. Presentation (8-10 slides):
- Workflow diagram
- Before vs after metrics
- Final dataset preview
- 2 key insights from cleaned data

---

## Key Insights to Present

### Insight 1: Performance by Campus
```python
# Calculate average marks by campus
campus_performance = df_final.groupby('Campus_Name')['Mark'].agg(['mean', 'std', 'count'])
```

### Insight 2: At-Risk Students
```python
# Identify at-risk students
at_risk = df_final[df_final['is_at_risk'] == True]
print(f"At-risk students: {len(at_risk)} ({len(at_risk)/len(df_final)*100:.1f}%)")
```

---

## Success Criteria

✓ All 9 raw CSV files created with realistic Rwanda Polytechnic data

✓ Data quality issues intentionally introduced and documented

✓ Complete cleaning pipeline removes/fixes all issues

✓ Successfully merged data from 3 campuses

✓ 8+ meaningful features engineered

✓ Final dataset ready for ML (dropout prediction, performance analysis)

✓ Professional report and presentation

---

## Tips for Success

1. **Document Everything:** Comment your code, explain your decisions
2. **Justify Choices:** Explain why you chose specific imputation/treatment methods
3. **Visualize:** Create charts showing before/after improvements
4. **Realistic Data:** Use actual Rwanda Polytechnic programs, realistic names
5. **Team Coordination:** Divide work but ensure consistency
6. **Test Integration:** Ensure merged dataset has no mismatched keys
7. **Quality Checks:** Validate final dataset has no errors

---

## Common Pitfalls to Avoid

❌ Not justifying cleaning decisions

❌ Losing too many records during cleaning

❌ Inconsistent column names across campuses

❌ Not handling edge cases (e.g., students with no assessments)

❌ Poor documentation

❌ Missing the feature engineering requirements (need 8+)

❌ Weak presentation (must show 2 clear insights)

---

## Contact & Resources

- **Instructor:** [Your Instructor Name]
- **Submission:** [Submission Platform]
- **Questions:** [Office Hours / Email]

**Good Luck! 🎓**
