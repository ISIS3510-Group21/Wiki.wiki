# Problem Description

# Solution Description

# Description with PAS structure

# Context Canvas

# Description of Personas

## Prospective Persona
## Analytics Persona

# Empathy Maps

# Business Quesitons
![BQs](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%201/Adjustments/Business%20Questions.png)

## **Type 1 Question**

- Is the average loading time of the main catalog for 80% of devices less than 2 seconds?

**Justification:** This question belongs to type 1 because it measures the application's performance in terms of loading speed. It is directly related to technical metrics, specifically statistics related to the device. It serves to identify performance issues and ensure the stability of the app. This question would help make decisions regarding whether to prioritize frontend/backend performance improvements, invest in infrastructure, or provide special support for certain types of devices.

- Is the average loading time of the map section less than 5 seconds, for 80% of the devices?

**Justification**: This question is Type 1 because it is about the performance of the app (more specifically, a feature of it). In this case, we are interested in knowing how long the map section feature is taking to load its content, which is directly related to technical metrics that will help us to know if there is any issue or bug in this part. As well, it will be useful for making decisions related to infrastructure or the use of external services to improve or maintain the performance of this specific feature of the app. 

## **Type 2 Questions**

- Which filters are used most often by users?

**Justification:** This question belongs to Type 2 because it directly involves the user's context by analyzing how they use filters in their search, although it does not require sensitive personal information. It is related to the interactions that users perform within the application and is answered with internal system data that could even be supplemented with external information. In addition, the results can be presented to the user in the form of featured filters, a main catalog reorganized according to the filters most frequently consulted by the user, and notifications of new listings that match their preferences, in order to guide them toward a faster and more efficient experience when finding housing.

- What tags to describe the type of housing do users spend the most time in?

**Justification:** This is classified as Type 2 because it takes into account the user's browsing context. The question is directly related to their interaction when consulting the tags that describe the different types of housing, and the necessary data comes from the application itself, although it could be enriched with external information, such as real estate market demand. The results can improve the user experience by notifying them of new housing listings that match the identified tags, helping to guide them toward more relevant options that suit their interests.

- What is the time slot in which users schedule the most appointments to visit homes?

**Justification:** This question is Type 2 because it focuses on the users’ context by identifying the hours in which they usually schedule visits. It is related to direct interaction within the app, particularly with the appointment scheduling feature, and it relies on internal information that could be complemented with external data such as academic calendars. The results can be communicated through reminders or notifications, helping users schedule their visits at the most convenient times.

- Which neighborhoods are most frequently consulted by users?

**Justification:** It is considered Type 2 because it is linked to users' search context, specifically to the areas of the city they consult most frequently. It is directly related to their interactions in the application and uses internal query data that could be enriched with external information such as average prices or safety indices. The result can be presented in the form of notifications and recommendations of popular neighborhoods to tenants so they can make decisions about their posts on the app and evaluate the suitability of their homes.

## **Type 3 Questions**

- How many users click to go to the forum section?

**Justification:** This question is classified as Type 3 because it evaluates the adoption and relevance of a specific feature within the app—the forum section. By knowing how many users interact with it, the business can decide whether it is worth maintaining, improving, or removing. If the forum receives high engagement, resources can be invested to expand its functionality. On the other hand, if usage is low, the company may choose to redesign it to increase visibility or eliminate it to save maintenance costs.

- How many owners confirm the user arrived to the scheduled visit?

**Justification:** This question belongs to Type 3 because it assesses the effectiveness of the visit confirmation functionality. By analyzing how often owners validate that a user actually attended a scheduled visit, the business can make decisions about whether this process is working as intended. Depending on the results, it might be necessary to implement improvements such as automated reminders, a digital check-in system, or incentive mechanisms for owners to confirm attendance.

- Which feature do users interact with the least?

**Justification:** This is a Type 3 question because it helps identify features within the app that have low user engagement. With this insight, the business can make strategic decisions, such as eliminating underused features to reduce development and maintenance costs, redesigning them to improve visibility, or replacing them with alternatives that add greater value to users. In this way, the app can be continuously optimized by focusing resources on features that are most relevant and impactful for the user base.

- How many users click on the search by map section per day?

**Justification:**  This is a type 3 question because it is directly related to the ‘search by map’ feature. By knowing how many users click to use this feature, we can get a clue about whether the users are actually using it or not. If we find that users are actually using this feature, we will know it is worth keeping. Otherwise, we can formulate a hypothesis as to why it is not being used, allowing us to consider updating or removing it. Maybe for us it is obvious that this feature should exist, but reality can be different, so it is better to confirm. 

## **Type 4 Question**

- How many users click to go to the forum section?

