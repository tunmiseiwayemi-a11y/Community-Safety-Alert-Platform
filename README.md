SafeReach
Community Safety Alert Platform
A Data Analytics Foundation for Location-Based Emergency Alerting in Nigeria
https://drive.google.com/drive/folders/11lMYwQS2yYCp8UC1wLNmhNn5gQKNjSvD?usp=drive_link

TECHNICAL REPORT

<img width="623" height="1080" alt="Dashboard Secondary" src="https://github.com/user-attachments/assets/6a76d0f9-288c-4021-8023-11bf35c62d0b" />

Secondary Dashboard

<img width="1405" height="792" alt="Primary Dashboard" src="https://github.com/user-attachments/assets/dfa4374c-7e11-4c6d-b19b-aea1ff18b70c" />

Primary Dashboard

1. Project Title
SafeReach: Community Safety Alert Platform - Real-Time, Location-Based Emergency Alerts.
1.2 Project Summary
SafeReach is a proposed web-based community safety alert platform designed to give residents a centralized, verified channel for reporting, confirming, and receiving emergency information in real time. The project was developed by a nineteen-member Data Analytics Team as the analytical and evidentiary foundation for the wider SafeReach product, working alongside product design, backend, and frontend teams under Capstone Alliance 46 at VEPHLA University.
The analytics team's contribution combined primary research conducted directly with Nigerian citizens with a secondary analysis of a large public global disaster dataset (EM-DAT), producing a data-driven case for the platform together with two interactive dashboards, a full analytical write-up, and a set of implementation recommendations.
1.3 Project Status
The analytics phase of the project is complete: data collection, cleaning, exploratory and in-depth analysis, dashboard development, and the compiled technical report have all been delivered. The wider SafeReach product, including a live platform, has not been built or deployed; the analytics deliverables were produced to validate demand and inform the design and engineering teams who take the project forward. 
1.4 Project Type
Team-based capstone data analytics project, undertaken as part of a multidisciplinary university capstone alliance combining data analytics, product design, and software engineering tracks.
1.5 My Role
I served as Team Lead of the nineteen-member Data Analytics Team for SafeReach, with responsibility for coordinating the team's four work stages, participating directly in the in-analysis and post-analysis stage as a member of Team C, and compiling and authoring the final technical report from the outputs of all four sub-teams. A full breakdown of my individual contribution, distinguished from the contributions of other team members, is provided in Section 13.

2 Introduction
Many communities rely on social media, messaging groups, and word of mouth to share emergency information. These methods are unreliable, often delayed, and difficult to verify. Residents may receive critical information too late, increasing the risk of harm to lives and property. There is no centralized, trusted platform for communities to report, verify, and receive real-time emergency alerts.
The goal of this project is to design, build, and deploy a fully functional web-based Community Safety Alert Platform that allows residents to report incidents, enables administrators to verify information, and delivers real-time location-based notifications to affected users, reducing misinformation and improving community emergency response.

3. Stories of the Datasets
3.1 Primary Data: Community Response Data
The dataset is a primary dataset collected from citizens of Nigeria within the country. It tells a story of how Nigerian citizens experience emergencies and interact with emergency communication systems. It explores the types of disasters people encounter and the channels through which they receive emergency information.
3.2 Secondary Data: Public EM-DAT Dataset
The dataset used is a chronicle of human struggle against nature and technology. Each entry is a snapshot of a moment when lives were disrupted, communities shaken, and resilience tested. From earthquakes in Afghanistan to floods in Kenya, cholera outbreaks in Angola, and industrial accidents in China, the dataset captures the global pulse of catastrophe.


4. Data Source
The datasets used for this project were obtained from reputable public platforms recognized for providing reliable and up-to-date information relevant to the analysis. These sources ensure credibility and consistency in the data used.
Community Response Data: This is the primary dataset, which was obtained from Survey.
Public EM-DAT: This is the secondary dataset, which was obtained from EM-DAT, CRED / UC Louvain, Brussels, Belgium.


5. Data Structure
The EM-DAT dataset provides comprehensive records of natural and technological disasters worldwide. The dataset includes various attributes spanning:
Disaster Classification: Group, Subgroup, Type, and Subtype categories.
Temporal Data: Start and end dates of events.
Geographic Information: Country, region, location coordinates.
Impact Metrics: Death tolls, injuries, affected populations, and homeless counts.
Financial Data: Various damage and reconstruction cost estimates.
Administrative Information: Unique disaster IDs, entry dates, and update records.

6. Data Cleaning and Preprocessing
6.1 Primary Data: Community Response Dataset
1. Column-Level Changes
Every original header was trimmed of stray leading/trailing spaces and shortened into a clean, business-friendly field name. Two new fields were also introduced. The mapping below is the full field lineage from raw to cleaned.
Raw column
Cleaned column(s)
Timestamp
Date, Time (split; original GMT+1 timezone label dropped, local time kept)
Username (contained full email addresses)
Username (local part before "@"), Email (full address), split into two fields
What is your age range?
Age range
Select your gender
Gender
Which best describes you?
Occupation
Which community or city do you live in?
City
Have you ever experienced or witnessed an emergency...
Witnessed Emergency
What type of emergency was it?
Emergency type
How did you first hear about it?
How did you first hear about it? (unchanged)
How reliable was that information? (1 to 10 scale)
Information Reliability (Reliable / Not Reliable)
Have you ever received emergency information too late?
Unchanged
Would you use a platform that sends verified safety alerts...
Safety alert usage
Which features would be most useful?
Preferred safety features
How important is verification before alerts are published?
Verification Importance
Would you allow location access...
Emergency alert access
Any suggestions that would improve this platform?
User recommendation
Which device do you mostly use?
Mostly used device


2. Cleaning Operations Performed
2.1 Timestamp split
The single Timestamp column (e.g. "2026/07/07 7:58:42 PM GMT+1") was parsed into a Date column (proper date type) and a Time column (24-hour HH:MM:SS text). The "GMT+1" timezone suffix was dropped rather than normalized, all times are left as originally logged, in local time.
2.2 Username / Email split
Every value in the raw Username column was actually a full email address. Cleaning split this into two fields: Username, the portion before the "@", and Email, the full address. Capitalization was preserved as entered (e.g. "Adejumoayomitoyi" was not lower-cased).
2.3 Invalid "Age range" entries removed
The raw Age range field contained 10 rows where a respondent's full name had been typed into the age field instead of an age (e.g. "Victor Ogu", "Ndukeabasi Ekanem", "Blessing Anyanwu. 24 years"), plus 2 rows with vague, non-standard entries ("Above 60", ">30"). All 12 were cleared to blank in the cleaned sheet, raising missing values for this field from 0 to 12. The remaining values were left exactly as entered, a mix of single ages ("20"), ranges ("18-24"), and inconsistent formats ("20's", "30 to 45", "45/50") was not further standardized.

