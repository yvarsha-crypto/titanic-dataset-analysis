# Explore a Titanic Dataset with Pandas

• Explored the Titanic dataset using pandas, groupby and descriptive statistics
• Identified missing data and survival patterns by class and sex.

# Relationships between the numerical columns

• Pclass & Fare (-0.55): Higher classes (1st class) had significantly higher ticket prices.
• SibSp & Parch (+0.41): Passengers with siblings/spouses often traveled with parents/children too (families boarded together).
• Pclass & Age (-0.37): Higher-class passengers tended to be older, while 3rd-class passengers were younger.
• Pclass & Survived (-0.34): Higher-class passengers had a better survival rate.
• Fare & Survived (+0.26): Passengers who paid higher fares were more likely to survive.

# No of passengers survived who were boarded at differnt port

* The graph shows that the highest survived people belong to the port "S" (Southampton).
* The least survived people are from the port "Q" (Queenstown).

# Survival rates by passenger class

-- using above data we can observe that the people who are belonged to the 3rd class has the highest survived rate when compared with other classes.

-- Also can interpret that in all the 3 classess the survival of male passengers is high compared with the female passengers.

### Week 2 Analysis
# Exploratory Analysis
-- removing the cabin column - due to more cells are empty and for a single person there will be assigned only one cabin(for present analysis it may have less preference).

-- filling missing values of age with median.

-- filling the embarked values with most common values i.e., using mode.

-- counting and removing duplicate data.

-- checking the null values.

-- creating new feature's called family_size and is_alone.

-- using pandas.get_dummies() to convert categorical columns into numerical columns and adding age_group

## plotting boxplot of fare

** By plotting the box plot I had observed that there are outliers.

** For handling this outlier I would remove the max outlier and replace it with mean or median because it can lead the model or the prediction in wrong direction.

** There are some other outliers but it was not large as previous outlier so I think it is better to keep them.

## plotting bar graph for the age_group

** In the above graph we can observe that the adult's are more members present in the titanic ship.

** After adults the teens are more compared to child and senior's

## The survival rate of different age groups

** using the above graph we can interpret that the survival rate of the children is more compared to other age groups.

## week-3
### Observations of above graph regarding the selection of the model 

* By seeing the above graph all the 3 models have somewhat similar accuracy, precision, recall values but when closely observe I think the random forest algorithm after tuning using GridsearchCV has performed better.

## Internship

This project was built during the remote [data science internship](https://www.skill-me-intern.in/internships/data-science?utm_source=github&utm_medium=readme&utm_campaign=project_readme) at [SkillMe](https://www.skill-me-intern.in/?utm_source=github&utm_medium=readme). Each weekly milestone was reviewed and approved by the SkillMe team.

[![SkillMe data science internship](https://img.shields.io/static/v1?label=SkillMe&message=data%20science%20internship&color=4f46e5)](https://www.skill-me-intern.in/portfolio.html?student_id=2877)

Verified Proof of Work: https://www.skill-me-intern.in/portfolio.html?student_id=2877 
