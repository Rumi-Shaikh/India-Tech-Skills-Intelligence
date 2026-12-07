Dataset name: indian_tech_jobs_2026.csv

Number of rows and columns:
  Rows: 23201
  Columns: 32

Available role categories:
   Data Scientist               6455
   Data Analyst                 4729
   Business Analyst             4505
   Machine Learning Engineer    4004
   Data Engineer                1922
   Python Developer             1586


### Important Columns for Research

The dataset contains 32 columns. The following columns are particularly relevant to our research on technology job requirements, skills, and fresher opportunities in India.

| Column | Purpose in our research |
|---|---|
| `job_id` | Unique identifier for each job posting |
| `job_title` | Helps understand the specific job title advertised |
| `role_category` | Allows comparison across different technology roles |
| `experience_raw` | Contains the original experience requirement mentioned in the posting |
| `experience_min_yrs` | Represents the minimum years of experience required |
| `experience_max_yrs` | Represents the maximum years of experience required |
| `experience_tier` | Groups postings into experience categories |
| `is_fresher_friendly` | Indicates whether a posting is classified as fresher-friendly |
| `skills_required` | Contains the skills mentioned in job postings |
| `skills_count` | Indicates the number of skills associated with a posting |
| `salary_min_lpa` | Represents the minimum salary in LPA |
| `salary_max_lpa` | Represents the maximum salary in LPA |
| `salary_midpoint_lpa` | Provides a midpoint salary value for analysis |
| `salary_disclosed` | Indicates whether salary information is disclosed |
| `location` | Contains the job location information |
| `primary_city` | Helps compare job opportunities across cities |
| `work_mode` | Identifies whether a job is on-site, hybrid, or remote |
| `company_size_bucket` | Allows analysis by company size category |
| `job_description` | Provides additional information about job responsibilities and requirements |
| `posted_date_raw` | Contains the original job posting date information |
| `data_source` | Identifies the source of the job posting |

These columns will help us compare job roles, identify frequently mentioned skills, examine experience requirements, and investigate potential barriers faced by freshers.



### Initial Data-Quality Observations

An initial inspection of the dataset was conducted before performing any data cleaning or analysis.

1. **Dataset size:** The dataset contains 23,201 rows and 32 columns.

2. **Role coverage:** The dataset includes six role categories: Data Scientist, Data Analyst, Business Analyst, Machine Learning Engineer, Data Engineer, and Python Developer. This allows us to compare multiple technology-related roles.

3. **Missing values:** The initial missing-value check identified 53 missing values in the `job_url` column. No missing values were detected in the other columns.

4. **Duplicate records:** No duplicate values were found in the `job_id` column, and no completely duplicated rows were identified during the initial inspection.

5. **Experience information:** The dataset contains both original experience information and categorized experience tiers. The accuracy and consistency of these classifications need to be examined before using them to identify genuine fresher opportunities.

6. **Fresher classification:** The dataset contains 4,182 postings marked as fresher-friendly and 2,219 postings classified under the Fresher experience tier. These two classifications are not necessarily equivalent and require further investigation.

7. **Skills information:** The `skills_required` column contains skill-related text. Some records contain the value `Not Available`, while other records contain skill names in different formats. Skill availability, consistency, and normalization need to be checked before calculating skill demand.

8. **Salary information:** Salary-related columns are available, including minimum salary, maximum salary, midpoint salary, and salary disclosure status. Salary completeness and reliability need to be examined before conducting salary comparisons.

9. **Job descriptions:** The dataset includes job descriptions that may provide additional evidence about required skills and experience. Their usefulness will depend on the completeness and quality of the text.

10. **Initial conclusion:** The dataset appears suitable for an initial investigation of technology job postings across multiple roles. However, further validation is required before making conclusions about fresher accessibility, skill demand, or salary expectations.

This audit is preliminary. No rows have been removed, and no data-cleaning transformations have been applied at this stage.


### Fresher Classification Validation

A cross-tabulation was performed to compare `is_fresher_friendly` with `experience_tier`.

The analysis found that all 2,219 postings classified as Fresher were marked as fresher-friendly. Among 4,915 Junior (0–2 Yrs) postings, 1,963 were marked as fresher-friendly, while 2,952 were not.

No postings in the Mid, Senior, or Lead/Architect experience tiers were marked as fresher-friendly.

This indicates that the fresher-friendly flag is associated with the Fresher and Junior experience categories in this dataset. However, the flag alone does not confirm whether a job posting accepts candidates with zero professional experience.

