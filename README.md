# Technology Workforce Analysis

**IBM Data Analyst Professional Certificate --- Capstone Project**\
Jessica Hayden \| December 2026 \| Capstone grade: 100%

## Project overview

Technology changes quickly, making it difficult for companies to determine which skills they should recruit for today and which skills their employees may need in the future.

For this project, I took on the role of a data analyst at a global IT and business consulting firm. My goal was to identify technology trends that could help the company make informed decisions about recruitment, employee training, and workforce planning.

## What I wanted to find out

-   Which programming languages, databases, cloud platforms, and web technologies are most commonly used?
-   Which technologies are developers interested in using in the future?
-   What skills appear in the job posting dataset?
-   What can workforce demographics tell us about the people working in technology?

## How I approached the project

I collected and analyzed data from the 2024 Stack Overflow Developer Survey and a job posting dataset provided through the IBM course. I cleaned and organized the information, checked it for accuracy, compared technology usage with future preferences, and created dashboards and a presentation to communicate the findings.

## Key findings

-   **Established skills remain important.** JavaScript, SQL, HTML/CSS, TypeScript, and Python were the five leading programming technologies in both current usage and future preferences.
-   **New training opportunities are emerging.** Go and Rust appeared among the ten most desired programming languages, despite not appearing in the current top ten.
-   **Database preferences are evolving.** PostgreSQL ranked first in both current usage and future preferences. Redis ranked higher in future preferences, and Supabase entered the desired top ten.
-   **Cloud skills remain relevant.** Amazon Web Services (AWS), Microsoft Azure, and Google Cloud led both current and desired cloud platform rankings.
-   **Workforce backgrounds vary.** Approximately 69% of respondents with recorded ages were between 25 and 44, and respondents represented a range of educational backgrounds and geographic locations.

## A data accuracy challenge

One of the most valuable parts of this project was discovering that the original job posting search could produce misleading results.

For example, searching for the programming language C could also count postings containing other technology names with the letter C. I also identified an issue with how the location filter was being applied.

I investigated the search logic, corrected the location filter, and changed the skill-matching process to look for complete technology names rather than partial matches. This helped reduce inflated counts and made the results more reliable.

This experience reinforced an important principle: a report can look professional and still contain inaccurate information if the underlying data and calculations have not been properly validated.

## Business recommendations

Based on the findings, companies should continue investing in established technical skills while selectively introducing training in emerging technologies. Recruitment and training decisions should also account for existing client needs rather than focusing exclusively on the latest trends.

## Tools and skills used

  -------------------------------------------------------------------------------------------------------------------
  Tool or skill                       How it was used
  ----------------------------------- -------------------------------------------------------------------------------
  Python and Pandas                   Organizing, cleaning, and analyzing data

  SQL                                 Querying and summarizing information

  REST APIs and Flask                 Retrieving job posting information and investigating search behavior

  Microsoft Excel                     Organizing and reviewing data

  Jupyter Notebook                    Developing and documenting the analysis

  Google Looker Studio                Creating dashboards to communicate findings

  Microsoft PowerPoint                Presenting findings and business recommendations

  Data validation                     Checking that search results and calculations accurately represented the data
  -------------------------------------------------------------------------------------------------------------------

## Project report

The PDF report in this repository contains the complete capstone presentation, including methodology, dashboards, findings, recommendations, and supporting analysis.

## Limitations

The survey reflects respondents' reported technology usage and preferences. Future preferences indicate interest, not confirmed future adoption. The job posting dataset is a course-provided sample and should not be interpreted as a comprehensive or current representation of the job market.

## About this project

This project was completed as part of the IBM Data Analyst Professional Certificate program on Coursera and received a capstone grade of 100%. It demonstrates my approach to data analysis, data quality, technical troubleshooting, and translating findings into practical business recommendations.