**Justification:** This question is classified as Type 4 because it focuses on how the business can generate value from its data beyond the app’s direct functionality. By grouping users according to their nationality and analyzing the neighborhoods where they schedule visits, we can obtain insights that may be useful for third parties, such as universities, or local service providers. This information could support targeted marketing campaigns, or collaborations with businesses interested in serving international students. In this way, the data collected by the app not only improves internal knowledge but also becomes a potential source of revenue and strategic alliances.

- In which neighborhoods have owners rented more properties to users of a certain nationality?

**Justification:** This is a Type 4 question because it relies on data about how users interact with the app and their behavioral patterns. In addition, the insights derived from this question can be valuable to third parties. By identifying the neighborhoods where owners have rented the most properties to users of a specific nationality, institutions such as universities or government agencies can design targeted initiatives and strategies. These may include audience-specific programs, awareness campaigns, or collaborations with other entities based on the insights obtained**.**

## **Type * Question**

- How many users, grouped by nationality, schedule their visit to a specific neighborhood?

**Justification:** This question is considered Type * because it overlaps with several categories. From a features analysis perspective (Type 3), it may reveal whether new functionalities are needed to accelerate the rental process, such as better search filters, improved visibility for listings, or enhanced notification systems. From a data benefits perspective (Type 4), the results can provide valuable market insights about demand, which can be offered to property owners, real estate agencies, or partner organizations. Therefore, this question combines multiple dimensions, making it useful for both product improvement and business opportunities.

- Which category of housing do users of a specific nationality prefer?

**Justification**: This is a Type * question because it incorporates elements from various categories of analysis. First, it requires internal behavioral data from the app; in this case, the housing choices made by users grouped by nationality. This allows us to give users recommendations of houses that people of the same nationality prefer (type 2 question). On the other hand, the results may be of interest to external entities, such as universities, governments, or housing agencies. These entities could use the insights to design targeted housing initiatives or community programs (Type 4 question). Thus, the question integrates internal and external data perspectives, and the outcomes can be shared with third parties.


# VD Map
![vd map](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%201/Adjustments/VD%20Diagram.png)


# Functional Scenarios

### Foreign Student from Colombia (Esteban)
- As a new student, I want to create my profile in the app by entering my name, degree program, university, and budget range so that the system can show me housing options that suit my situation.
- I, Esteban, as a student who has just arrived in Bogotá from another city, want to open the WellHome app on my first day of university to search for housing near the campus, to find options less than a 20-minute walk from the university and in the price range of 600,000 to 800,000 COP.
- I, Esteban, as a student who has already set up my search filters, want to receive a notification on my cell phone when a new apartment appears in the app that meets my price range and distance, so I don't miss the opportunity to check it out in time.

### Student living far away (Borreguito)
- I, Borreguito, as a student interested in moving to Chapinero, want to go into detail about a housing ad within the app, to see photos, price, included services, and rules of coexistence, and thus decide if that option suits my needs.
- I, Borreguito, as a student who is unsure about an option, want to read reviews from other users who have lived in that property to get a clearer idea of the real experience there.
- I, Borreguito, as a student who is evaluating several alternatives, want to save three property listings in my favorites section so that I can easily compare them in terms of price, location, and rules of coexistence before making a decision.

### Exchange Student (Alexander)
- I, Alexander, as a foreign exchange student, want to be able to translate the description of a property published in Spanish into English, so that I can better understand the conditions and avoid making mistakes when renting.
- I, Alexander, want to schedule a visit to a room I found on the app, so that I can see the place on Saturday at 10:00 a.m. and feel more confident before renting.
- I, Alexander, as a student who scheduled an appointment, want to receive a notification the day before reminding me of the time and place of the visit, so I don't forget and can better organize my schedule.

### Looking for a roommate (Petunia)
- As a student looking to share accommodation, I want to check how compatible I am with a potential roommate I found on the app, to confirm whether we share similar habits and lifestyles, and thus make a better decision about who to live with.
- I, Petunia, as a student who has already found an apartment in Bogotá, want to use the WellHome app forum to write a comment about my experience looking for housing and living with roommates, so that other students arriving in the city can read my advice and make better decisions.

### Owner (Pablo)
- I, Pablo, as the owner of an apartment in Teusaquillo, want to create a profile on the app as a landlord so that I can manage my listings and schedule visits with interested students.
- I, Pablo, as the owner of an apartment in Teusaquillo, want to post an available room on the app with photos, a price of 1,200,000 COP, and a description so that interested students can see it and contact me easily.
- I, Pablo, as a landlord with published listings, want to see statistics on the effectiveness of my publications so that I can evaluate and improve the conditions of the housing I offer.



# Quality Scenarios