Further validation using the original experience requirements and job descriptions is necessary before treating these postings as genuine fresher opportunities.



### Potential Inconsistencies in Experience Requirements

During validation, 822 records classified under the `Fresher` experience tier were found to have an original experience value beginning with `10-` in the `experience_raw` column.

These records represent approximately 37.04% of the 2,219 postings classified as Fresher.

This observation raises a data-quality concern because the original experience requirement may not align with the normalized experience tier. Such inconsistencies could affect the accuracy of fresher opportunity analysis.

These records have been flagged for further investigation. They will not be removed or reclassified until the relationship between the original experience field and the normalized experience columns has been examined.

This finding highlights the importance of validating experience information before using it to make recommendations for fresh graduates.


### Confirmed Experience-Field Inconsistency

Further inspection of the 822 flagged records revealed a consistent mismatch between the original experience requirement and the normalized experience fields.

The `experience_raw` column contains requirements beginning with 10 years, such as `10-15 Yrs`, `10-14 Yrs`, and `10-12 Yrs`. However, all 822 records have `experience_min_yrs` equal to 0.0, and the inspected records also have `experience_max_yrs` equal to 0.0.

Despite the original experience requirements, these records are classified as `Fresher` and marked as `is_fresher_friendly = True`.

This inconsistency indicates that the normalized experience fields and fresher classifications cannot be relied upon without further validation. The 822 records will be flagged for investigation and excluded from any verified-fresher analysis unless their experience requirements can be resolved.

The original data will be preserved, and the suspicious records will not be deleted from the raw dataset.


### Breakdown of Experience-Field Mismatches

The initial validation identified 1,057 records (4.56% of the dataset) where the first numeric value extracted from `experience_raw` did not match `experience_min_yrs`.

Further investigation divided these records into two groups:

- **822 records:** The original experience text begins with a requirement of 10 years or more, while the normalized minimum and maximum experience values are both 0. These records are classified as Fresher and marked as fresher-friendly, creating a clear contradiction.
- **235 records:** The original experience text is either `No fixed duration` or `Not Disclosed`, while the normalized experience fields contain values of 4 and 8 years. These records cannot be directly validated using the original text and require separate treatment.

The initial mismatch percentage therefore combines clear contradictions with records whose original experience information is unavailable or non-numeric. For accurate reporting, these groups should be analyzed separately.

The 822 contradictory records will be flagged for exclusion from verified fresher-opportunity analysis. The 235 unresolved records will be treated as unknown until further evidence is available.


## Skill Data Availability

The `skills_required` column was examined to identify job postings where skill information is unavailable.

Records containing the placeholder value `Not Available` will be treated as missing skill information rather than as an actual skill.

### Skill Data Availability by Role

The availability of skill information was examined across all six technology role categories.

A total of 547 postings (2.36% of the dataset) contain the placeholder value `Not Available` in the `skills_required` column. These records have been identified as unavailable skill information rather than actual skill data.

The role-wise analysis found:

- Machine Learning Engineer postings had the highest unavailable-skill percentage at 3.42%.
- Data Analyst postings had 2.77% unavailable skill information.
- Data Engineer postings had the lowest unavailable-skill percentage at 1.14%.

The proportion of unavailable skill information is relatively small across all six roles. However, these records will be excluded from skill-frequency calculations to avoid treating missing information as a skill.

The dataset also contains a `skills_count` column, which will be examined alongside the skill text during the next stage of data validation.


## Skill Text Format and Normalization

The `skills_required` column contains comma-separated skill names. Initial inspection identified differences in capitalization and terminology.

Before calculating skill demand, the text will be standardized to improve consistency. The original skill text will be preserved, and normalized values will be created separately for analysis.

### Validation of Skill Count

The `skills_count` column was compared with the number of comma-separated items in the `skills_required` column.

The dataset contains 22,654 postings with available skill information. For all these postings, the number of comma-separated skill items matched the corresponding value in `skills_count`.

The remaining 547 postings contain `Not Available` in `skills_required` and have `skills_count = 0`.

A total of 20,845 postings have exactly eight recorded skill items. This concentration suggests that the dataset may use a fixed number of skill slots or a limit during skill selection or extraction. However, the available columns alone do not establish the reason for this pattern.

Therefore, `skills_count` is consistent with the recorded skill text, but it should not be interpreted as the total number of skills mentioned in the full job description.

### 8. Most Frequently Listed Skills