2.4 Gender imputed
The one row with a blank Gender was filled in as "Male", bringing the Gender field to zero missing values (Male count rose from 38 to 39). No documented source data justifies this specific value, treating it as an assumption rather than a reported fact.
2.5 Information reliability re-coded to a category
The raw 1 to 10 reliability rating ("How reliable was that information?") was collapsed into a two-level category, Information Reliability:
Scores 1 to 5, and the 3 blank ratings, were coded "Not Reliable".
Scores 6 to 10 were coded "Reliable".
This removes the granularity of the original 10-point scale and treats missing ratings the same as low ratings, both worth flagging to anyone doing further analysis on trust/reliability.

2.6 Emergency type reduced to a single value
The raw question allowed multiple selections, so many responses contained semicolon-separated lists (e.g. "Accident; Thief; Medical Emergency; Fire"). The cleaned Emergency type field keeps only the first listed value ("Accident" in that example) and discards the rest, affecting 23 of 65 rows. One free-text response ("A war between my community and the neighbouring community") was manually re-coded to "War". This is a lossy transformation: co-occurring emergency types are no longer recoverable from the cleaned sheet alone.
Raw value (example)
Cleaned value
Accident;Thief;Medical Emergency;Fire
Accident
Flood;Accident;Thief;Medical Emergency;Missing person;Fire;
Flood
A war between my community and the neighbouring community
War
Thief;Fire
Thief

2.7 Free-text encoding artifact
One response in the suggestions field had a corrupted/mis-encoded apostrophe from the source export: "ItÃ¢â‚¬â„¢ll be helpful if we have a notification". Cleaning stripped the corrupted bytes, but the fix was incomplete, the result reads "ll be helpful if we have a notification", losing the leading "It" rather than restoring it to "It'll". Worth a manual correction pass.

2.8 Fields left unchanged
Occupation, City, Witnessed Emergency, Safety alert usage, Preferred safety features, Verification Importance, Emergency alert access, Mostly used device, and "Have you ever received emergency information too late?" were carried over as-is, aside from the column rename/trim in Section 2. City in particular still contains inconsistent free text ("Lagos" vs "Ajah, Lagos" vs "Ikorodu, Lagos") that has not been standardized into a controlled list.

2.9 No rows removed or deduplicated
Row count is identical (65) between the raw and cleaned sheets. One email address, Adejumoayomitoyi@gmail.com, appears twice with different timestamps (2026/07/09 and 2026/07/10), both were kept as separate, legitimate responses rather than treated as a duplicate.