The top 30 skills were identified by counting the number of distinct job postings in which each skill appeared.

Python was the most frequently listed skill, appearing in 4,264 job postings, followed by Data Analysis (3,776), Machine Learning (3,520), and SQL (2,940).

The results also showed demand for business-oriented skills such as Business Analysis, Project Management, and Agile, along with tools and technologies such as Power BI, GCP, AWS, and PySpark.

An important limitation is that some skill labels are broad or overlapping. For example, “Data Analysis,” “Analytics,” and “Data Analytics” appear as separate entries. Therefore, the initial ranking represents the dataset's original skill labels and should not be interpreted as a fully standardized ranking of unique technologies.


### 9. Fresher Accessibility Across Technology Roles

Fresher accessibility was evaluated by calculating the percentage of job postings marked as fresher-friendly within each role category.

Data Analyst had the highest fresher-friendly percentage at 27.22% (1,287 out of 4,729 postings), followed by Machine Learning Engineer at 19.83% (794 out of 4,004) and Business Analyst at 17.85% (804 out of 4,505).

Data Engineer had the lowest percentage at 10.30% (198 out of 1,922 postings).

The results indicate that overall job-posting volume and fresher accessibility are different measures. Data Scientist had the largest total posting count in this dataset, but only 13.63% of its postings were marked fresher-friendly.

These percentages reflect the dataset's fresher-friendly classification and should not be interpreted as guaranteed eligibility or hiring probability for fresh graduates.


### 10. Cross-Validation of Fresher-Friendly Classification

The relationship between `experience_tier` and `is_fresher_friendly` was examined using a cross-tabulation.

All 2,219 postings classified as Fresher were marked fresher-friendly. Among 4,915 Junior (0–2 Yrs) postings, 1,963 were marked fresher-friendly and 2,952 were not.

No postings classified as Mid, Senior, or Lead/Architect were marked fresher-friendly.

This indicates that the fresher-friendly flag is broader than the Fresher experience tier because some Junior postings are also marked as accessible to freshers.

However, the cross-tabulation does not establish that every flagged posting is a genuine fresher opportunity. Earlier data validation identified 822 records with contradictory raw and normalized experience requirements. These records require further review before being treated as verified entry-level opportunities.

### 11. Reviewed Fresher-Friendly Candidates

To obtain a more conservative estimate of fresher-friendly opportunities, postings marked as fresher-friendly were filtered to retain only those with consistent numeric experience information.

The resulting dataset contained 3,360 reviewed fresher-friendly candidates across the six role categories.

Data Analyst had the highest number of reviewed candidates (1,186), followed by Data Scientist (642), Business Analyst (620), and Machine Learning Engineer (587). Data Engineer had the lowest count (122).

The reviewed count was lower than the original 4,182 fresher-friendly postings, demonstrating the importance of validating experience information before drawing conclusions about entry-level opportunities.

These counts are filtered candidates, not confirmed vacancies or guaranteed opportunities for fresh graduates.

### 12. Reviewed Fresher Accessibility by Role

After filtering fresher-friendly postings to retain records with consistent numeric experience information, Data Analyst remained the role with the highest reviewed fresher accessibility at 25.08% (1,186 out of 4,729 postings).

Machine Learning Engineer ranked second at 14.66%, followed by Business Analyst at 13.76%, Python Developer at 12.80%, and Data Scientist at 9.95%.

Data Engineer had the lowest reviewed percentage at 6.35% (122 out of 1,922 postings).

The role ranking remained unchanged compared with the original fresher-friendly analysis. However, the reviewed percentages were lower, demonstrating that experience-data validation affects the estimated accessibility of entry-level roles.

These results are based on the dataset's classification and validation rules, not confirmed employer hiring decisions.


### 13. Impact of Experience-Data Validation by Role

The number and percentage of fresher-friendly postings excluded during experience-data validation were compared across the six role categories.

Data Engineer had the highest exclusion percentage, with 76 out of 198 original fresher-friendly postings excluded (38.38%). Data Scientist had the largest absolute number of exclusions, with 238 postings (27.05%), followed by Machine Learning Engineer with 207 postings (26.07%).

In contrast, Data Analyst had 101 exclusions (7.85%) and Python Developer had 16 exclusions (7.31%).

These findings indicate that the experience-validation filter affected roles differently. The results also highlight the importance of checking experience requirements before using job-posting data to estimate fresher accessibility.


### 14. Work-Mode Availability for Reviewed Fresher-Friendly Postings