6.2 Secondary Data: Public EM-DAT Dataset
Data cleaning was carried out using Microsoft Excel to ensure the dataset was accurate, consistent, and suitable for analysis. The following steps were undertaken:
1. Dataset Overview and Initial Assessment
Original Dataset Description
The EM-DAT dataset provides comprehensive records of natural and technological disasters worldwide. The dataset includes various attributes spanning: Disaster Classification (Group, Subgroup, Type, and Subtype categories), Temporal Data (Start and end dates of events), Geographic Information (Country, region, location coordinates), Impact Metrics (Death tolls, injuries, affected populations, and homeless counts), Financial Data (Various damage and reconstruction cost estimates), and Administrative Information (Unique disaster IDs, entry dates, and update records).
Data Quality Issues Identified
Before cleaning, several data quality issues were identified:
Missing Values: Numerous columns had significant gaps, particularly in financial and impact metrics.
Inconsistent Categorization: Disaster types were inconsistently named (e.g., "Flood (General)", "Flash flood", "Riverine flood").
Redundant Columns: Many columns contained minimal useful information for analysis.
Inconsistent Date Handling: Some dates showed anomalies (e.g., end dates earlier than start dates).
Duplicate Records: Potential duplicate disaster records needed identification.
Unstructured Location Data: Location columns contained messy, free-text entries.
2. Data Cleaning Procedures
Dataset Renaming and Organization
Action Performed: The original dataset was renamed to SAFETY_ALERT_PRY_DATA in a new spreadsheet.
Reason: Establishing a standardized naming convention enhances version control and makes the dataset easily identifiable in future analyses. The name reflects our focus on safety alerts and proactive disaster management.
Column Removal
We systematically removed columns that offered minimal analytical value or contained redundant information:
Removed Columns:
Historic
Classification Key
External IDs
Event Name
ISO
Origin
Associated Types
OFDA/BHA Response
Appeal
Declaration
AID Contribution ('000 US$)
Magnitude
Magnitude Scale
Latitude
Longitude
River Basin
Reconstruction Costs ('000 US$)
Reconstruction Costs, Adjusted ('000 US$)
Insured Damage ('000 US$)
Insured Damage, Adjusted ('000 US$)
Total Damage ('000 US$)
Total Damage, Adjusted ('000 US$)
CPI
Admin Units
GADM Admin Units
Handling Missing Values
Action Performed: Replaced empty/blank spaces with zero (0) in the following impact columns: Total Deaths, No. Injured, No. Affected, No. Homeless, Total Affected.
Reason
In disaster data, a blank cell typically indicates "no reported impact" rather than "unknown".
Treating blanks as zero allows for accurate summation and statistical analysis.
This approach maintains data integrity while enabling meaningful aggregation.
Zero values preserve the distinction between "no impact" and "missing information".
Implementation Notes: All blank cells in these columns were systematically identified and replaced with 0 using Find and Replace.
Date Correction
Action Performed: Swapped End Year with Start Year for records from 2019 and 2018 where end dates appeared earlier than start dates.
Reason
Some records showed anomalies where End Year was earlier than Start Year.
This correction ensures chronological consistency and accurate duration calculations.
Maintaining data integrity is crucial for time-series analysis and trend identification.
Column Renaming
Action Performed: Renamed the `DisNo.` column to Disaster Number.
Reason:
Improves readability and clarity.
Consistent with standard data documentation practices.
Makes the column purpose immediately obvious to users.
Event Name Handling
Action Performed: Replaced empty and zero cells in the Event Name column with "Unknown".
Reason:
Some disasters did not have a specific event name recorded.
"Unknown" provides a clear indication that the information was not available.
Maintains data completeness without assuming false information.
Allows for filtering and grouping of unnamed events.
Duplicate Detection and Removal
Action Performed: Checked for and removed duplicates in Disaster IDs.
Verification:
Unique Disaster IDs confirmed after cleaning.
1,847 unique records maintained.
No actual duplicates found in the dataset.
Reason:
Disaster IDs are unique identifiers assigned by EM-DAT.
Duplicates would indicate potential data entry errors.
Ensuring uniqueness is essential for accurate record counting and reference.
Disaster Type Standardization
Action Performed: Standardized inconsistent disaster type names to unified categories:
Flood (General), Flash flood, Riverine flood, Coastal flood to Flood.
Fire (Miscellaneous), Forest fire, Wildfire (General), Land fire to Fire.
All Accident types to Accident.
All Explosion types to Collapse.
Reason:
Inconsistent naming made analysis difficult and error-prone.
Standardization enables accurate grouping and aggregation.
Improves the effectiveness of pivot tables and summary statistics.
Reduces confusion when interpreting results.
3. Key Observations and Insights
Data Completeness
The cleaning process significantly improved data completeness by replacing blanks with zeros.
Financial and complex administrative data were removed as they added little analytical value.
The final dataset maintains all meaningful disaster impact metrics.
All decisions made during the cleaning process were documented and justified, ensuring transparency and reproducibility. The dataset is now ready to support data-driven insights that can improve disaster preparedness and response strategies.
4. Exception Identified in the Event Duration Column
Following the computation of the Event Duration column, it was observed that a small proportion of records produced inaccurate duration values. Further investigation revealed that these exceptions were primarily caused by:
Incorrect date entries in the source data (e.g., invalid or inconsistent start and end dates).
Missing date information in either the Start Date or End Date fields.
These issues account for less than 10% of the overall dataset and originate from the source data rather than the data cleaning process. Consequently, the calculated event durations for these records cannot be considered reliable until the underlying date information is corrected.
5. Recommendations
To ensure the accuracy and integrity of the dataset, the following actions are recommended:
Validate the affected records against the source documents to confirm the correct Start Date and End Date values.
Correct data entry errors where verifiable information is available.
Flag records with incomplete or missing dates for further review rather than assigning estimated values, unless there is an approved methodology for data imputation.
Exclude unresolved records from duration-based analyses and visualizations until the date discrepancies have been addressed. This will prevent misleading statistics and analytical results.
Implement data validation rules during future data collection and cleaning exercises to minimize invalid or missing date entries. Such rules may include mandatory date fields, standardized date formats, and automated validation checks to ensure that the End Date is not earlier than the Start Date.
By implementing these recommendations, the remaining data quality issues can be effectively resolved, thereby enhancing the reliability of the dataset and ensuring that subsequent analyses and reporting are based on accurate and complete information. These preprocessing steps were essential to enhance data quality and reliability, ensuring that subsequent analysis and insights derived from the data are both accurate and meaningful.

7. Project Splitting and Preprocessing
7.1 Primary Data (First Dataset)
Category One: Independent Variables
Age range
Gender
Occupation
City
First source of information
Received emergency information too late
Device used during experience
Category Two: Dependent Variables
Use of safety alert applications
Preferred safety alert features
Verification importance
Emergency alert accessibility
Witnessed an emergency before
Information reliability
Received emergency information too late
Stakeholders
Both datasets were analyzed with an explicit stakeholder framework distinguishing primary stakeholders (citizens, telecommunications providers, and Nigeria's National and State Emergency Management Agencies for the primary dataset; community residents, emergency coordinators, government agencies, and security organizations for the secondary dataset), secondary stakeholders (researchers, relevant federal ministries, and NGOs), and tertiary stakeholders (the capstone project team and prospective sponsors or investors).
7.2 Secondary Data (Second Dataset)
Category One: Independent Variables
Disaster group
Disaster subgroup
Disaster type
Disaster subtype
Event name
Country
Sub region
Region
Origin
Start year
Start month
Category Two: Dependent Variables
Total Death
Number of Injured
Number affected
Number Homeless
Total Affected
Total damages
Industry Type:
Disaster Management and Humanitarian Response industry
Stakeholders
Both datasets were analyzed with an explicit stakeholder framework distinguishing primary stakeholders (citizens, telecommunications providers, and Nigeria's National and State Emergency Management Agencies for the primary dataset; community residents, emergency coordinators, government agencies, and security organizations for the secondary dataset), secondary stakeholders (researchers, relevant federal ministries, and NGOs), and tertiary stakeholders (the capstone project team and prospective sponsors or investors).


8. Pre-Analysis
8.1 Primary Data Pre-Analysis 
Potential Questions and Insights
Which communication channels are most frequently used during emergencies?
What is the percentage rate of citizens affected by Gender?
Top 5 emergency types most commonly experienced in Nigeria.
How reliable do citizens perceive existing emergency information sources.
Percentage rate of citizens requiring safety alert awareness.
8.2 Secondary Data Pre-Analysis
Potential Questions:
What are the top 10 countries by total affected?
What are the Top 10 countries with the most deaths?
What region was the most affected?
What region had the most deaths by disaster?
What subregion was the most affected?
What subregion had the most deaths by disaster?
What Disaster type affected people the most?
What Disaster type led to the most deaths?
What month had the worst disasters?
What year had the highest disasters?
What year was the most affected?
What year had the most deaths?
What are the Top 10 disaster types?
What are the top disaster subgroups?
What are the Top 5 disaster subtypes?
Which countries had the most disasters?
What region has the most disasters?
Potential Insights:
Most Common Disaster Types
Identify which disaster types occur most frequently.
Determine whether floods, storms, earthquakes, or droughts are the dominant hazards.
Business Value: Helps prioritize alert systems and preparedness efforts.
Geographic Hotspots
Identify countries and regions with the highest number of disaster events.
Discover locations that experience recurring disasters.
Business Value: Supports targeted emergency planning and resource allocation.
Human Impact
Determine which disasters cause the highest number of: Deaths, Injuries, People affected, Homeless individuals.
Business Value: Helps prioritize response strategies for high-impact disasters.
Disaster Trends Over Time
Analyze whether disaster frequency is increasing or decreasing over the years.
Identify periods with unusually high disaster activity.
Business Value: Helps governments and emergency agencies prepare for future risks.
Economic Impact
Identify disaster types responsible for the greatest financial losses.
Determine which regions suffer the highest economic damage.
Business Value: Supports disaster recovery planning and investment decisions.
Disaster Group Distribution
Compare the frequency of Hydrological, Meteorological, Geophysical, Climatological, and biological disasters.
Business Value: Identifies which categories require the greatest preparedness.
Seasonal Patterns
Determine whether disasters are more common during certain months or seasons.
Business Value: Enables seasonal early-warning campaigns and resource deployment.
High-Risk Countries
Identify countries that consistently record: High disaster frequency, High fatalities, and High economic losses.
Business Value: Helps focus long-term disaster risk reduction initiatives.
Relationship Between Disaster Frequency and Impact
Explore whether more frequent disasters always result in higher casualties or financial losses.
Business Value: Distinguishes between frequent low-impact events and rare catastrophic events.
Most Vulnerable Populations
Identify disasters affecting the largest number of people.
Highlight regions requiring greater humanitarian support.
Business Value: Supports efficient allocation of emergency aid and relief resources.


9. In-Analysis
    
9.1 Primary Data: Community Response Dataset
   
1. Information Source

The analysis reveals that friends and neighbors are the dominant source of safety-related information, with 41 respondents relying on them for updates. This is followed by WhatsApp (9 respondents), Facebook (4), and News outlets (3). A few respondents cited other sources such as phone calls, personal experience, security agencies, safety alert systems, and other individual channels.
Insight: The findings indicate that informal community networks remain the primary means of receiving safety information. This highlights a communication gap where verified emergency information is often shared through word-of-mouth rather than official platforms. A community safety alert system that delivers timely, location-based, and verified notifications could reduce reliance on informal sources and help curb misinformation during emergencies.
2. Access to Emergency Alert

The visualization shows that 49 respondents are willing to grant location access to receive nearby emergency alerts (Yes), while 10 respondents selected "Maybe", 3 respondents selected "N/A," and 3 respondents selected "No".
Insight: The high willingness to enable location services demonstrates strong user acceptance of a location-based emergency notification system. This suggests that users recognize the value of receiving real-time alerts relevant to their immediate surroundings, making geolocation a critical feature for the proposed safety platform.
3. Required Safety Alert

The analysis shows overwhelming interest in a verified community safety alert platform. Approximately 83% of respondents stated they would definitely use such a platform, 15.38% indicated they would probably use it, while only 1.54% remained uncertain.
Insight: The strong positive response validates the demand for a trusted platform capable of delivering verified, location-specific safety alerts before or during emergencies. This level of interest suggests high potential for user adoption and reinforces the importance of integrating reliable information sources, timely notifications, and location intelligence into the product design.

4. Response by City

The survey received responses from multiple communities, with Lagos recording the highest participation (18 respondents). Other notable locations include Akpaden (8 respondents), Abuja (5), and Owerri (5). Smaller numbers of respondents came from Ikorodu, Jos, Ogun, Osogbo, Port Harcourt, Uyo, and several other communities.
Insight: The geographic spread of respondents indicates that community safety concerns are not limited to a single location but are experienced across diverse regions. The higher concentration of responses from Lagos suggests an opportunity to pilot the platform in densely populated urban areas before expanding to other communities.
5. Response by Gender

The gender distribution indicates that 60% of respondents were male, while 40% were female.
Insight: The survey achieved participation from both male and female respondents, providing perspectives from different demographic groups. Although male respondents formed the majority, future surveys could aim for a more balanced gender representation to capture broader community safety experiences and expectations.
6. Emergency Type

The analysis indicates that road accidents (18 respondents) and flooding (16 respondents) were the most commonly experienced or witnessed emergencies. These were followed by theft (10 respondents), medical emergencies (8 respondents), and fire outbreaks (6 respondents). A small number of respondents reported incidents such as banditry, gun shootouts, missing persons, thunderstorms, war, or no emergency experience.
Insight: The findings suggest that everyday public safety incidents, including road accidents, flooding, theft, and medical emergencies, represent the most pressing concerns within the surveyed communities. These results highlight the need for a safety alert system that supports multiple emergency categories rather than focusing solely on crime-related incidents. Prioritizing alerts for these frequently occurring events would improve the platform's relevance and practical value for community members.
9.2 Secondary Data: Public EM-DAT Dataset
1. Top 10 Disaster Type by Event Count

Flood recorded the highest number of events (4273), making it the most common disaster type in the dataset and may require more preventive measures and response planning. Storm ranked second with 2877 events, showing the need for improved weather monitoring, followed by road disaster with 2254 events, suggesting that transportation accidents and road incidents contribute to the overall disaster type.
Other significant disaster types include water-related incidents (1,187 events), Epidemic (894), Earthquake (698), Explosion (647), Fire (576), and Extreme Temperature (568), which had comparatively fewer recorded events, showing they still represent significant risks, particularly in the context of climate change and its effects on vulnerable populations.
2. Region by Event Count

Disasters are geographically concentrated, with Asia alone contributing 40% of all global events, showing that disasters are a global crisis. Followed by Africa with 26% and the Americas with 20%. Europe has a moderate number of disasters (12%), while Oceania recorded the lowest with 2%.
3. Disaster Subgroup by Event Count

Hydrological events are the most frequent disaster subgroup with 4773 records, followed by Transport and Meteorological events, both ranked second and third with 4179 and 3445 events respectively. Significantly, technological and accidental subgroups such as Miscellaneous (1000) and Industrial accidents (945) also feature prominently, showing that not all high-frequency disasters are natural.
Biological disasters account for 924; geophysical and Climatological disasters had relatively fewer occurrences with 845 and 776, respectively, while extra-terrestrial disasters were the least recorded with only one event.
4. Top 6 Disaster Subtypes by Event Count

Road disasters record the highest number of events with 2,254, making them the most common disaster subtype in the dataset. Riverine flood ranked second with 2032 events, highlighting the significant impact of flooding in riverine and low-lying areas.
Tropical cyclone 1,444 and flood (1,436) rank next, showing that flooding and severe weather remain major disaster threats, while water-related (1,187) and Flash flood (763) make up the remainder while still representing a considerable number of disaster events.

5. Top 10 Disaster Type by Death Toll

Earthquakes recorded the highest death toll (796,385). Extreme temperature disasters ranked second with 352,756 deaths, followed by storms with 227,628 deaths. Floods and epidemics also contributed substantially to disaster-related fatalities with 142,402 and 125,606 respectively.
Water, road, and drought disasters recorded lower death tolls but still resulted in significant loss of lives with 53,180, 48,604, and 24,259, respectively.

6. Region by Death Toll

Asia had the largest share of disaster-related deaths (52.1%), indicating the highest mortality rate among all regions. Europe contributed 18.3% while the Americas had approximately 16.2% of total deaths.
Africa recorded 13.2% whereas Oceania had the lowest share at 0.2%.

7. Top 5 Disaster Types by Total Affected

Floods affected the highest number of people (1.883 billion), making them the most prominent disaster type. Drought ranked second, affecting approximately 1.771 billion people. Storms (932 million) were the third most impactful disaster type in terms of affected population. Earthquakes and Extreme Temperature events affected fewer people but still impacted millions, with 159 million and 134 million people, respectively.

8. Top 10 Countries by Death Toll

Haiti recorded the highest disaster-related death toll (241K). Indonesia and Myanmar ranked second and third with 198K and 146K, respectively. China, India and Pakistan also recorded high death tolls with 135K, 106K and 95K respectively.
Italy, the Russian Federation, Türkiye and Spain completed the top 10 countries having the lowest death toll with 74K, 63K, 58K and 43K respectively.

9. Disaster Subgroup Summary

Geophysical disasters recorded the highest number of deaths (798,527), largely due to earthquakes, and a sum of 1.66 billion, causing displacement of lives and properties.
Hydrological disasters have the highest disaster subgroup, impacting approximately 1.89 billion people, reflecting the widespread impact of floods and other water-related disasters, and the sum of the total deaths for this disaster subgroup are 165,521.
Climatological recorded total death of 27081 and affected 1.73 billion people, creating economic hardship.
Meteorological disasters also contributed significantly to both deaths and affected populations, with 58,384 total deaths and 1.06 billion affected population.
Biological disasters recorded 125,618 deaths and affected 15.9 million people, causing a significant increase in the healthcare sector.
Extra-terrestrial disasters recorded no deaths and had the lowest overall impact of 301,491 affected population.
Miscellaneous recorded 31,770 deaths and affected less than 1 million people. It recorded the least global disaster impact.

10. Top 5 Countries by Total Affected

China has the highest number of affected people with 1.77 billion. India records the second highest with 1146929499 while the United States of America records the lowest disaster impact of 10.9k.
Philippines, Bangladesh, and the United States of America completed the top five with 2.48 billion, 1.82 billion, and 1.09 billion, respectively.

11. Yearly Death Trend

Disaster-related deaths fluctuated significantly across the years, indicating variations in the severity and impact of disaster events. Deaths increased from 27,990 in 2000 to 33,997 in 2002, before rising sharply to 123,856 in 2003. 2004 recorded 255,034 deaths, one of the highest annual death tolls in the dataset, followed by a decline to 105,158 in 2005. Deaths decreased further in 2006 (39,737) and 2007 (30,069) before rising sharply again to 248,923 in 2008. 2009 recorded 22,924 deaths, but this was followed by the highest annual death toll of 336,900 in 2010. From 2011 to 2021, annual deaths remained relatively lower, ranging from 16,553 to 40,774, with moderate year-to-year fluctuations. Deaths increased again in 2022 (84,368) and 2023 (143,196) before declining to 88,271 in 2024. 2025 recorded 22,551 deaths, while 2026 recorded 3,537 deaths, the lowest in the dataset. The trend overall shows that disaster-related deaths were marked by periodic spikes, particularly in 2004, 2008, 2010, 2023, and 2024, rather than a steady increase or decrease over time.

12. Total Damage in Dollars ($) Trend

The total damage in dollars from 2000 to 2010 recorded $469 million to $152 million, respectively.
The most serious damage occurred in 2011, 2017, and 2024, with a total of $364128969, $326770569, and $2774055017, respectively. Years with lower economic losses may experience numerous disaster events.
The trend shows there were significant losses followed by a sharp increase. The repeated occurrence of high financial loss shows that preventive measures like flood protection speed up recovery. 2026 recorded the lowest economic disaster at approximately $7.62 million.

13. Yearly Disaster Event Trend

The yearly disaster event trend shows a fluctuating but generally declining pattern over the period. The highest number of events was in 2000 (869 events), followed by 2005 with 853 events and 2002 with 846 events. From 2006 to 2018, there was a steady decline from 758 events to 497 events, which is the lowest in the dataset. However, a slight resurgence was observed from 2020 with 515 events to 2023 with 612 events, before dropping to 540 in 2025. 2026 has 161 events. This suggests that overall disaster frequency is decreasing due to improved reporting and mitigation.

14. Total Affected Trend

The total number of people affected by disasters fluctuated considerably over the years, with several periods of exceptionally high impact. The number of affected people declined from approximately 174 million in 2000 to approximately 109 million in 2001, before increasing sharply to 659 million in 2002. Between 2003 and 2006, the affected population gradually declined from 255 million to 126 million. The total affected increased to 212 million in 2007, 221 million in 2008, and 260 million in 2010, despite a slight decline to 201 million in 2009. 2013 recorded the highest number of people affected, with 994 million, representing a significant spike compared to previous years. The number declined to 143 million in 2014 but rose again to 431 million in 2015. Another notable increase occurred in 2018, when 841 million people were affected, making it the second-highest year in the dataset. From 2019 to 2025, the affected population remained relatively stable, ranging between 103 million and 185 million, with moderate fluctuations. 2026 recorded 7 million affected people, the lowest value in the dataset, likely reflecting incomplete data for the year. The trend overall indicates that the number of people affected by disasters was characterized by periodic spikes, particularly in 2002, 2013, 2015, and 2018, rather than a consistent upward or downward trend.

10. Dashboards
    
10.1 Community Response Data Dashboard

10.2 Global Disaster Data Dashboard

11. Recommendations
    
11.1 Primary Data: Community Response Data

Develop a Location-Based Multi-Hazard Emergency Alert Platform: Since respondents experienced a wide range of emergencies including accidents, floods, medical emergencies, fires, theft, and security incidents, a single platform capable of delivering location-specific alerts for multiple emergency types should be developed instead of separate systems for individual hazards.
Integrate Official Emergency Agencies into the Alert System: As most respondents currently rely on friends, neighbours, WhatsApp, and Facebook for emergency information, the platform should enable residents to report emergencies, upload incident information, and verify reports while allowing emergency agencies to validate and disseminate accurate information. Government agencies, emergency responders, healthcare providers, and security services should be integrated into the platform to provide timely, verified, and reliable alerts.
Incorporate Privacy-Controlled Location Sharing: While most respondents are willing to grant location access, some expressed concerns, particularly for crime-related incidents such as theft. The platform should therefore include privacy features such as user-controlled location permissions, anonymous reporting, and transparent data protection policies to increase public trust. The government should implement robust data protection measures, provide transparent privacy policies, and allow users to control how their location information is shared. Building public confidence in data security will encourage wider adoption of digital emergency platforms.
Prioritize Accident and Road Safety Response Systems: Since accidents emerged as the most frequently reported emergency, government agencies, road safety authorities, and emergency service providers should prioritize accident detection and response mechanisms. Investments should include intelligent traffic monitoring systems, faster ambulance dispatch, road hazard reporting, and real-time traffic alerts to minimize casualties and improve emergency response times.
Strengthen Flood Early Warning and Disaster Preparedness: Flooding was identified as the second most common emergency experienced by respondents. Stakeholders should improve flood-forecasting capabilities by integrating weather-monitoring systems with community-based alert mechanisms. Local governments should also invest in drainage infrastructure, evacuation planning, and public awareness campaigns to reduce the impact of seasonal flooding.
Integrate Emergency Services into a Unified Response Network: The analysis highlights the need for stronger coordination among emergency response agencies. There's a need to integrate police services, fire departments, hospitals, ambulance services, and disaster management agencies into a unified emergency response network. A single emergency platform with one-click access to emergency contacts, live incident reporting, navigation assistance, and response tracking would significantly improve coordination and service delivery.
Support Hazard-Specific Notification Features: Different emergencies require different response actions. The platform should provide tailored alerts, including evacuation routes for floods and fires, nearby hospitals for medical emergencies, road diversions for accidents, and safety advisories for security-related incidents.
Prioritize Deployment in High-Risk Urban Areas: Since Lagos recorded the highest number of respondents across multiple emergency categories, implementation should begin in densely populated urban areas before expanding nationwide. The government should test emergency technologies, communication systems, and response strategies in Lagos before expanding to other states. Lessons learned during the pilot phase can guide nationwide implementation and improve operational efficiency.
Conduct Public Awareness and Digital Literacy Campaigns: To encourage widespread adoption, governments and emergency management agencies should educate citizens on the benefits of official emergency alert platforms, proper emergency reporting, and appropriate actions during different emergencies.
Ensure Comprehensive Coverage of Both Common and Rare Emergencies: Although accidents and floods were the most frequently reported emergencies, the platform should also support less common but high-impact incidents such as banditry, gun violence, missing persons, thunderstorms, and conflict situations to ensure an inclusive and resilient emergency communication system.

11.2 Secondary Data: Public EM-DAT Data

Global Disaster Overview: Disaster Trends - Country
Since floods account for the highest number of natural disasters (4,273 events), governments should prioritize investments in flood control infrastructure, improved drainage systems, river basin management, and floodplain zoning to reduce loss of life and property. In addition, with floods and storms making up over 42% of all natural disasters, countries should expand real-time weather monitoring, flood forecasting, and multi-channel public alert systems to provide communities with timely warnings before disasters occur.
Asia, particularly countries such as China, India, and those in Southeast Asia, should remain the primary focus for disaster risk reduction funding, preparedness programs, and resilience-building initiatives due to their disproportionately high disaster burden.
The dominance of hydrological and meteorological disasters highlights the need for climate adaptation measures, including resilient infrastructure, ecosystem restoration, sustainable urban planning, and improved water resource management to address increasing climate-related hazards.
Given that riverine floods and tropical cyclones are among the most common disaster subtypes, governments should strengthen coastal defenses, restore wetlands and mangroves, and enforce land-use regulations that minimize development in high-risk flood zones.
Since natural disasters affect 191 countries, international organizations and governments should increase collaboration in regular disaster preparedness education, evacuation drills, data sharing, technology transfer, and emergency response to improve global resilience, and community-based response programs should be expanded, particularly in flood- and cyclone-prone areas, to reduce casualties and improve emergency response effectiveness.
Global Disaster Overview: Disaster Subtype
Road accidents account for the highest number of disasters (206 events); the government should prioritize road safety through stricter enforcement of traffic regulations, regular vehicle inspections, improved road infrastructure, and public awareness campaigns on safe driving practices.
Transport-related disasters (road, water, and air) totaled 274 events; investments should be made in safer transportation systems. This includes maintaining roads and waterways, enforcing safety standards for commercial transport operators, and strengthening regulatory oversight.
Water transport accidents are the second most common disaster type (60 events). Authorities should enforce mandatory use of life jackets, improve vessel inspections, regulate passenger capacity, and provide safety training for boat operators, particularly in riverine communities.
The occurrence of explosions, collapses, and fires highlights the need for stricter occupational health and safety regulations, regular inspections of industrial facilities and construction sites, and stronger enforcement of building and fire safety codes.
Although transport disasters dominate, floods remain Nigeria's leading natural hazard. Investments in drainage infrastructure, flood forecasting, urban planning, and floodplain management can reduce the impact of seasonal flooding.
The frequency of epidemics and bacterial disease outbreaks indicates the need for stronger disease surveillance systems, improved sanitation, expanded vaccination programs where applicable, and rapid outbreak response mechanisms.
Disaster management resources should reflect Nigeria's unique risk profile by allocating greater funding to transport safety while maintaining preparedness for floods and disease outbreaks. This ensures interventions target the country's highest-impact hazards rather than relying solely on global disaster trends.
Emergency medical services, search and rescue teams, and disaster response agencies should receive additional funding, equipment, and training to improve response times and reduce fatalities from transport accidents, industrial incidents, and floods.
Disaster Impact: Disaster Trends - Country
As epidemics account for the highest death toll (13,823 deaths), Nigeria should prioritize disease surveillance, vaccination programs, laboratory capacity, public health education, and rapid outbreak response to reduce mortality from infectious diseases.
Transport-related disasters contribute significantly to fatalities, with road accidents causing 5,065 deaths and water and air transport accidents accounting for an additional 3,153 deaths. Strengthening road infrastructure, enforcing traffic laws, improving vehicle inspections, and enhancing transport safety regulations should be national priorities.
Drought affects the largest number of people (19 million), making long-term climate adaptation essential. Investments should focus on irrigation systems, drought-resistant crops, water conservation, and sustainable agricultural practices to improve food security and reduce vulnerability.
Floods are responsible for both high mortality (4,381 deaths) and widespread impact (17 million affected). The government should improve drainage infrastructure, strengthen flood forecasting and early warning systems, enforce land-use planning in flood-prone areas, and support community flood preparedness initiatives.
Fatalities from explosions, collapses, and fires indicate the need for stricter enforcement of occupational health and safety standards, routine inspections of industrial facilities and construction sites, and improved fire prevention measures.
Emergency response agencies should be equipped with modern rescue equipment, trained personnel, and well-coordinated response plans to reduce deaths and injuries during epidemics, transport accidents, floods, and industrial disasters.
Disaster management funding should be distributed according to Nigeria's risk profile. Greater investment should be directed toward public health, transport safety, drought resilience, and flood mitigation, as these hazards account for the largest numbers of deaths and affected populations.
Community awareness campaigns, emergency preparedness training, and local disaster response committees should be expanded to improve public readiness, particularly in regions vulnerable to droughts, floods, disease outbreaks, and transport-related incidents.
Developing an integrated national disaster information system will enable better tracking of deaths, affected populations, and hazard trends, supporting evidence-based policymaking and more effective disaster risk reduction strategies.

Disaster Impact: Disaster Subtype
Since earthquakes account for the highest number of deaths (796,385), countries in seismically active regions should enforce earthquake-resistant building codes, retrofit critical infrastructure, expand seismic monitoring, and conduct regular public preparedness and evacuation drills.
Floods affect the largest number of people globally (1.88 billion). Governments should invest in flood control infrastructure, river basin management, improved drainage systems, floodplain zoning, and early warning systems to reduce both human and economic losses.
With drought affecting over 1.71 billion people, countries should strengthen water resource management through irrigation systems, rainwater harvesting, drought-resistant crops, and sustainable agricultural practices to improve food and food security.
Meteorological disasters, including storms and extreme temperatures, contribute substantially to both deaths and affected populations. Expanding weather forecasting capabilities, heatwave action plans, cyclone warning systems, and public alert mechanisms can significantly reduce disaster impacts.
Asia accounts for more than half (52.3%) of global natural disaster deaths and contains several of the most affected countries. Governments and international partners should prioritize investments in resilient infrastructure, disaster preparedness, and climate adaptation across the region.
Countries such as Haiti, Indonesia, Myanmar, China, India, and Pakistan should receive continued investment in disaster risk reduction, emergency preparedness, and resilient recovery programs due to their consistently high mortality and exposure to multiple natural hazards.
Disaster management plans should reflect the differing impacts of hazards. Earthquake strategies should focus on reducing mortality through resilient infrastructure, while flood and drought strategies should emphasize protecting livelihoods, reducing displacement, and safeguarding critical services because of their much larger affected populations.

Disaster Trend: Country
Conduct detailed post-disaster assessments of years with exceptional impacts, particularly 2021 (highest deaths) and 2022 (highest damages and affected population), to identify the factors that contributed to these spikes and incorporate lessons learned into future disaster management plans.
Although the number of disaster events has generally declined over time, the severity of impacts has increased in certain years. Disaster management agencies should measure success using indicators such as deaths, affected populations, and economic losses rather than relying solely on the number of recorded events.
The sharp spikes in mortality, damages, and affected populations suggest that rare but severe disasters pose a significant risk. Emergency preparedness plans should therefore include surge capacity for healthcare, emergency shelters, relief logistics, and recovery financing.
The irregular pattern of recorded economic damages indicates possible gaps in damage assessment and reporting. Establishing standardized disaster loss accounting systems will improve the accuracy of economic impact estimates and support better resource planning.
Historical trend analysis should be integrated into forecasting models to identify emerging risk patterns and support proactive decision-making. Using trend data can help authorities anticipate periods of elevated risk and deploy preventive measures in advance.
The substantial increase in affected populations and economic losses during peak years highlights the need for comprehensive recovery frameworks that restore essential services, protect livelihoods, and improve the resilience of critical infrastructure after major disasters.
Disaster trends should be reviewed regularly to evaluate whether existing mitigation measures are reducing not only the frequency of disasters but also their human and economic consequences, enabling continuous improvement of national disaster risk management policies.
Disaster Trend: Subtype
The sharp spikes in deaths, affected populations, and economic losses indicate that a small number of catastrophic disasters account for a disproportionate share of global impacts. Disaster management strategies should therefore be designed to handle extreme events rather than average annual conditions.
Recurrent peaks in economic losses demonstrate the need for sustained investment in resilient infrastructure that can withstand increasingly severe natural hazards and reduce long-term recovery costs.
Governments and disaster management agencies should routinely analyze historical disaster trends to identify recurring periods of heightened risk and use these insights to improve preparedness, resource allocation, and policy development.
Consistent and standardized reporting of disaster deaths, damages, and affected populations will improve trend analysis, facilitate international comparisons, and support more evidence-based disaster risk reduction strategies.
The recurring peaks in economic damages highlight the importance of establishing dedicated disaster recovery funds, contingency financing mechanisms, and resilient budgeting practices to ensure rapid recovery after major disasters.
Although the annual number of disasters remains relatively stable over much of the study period, the severity of their impacts varies considerably. Disaster risk reduction efforts should therefore prioritize minimizing fatalities, economic losses, and population disruption rather than focusing solely on reducing event counts.
Because natural disasters increasingly have cross-border humanitarian and economic consequences, countries should strengthen international cooperation in disaster monitoring, forecasting, research, and coordinated emergency response to improve global resilience.

12. Limitations
    
12.1 Data-Related Limitations
Primary Dataset (Community Response Data)
Small Sample Size: The survey captured responses from only 65 participants, which is insufficient to represent the diverse demographic, geographic, and socio-economic characteristics of Nigeria's estimated 200+ million population. Statistical generalizations from this dataset may not accurately reflect community safety experiences nationwide.
Geographic Concentration Bias: Lagos accounted for 27.7% of all respondents (18 out of 65), creating an urban-centric bias. Communities in rural areas, northern states, and conflict-prone regions such as Borno, Zamfara, and Kaduna are significantly underrepresented, limiting the platform's applicability across Nigeria's diverse emergency landscapes.
Gender Imbalance: Male respondents (60%) outnumbered female respondents (40%), potentially skewing insights toward male safety experiences and perceptions. Women often face distinct emergency vulnerabilities, including gender-based violence during disasters, which may be underrepresented in the analysis.
Self-Reported Data Limitations: All survey responses relied on self-reporting, introducing potential recall bias, social desirability bias, and subjective interpretation of experiences. Respondents may have exaggerated, underreported, or misremembered emergency incidents.
Loss of Granularity in Reliability Scoring: The 1-10 reliability scale was collapsed into binary categories (Reliable/Not Reliable), losing valuable nuance. A rating of 6 was treated the same as 10, while ratings of 5 and below were grouped with missing responses, potentially misclassifying moderately reliable sources.
Loss of Multi-Emergency Data: The emergency type field was reduced to the first listed value from responses with multiple selections (e.g., "Accident; Thief; Medical Emergency; Fire" became just "Accident"). This transformation eliminated 23 co-occurrence records, losing critical insights about compound emergencies where multiple hazards occur simultaneously.
Missing Age Data: Twelve respondents (18.5%) provided invalid age entries that were cleared to blank, reducing the utility of age-based demographic analysis and preventing age-stratified emergency response recommendations.
Unstandardized Geographic Data: City names remain inconsistent free-text entries (e.g., "Lagos" vs "Ajah, Lagos" vs "Ikorodu, Lagos"), making precise geospatial analysis and location-based alert planning challenging without additional data cleaning and geocoding efforts.
Secondary Dataset (EM-DAT)
Incomplete Date Records: Less than 10% of records contained invalid date entries where end dates preceded start dates or contained missing date information. These records cannot be used for duration-based analyses, reducing the temporal analysis sample size.
Missing Financial Data: Numerous columns, including reconstruction costs, insured damage, and total damage, contained extensive gaps, resulting in their removal during preprocessing. This limits economic impact analysis and prevents comprehensive cost-benefit assessments of disaster mitigation investments.
Aggregated Data Limitations: The dataset operates at the country level, without subnational or community-level disaggregation. This prevents localized analysis, which is essential for community-specific safety alert deployment planning.
Reporting Inconsistencies: Disaster reporting standards vary significantly across countries and time periods. Developed nations generally maintain more comprehensive reporting than developing nations, potentially underrepresenting disaster impacts in Africa, Southeast Asia, and Latin America.
Data Censoring for 2026: The dataset contains only 161 events for 2026, representing incomplete annual data. This censoring affects year-over-year trend comparisons and may produce misleading conclusions about declining disaster frequency.
Reliance on International Reporting: The dataset depends on international disaster declarations and reporting, meaning localized, unreported, or small-scale emergencies that communities actually experience may be absent from the analysis.

12.2 Methodological Limitations
Single-Country Primary Data Focus: The community response dataset exclusively sampled Nigerian citizens, limiting the platform's applicability to Nigerian emergency contexts. Emergency types, communication preferences, and trust patterns may differ substantially in other countries.
Cross-Sectional Design: Both datasets are cross-sectional snapshots rather than longitudinal studies. They cannot capture changes in emergency experiences over time, seasonal variations, or the evolving nature of disaster risks.
Data Cleaning Subjectivity: 
Several data cleaning decisions involved subjective judgment, including:
Gender imputation (filling one blank gender as "Male")
Emergency type reduction (keeping only first listed value)
Manual coding of unstructured responses ("A war between my community" → "War")
Handling of malformed free-text responses
Duration Calculation Constraints: Event duration could not be reliably calculated for records with missing or invalid dates, representing a gap in temporal analysis capabilities.
No Formal Hypothesis Testing: The analysis primarily employed descriptive statistics and visualizations without inferential statistical testing. Statistical significance, confidence intervals, and correlation strengths were not formally assessed.
Sampling Methodology Unknown: The survey collection methodology, including sampling strategy, recruitment channels, and inclusion/exclusion criteria, lacks detailed documentation, limiting the ability to assess selection bias and sample representativeness.

12.3 Technical and System Limitations
No Actual Platform Deployment: This report presents findings and recommendations but has not deployed or tested a live Community Safety Alert Platform. The feasibility, user adoption, technical performance, and real-world effectiveness remain unvalidated.
Platform Scalability Assumptions: While dashboard visualizations were developed for desktop viewing, the actual platform's ability to scale to millions of concurrent users, maintain sub-second notification delivery, and function across varying network conditions (2G/3G/4G) across Nigeria remains unproven.
Location-Based Alert Accuracy: The recommendation for location-based alerts assumes GPS accuracy and continuous location availability. In reality, GPS drift, indoor signal loss, battery constraints, and user privacy settings may degrade location-based notification effectiveness.
Integration Complexity: Recommendations to integrate multiple emergency agencies (police, fire, hospitals, security services) assume these agencies have compatible systems, data-sharing agreements, and willingness to participate, none of which have been confirmed.
Privacy and Security Risks: Location-based alert systems create significant privacy and security risks, including potential surveillance, data breaches, stalking risks, and government misuse. While privacy controls were recommended, actual implementation challenges remain substantial.
Verification Process Ambiguity: The recommendation for "verified safety alerts" does not specify how verification would be practically accomplished at scale, who verifies, what constitutes verification, how verification timeliness would be maintained, and what liability protections apply.
No Cost-Benefit Analysis: The report does not include detailed implementation costs, maintenance requirements, staffing needs, infrastructure requirements, or return-on-investment calculations.
No Performance Metrics Defined: Success criteria (e.g., response time improvements, fatality reduction percentages, user engagement targets) are not quantitatively defined, making it difficult to evaluate the platform's effectiveness post-deployment.
13.4 Generalizability Limitations
Nigerian Context Specificity: Primary data findings reflect Nigerian emergency communication patterns, where informal networks dominate. These findings may not generalize to countries with established national emergency alert systems, different cultural contexts, or varying levels of digital trust.
Global Disaster Biases: EM-DAT analysis emphasizes large-scale natural disasters, whereas communities more frequently experience small-scale, localized emergencies (e.g., road accidents, theft, localized fires). The secondary dataset may overrepresent catastrophic events while underrepresenting everyday safety concerns.
Economic Development Correlation: Disaster reporting completeness correlates with national income levels. High-income countries report more granular data, while lower-income countries show greater data gaps, potentially creating biased comparisons.
Temporal Scope: EM-DAT coverage from 2000-2026 may not reflect future disaster patterns, particularly given climate change accelerating flood, storm, and extreme temperature events.

13. My Contribution
SafeReach was built by a twenty-person Data Analytics Team organized into four sequential sub-teams: Team A (data cleaning and documentation), Team B (pre-analysis and dashboard development), Team C (in-analysis and post-analysis), and Team D (recommendations and technical report drafting), following shared data-gathering and review stages involving the whole team.
I held two distinct roles on this project.

13.1 Team Lead, Data Analytics Team
As Team Lead, I coordinated the nineteen-member Data Analytics Team across its full timeline, from data gathering through to final delivery, and was responsible for compiling the final technical report from the outputs produced by Teams A through D during the designated compilation stage. This compilation role involved organizing, integrating, and preparing the combined outputs of all four sub-teams into a single coherent report.

13.2 Member, Team C: In-Analysis and Post-Analysis
I was also a named member of the five-person Team C, responsible for the in-analysis and post-analysis stage of the project, covering the exploratory and in-depth analysis of both the primary and secondary datasets and the translation of that analysis into insights. Team C's stage ran from July 19 to July 20.

13.3 What Was Not My Individual Work
Data collection and review (all team members), data cleaning (Team A), pre-analysis question framing and dashboard construction (Team B), and recommendations and report drafting (Team D) were the responsibility of other named teammates, listed in the project's team roster. This report presents their work as part of the overall project context so that a reader understands the full SafeReach analytics effort, without attributing their individual contributions to me.


14. Conclusion
    
14.1 Summary of Findings
This technical report analyzed two datasets to inform the development of a location-based Community Safety Alert Platform for Nigeria. The primary survey of 65 Nigerian citizens revealed that friends and neighbours (63.1%) remain the dominant source of emergency information, while 83% of respondents expressed willingness to use a verified safety alert platform. Road accidents and flooding emerged as the most frequently experienced emergencies, with Lagos showing the highest concentration of safety concerns.
The EM-DAT global disaster analysis confirmed that floods (4,273 events) and storms (2,877 events) are the most frequent disasters worldwide, with Asia bearing 52.1% of global disaster deaths. For Nigeria specifically, transport accidents, floods, and epidemics pose the greatest threats to life and property.

14.2 Key Implications
The findings validate strong community demand for a trusted, location-based emergency alert system. The current reliance on informal communication networks creates vulnerability to misinformation and delayed emergency response. A platform that integrates community reporting with official verification, delivers location-specific alerts, and supports multiple emergency types would address this critical gap.

14.3 Recommendations
Develop a location-based multi-hazard alert platform prioritizing accidents, floods, and medical emergencies.
Integrate official emergency agencies to ensure verified, timely information dissemination.
Pilot deployment in Lagos before expanding nationwide.
Incorporate privacy controls to address location-sharing concerns.
Strengthen flood and road safety infrastructure as complementary measures.

14.4 Conclusion
This study establishes a strong evidence base for deploying a Community Safety Alert Platform in Nigeria. Communities are ready, the need is urgent, and the technology is available. The platform has the potential to reduce misinformation, accelerate emergency response, and ultimately save lives. The next step is transitioning from research to implementation, developing a prototype, piloting in Lagos, and scaling for national impact.

References: https://doc.emdat.be/