Work mode was analyzed among postings retained after experience-data validation.

On-site work was the dominant work mode across all six roles. Python Developer had the highest on-site proportion at 96.06%, followed by Business Analyst at 95.00% and Data Analyst at 91.57%.

Machine Learning Engineer had the highest remote-work proportion at 20.95%, followed by Data Scientist at 14.17% and Data Engineer at 10.66%.

Hybrid work was uncommon across the reviewed postings, accounting for less than 3% within each role.

These findings suggest that work location may be an additional barrier for freshers. A posting classified as fresher-friendly may still require office attendance or relocation. The dataset does not establish whether candidates can negotiate remote work with employers.

### 15. Geographic Distribution of Reviewed Fresher-Friendly Postings

The geographic distribution of reviewed fresher-friendly postings was examined using the `primary_city` column.

Mumbai had the highest count with 514 postings, followed by Noida (426), Gurgaon (364), and Kolkata (336). Remote was listed as a separate category with 307 postings. Ahmedabad, Bangalore, Chennai, and Pune also appeared among the top locations.

The results suggest that reviewed fresher-friendly opportunities are concentrated in several major urban employment hubs. The presence of a Remote category also indicates that some postings may not be tied to a specific office location.

A limitation is that location labels are not fully standardized. For example, Mumbai and Mumbai Suburban appear separately, as do Kolkata and Kolkata(Ballygunge). Remote is a work-location category rather than a city. These differences should be considered before conducting further geographic comparisons.

### 16. Salary Disclosure Analysis

Salary disclosure was examined among reviewed fresher-friendly postings.

Data Analyst had the highest salary disclosure rate at 11.89% (141 out of 1,186 postings), followed by Machine Learning Engineer at 11.58% (68 out of 587 postings).

Python Developer had the lowest disclosure rate at 5.42% (11 out of 203 postings).

The initial salary summary returned a median salary midpoint of 0.0 for every role. These values cannot be interpreted as actual median salaries without further validation of how undisclosed salary values are stored.

The low salary disclosure rates limit the ability to compare expected compensation across roles using this dataset.

### 17. Salary Midpoint Comparison

Salary midpoint statistics were calculated using reviewed fresher-friendly postings with disclosed salary information and positive salary midpoint values.

Data Engineer had the highest median salary midpoint at ₹6.06 LPA, based on 8 records. Python Developer followed at ₹4.50 LPA (11 records), while Data Scientist had a median of ₹4.25 LPA (54 records).

Data Analyst had a median salary midpoint of ₹3.62 LPA, based on the largest sample of 141 records. Business Analyst had a median of ₹3.50 LPA (47 records).

The results should be interpreted cautiously because salary disclosure was low and sample sizes varied considerably. The median values describe the disclosed salary records in this dataset and do not represent guaranteed fresher salaries or the entire Indian job market.

### 18. Salary Range Data Quality

Salary range quality was checked among 329 reviewed fresher-friendly postings with disclosed salary information and positive salary midpoint values.

A total of 14 records (4.26%) were flagged because at least one salary range condition was not satisfied. The remaining 315 records did not trigger the validation rule.

The overall median salary midpoint across these 329 records was ₹4.00 LPA.

The flagged records require further inspection because a zero minimum salary may indicate missing or incorrectly encoded information. Salary statistics should be interpreted cautiously until these records are reviewed.

### Salary Range Validation and Sensitivity Analysis

The salary data was reviewed to identify potentially unreliable salary ranges. Fourteen records had a minimum salary of 0 LPA and a positive maximum salary. These records were flagged as potential data-quality issues because zero may represent missing or incorrectly recorded salary information.

A cleaned salary subset was created by excluding these 14 flagged records while preserving the original dataset.

The cleaned subset contained 315 salary records, compared with 329 in the original salary analysis.

After excluding the flagged records, the median salary midpoint increased for Data Analyst roles from ₹3.62 LPA to ₹3.75 LPA, Data Scientist roles from ₹4.25 LPA to ₹4.50 LPA, and Machine Learning Engineer roles from ₹4.00 LPA to approximately ₹4.19 LPA. The median remained unchanged for Business Analyst, Data Engineer, and Python Developer roles.

This sensitivity analysis indicates that the flagged records had a limited effect on the role-wise median estimates. However, salary disclosure was low and some role-level samples were small. Therefore, these values should be treated as indicative salary estimates from the analyzed postings, not guaranteed salaries or definitive market benchmarks.