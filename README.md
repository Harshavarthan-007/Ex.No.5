# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

## AI Tools Required:
1. ChatGPT
2. Google Gemini
3. Web browser
4. Text editor or MS Word

## 1. PROJECT TITLE

**Hemo – Smart Blood Donation and Emergency Alert System**

## 2. PROJECT PROBLEM STATEMENT

During medical emergencies, patients may require blood immediately. Finding suitable blood donors within a particular location can be difficult and time-consuming. Traditional methods of contacting donors through phone calls and social media may cause delays.

The Hemo application aims to solve this problem by connecting blood donors with people who need blood. It allows users to register, select their blood group, provide their location, and receive emergency blood donation alerts.

The system should identify suitable donors based on blood group and location and send notifications until the required blood donation target is met.

## 3. SELECTED ENGINEERING SCENARIO

**Scenario: Finding Nearby Blood Donors During an Emergency**

A patient requires B+ blood at a hospital. The system must identify registered B+ donors within a selected distance and send emergency notifications to them.

The system should consider:
- Donor blood group.
- Donor location.
- Distance between donor and hospital.
- Donor availability.
- Emergency notification.
- Donor response status.

## 4. BASE PROMPT (NAÏVE PROMPT)

A base prompt describes the engineering problem in simple words without providing detailed instructions or constraints.

**Prompt:**

"Create a blood donation application that helps patients find nearby blood donors during emergencies."

**Sample AI Output:**

A blood donation application can connect patients with donors who are willing to donate blood. Users can register by providing their name, blood group, and location. When a patient needs blood, the application can search for donors with a matching blood group and notify them about the emergency.

**Observation:**

The AI provides a general idea of the application. However, the response does not explain the complete system architecture, donor matching process, location filtering, or notification mechanism.

## 5. IMPROVED PROMPTS USING DIFFERENT TECHNIQUES

### Technique 1 – Straightforward Prompt

**Explanation:**

A straightforward prompt gives the AI a direct instruction about the task. It clearly describes what the system should do.

**Prompt:**

"Design a smart blood donation application called Hemo. The application should allow users to register as blood donors by providing their name, blood group, phone number, and location. When a patient requires blood, the system should identify nearby donors with the required blood group and send emergency notifications. Explain the main features and working process."

**Sample AI Output:**

The Hemo application can be developed with the following features:

1. User Registration: Donors and patients can create accounts.
2. Donor Profile: Donors can provide their blood group and location.
3. Blood Group Selection: Patients can select the required blood group.
4. Donor Matching: The system identifies donors with the required blood group.
5. Location Filtering: Nearby donors are identified using location services.
6. Emergency Alerts: Notifications are sent to matching donors.
7. Response Tracking: The system records donor responses.

**Observation:**

The straightforward prompt produces a more relevant response than the naïve prompt. It identifies the main application features and explains the basic working process.

### Technique 2 – Role-Based Prompting

**Explanation:**

Role-based prompting assigns a specific professional role to the AI. This helps generate responses from the perspective of a person with relevant technical knowledge.

**Prompt:**

"Act as a senior full-stack software developer with experience in healthcare applications. Design the Hemo blood donation application. Explain the frontend, backend, database, donor matching algorithm, location-based search, and emergency notification system. Suggest a suitable technology stack and explain how the modules communicate with each other."

**Sample AI Output:**

As a full-stack developer, I recommend the following architecture:

**Frontend:**
- React.js for building the user interface.
- Registration and login pages.
- Donor search and emergency request pages.

**Backend:**
- Node.js and Express.js for handling application requests.
- REST APIs for communication between frontend and backend.

**Database:**
- MongoDB for storing user profiles, donor details, and emergency requests.

**Donor Matching:**
- Compare the required blood group with registered donor blood groups.
- Filter eligible donors based on location.
- Check donor availability before sending alerts.

**Notification System:**
- Use a notification service to alert matching donors.
- Update the emergency request when donors respond.

**Observation:**

The role-based prompt generates a more technical response. It provides a suitable technology stack and explains the major software components required to develop the application.

### Technique 3 – Context-Based Prompting

**Explanation:**

Context-based prompting provides background information about the problem before asking the AI to generate a solution. It helps the AI understand the actual project requirements.

**Prompt:**

"In our Hemo blood donation project, patients sometimes struggle to find nearby donors during emergencies. The application will be used by hospitals and individuals. Donors register with their blood group, contact details, and location. When a patient creates an emergency request, the system must identify suitable donors nearby and notify them. Suggest an effective solution for this problem, considering donor matching, location accuracy, privacy, and notification delivery."

**Sample AI Output:**

The Hemo application can use a location-based donor matching system.

1. Collect the patient's required blood group and hospital location.
2. Retrieve eligible donor profiles from the database.
3. Filter donors based on blood group compatibility.
4. Calculate the distance between donors and the hospital.
5. Check donor availability and eligibility.
6. Send emergency notifications to suitable donors.
7. Allow donors to accept or decline the request.
8. Update the request status based on donor responses.

The system should protect personal information and share donor contact details only when appropriate consent and privacy rules allow it.

**Observation:**

The context-based prompt provides a solution that is closely related to the actual project requirements. It also considers privacy and donor availability.

### Technique 4 – Constraint-Based Prompting

**Explanation:**

Constraint-based prompting gives the AI specific conditions and limitations that must be followed while generating a solution.

**Prompt:**

"Design the donor matching module for the Hemo application under the following constraints:

- Match donors based on compatible blood groups.
- Prioritize donors within 10 km of the hospital.
- Consider only donors who have marked themselves as available.
- Do not expose donor phone numbers publicly.
- Avoid sending repeated notifications to the same donor for the same request.
- Explain the algorithm using simple steps and suggest a suitable database structure."

**Sample AI Output:**

The donor matching module can follow this process:

1. Receive the emergency request containing the required blood group and hospital location.
2. Retrieve donors who have registered in the system.
3. Filter donors based on compatible blood groups.
4. Check whether donors have marked themselves as available.
5. Calculate the distance between the donor and hospital.
6. Select donors located within 10 km.
7. Remove donors who have already received the same request.
8. Send notifications to the remaining eligible donors.
9. Record the notification and response status.

**Important Consideration:**

Blood compatibility must follow medically validated rules, including component type and patient-specific requirements. The system should not assume that matching ABO and Rh labels alone guarantee clinical suitability. Hospital or blood-bank staff must verify compatibility.

**Observation:**

The constraint-based prompt produces a more specific solution. It reduces unnecessary features and makes the proposed system closer to the actual project requirements.

### Technique 5 – Output Format Prompting

**Explanation:**

Output format prompting instructs the AI to present its response in a particular structure, such as a table, numbered list, or flowchart. It improves readability and makes technical information easier to understand.

**Prompt:**

"Explain the working process of the Hemo blood donation application in a table with the following columns: Step Number, Process, Input, System Action, and Output. Include user registration, emergency request, donor matching, location filtering, notification, and donor response."

**Sample AI Output:**

| Step Number | Process | Input | System Action | Output |
|---|---|---|---|---|
| 1 | User Registration | User details | Store user information | Registered account |
| 2 | Emergency Request | Blood group and hospital location | Create request | Emergency request ID |
| 3 | Donor Matching | Required blood group | Find compatible donor candidates | Matching donor list |
| 4 | Location Filtering | Donor and hospital locations | Calculate distance | Nearby donor list |
| 5 | Notification | Eligible donor details | Send emergency alerts | Notifications delivered |
| 6 | Donor Response | Accept or decline | Update request status | Response recorded |

**Observation:**

The output format prompt generates an organized table that clearly explains the system workflow. It is useful for project documentation and presentations.

## 6. COMPARISON OF NAÏVE AND IMPROVED PROMPTS

| Evaluation Criteria | Naïve Prompt | Improved Prompts |
|---|---|---|
| Relevance | Provides a general application idea. | Focuses on the actual Hemo project. |
| Accuracy | May miss important requirements. | Includes specific system conditions. |
| Completeness | Covers only basic features. | Explains modules and workflow in greater detail. |
| Clarity | Gives a broad explanation. | Provides structured and specific instructions. |
| Feasibility | Does not specify implementation details. | Suggests technologies and implementation steps. |
| Usefulness | Suitable for initial brainstorming. | More useful for project development. |

## 7. EVALUATION TABLE

The following scores are illustrative sample evaluations. They should be replaced with actual observations after testing the prompts.

Scoring scale:
- 1 – Poor
- 2 – Fair
- 3 – Average
- 4 – Good
- 5 – Excellent

| Prompt Type | Relevance | Accuracy | Completeness | Clarity | Feasibility | Total / 25 |
|---|---:|---:|---:|---:|---:|---:|
| Naïve Prompt | 3 | 3 | 2 | 3 | 2 | 13 |
| Straightforward Prompt | 4 | 4 | 3 | 4 | 3 | 18 |
| Role-Based Prompt | 4 | 4 | 5 | 4 | 4 | 21 |
| Context-Based Prompt | 5 | 4 | 5 | 4 | 4 | 22 |
| Constraint-Based Prompt | 5 | 5 | 5 | 5 | 5 | 25 |
| Output Format Prompt | 4 | 4 | 4 | 5 | 4 | 21 |

## 8. ANALYSIS AND OBSERVATIONS

The experiment shows that the quality of AI-generated responses changes based on the clarity and structure of the prompt.

1. The naïve prompt generates a basic description of the application but does not provide detailed implementation guidance.
2. The straightforward prompt improves the response by clearly explaining the application's main requirements.
3. The role-based prompt generates technical suggestions from the perspective of a software developer.
4. The context-based prompt helps the AI understand the real-world problem and provide a more relevant solution.
5. The constraint-based prompt produces a specific solution by considering distance, donor availability, privacy, and repeated notifications.
6. The output format prompt makes the generated response easier to read and include in project documentation.

**Does ChatGPT consistently provide better results with improved prompts?**

In this sample evaluation, improved prompts generally produce more relevant and complete responses than the naïve prompt. However, this does not mean that every improved prompt is always better. A simple prompt may work equally well for a basic question, while a detailed prompt is more useful for complex engineering problems.

## 9. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Constraint-Based Prompting**

Constraint-based prompting is selected because the Hemo application has specific requirements related to blood group compatibility, donor availability, location filtering, privacy, and notification management.

By clearly specifying these conditions, the AI can generate a more focused and practical solution.

## 10. REFINED / FINAL PROMPT

"Act as an experienced full-stack software developer specializing in healthcare applications. Design a smart blood donation and emergency alert system called Hemo.

The system should allow donors to register with their blood group, contact details, and location. Patients should be able to create emergency blood requests by entering the required blood group and hospital location.

Follow these requirements:

1. Identify medically compatible donor candidates using validated blood compatibility rules.
2. Prioritize available donors within a 10 km radius of the hospital.
3. Use location services to calculate the distance between donors and the hospital.
4. Send emergency notifications to eligible donors.
5. Avoid duplicate notifications for the same emergency request.
6. Allow donors to accept or decline requests.
7. Protect donor information and prevent unauthorized access.
8. Update the emergency request status based on donor responses.

Explain the system architecture, frontend, backend, database design, donor matching algorithm, notification mechanism, and working process. Present the solution in a structured format with simple explanations suitable for a third-year engineering project."

## 11. ENGINEERING VALIDATION

The AI-generated solution should be checked against the actual project requirements before implementation.

| Validation Area | Validation Method | Expected Outcome |
|---|---|---|
| Blood Group Matching | Test with sample donor and patient blood groups using medically validated compatibility rules. | Only suitable donor candidates are identified. |
| Location Filtering | Test with donors at different distances from the hospital. | Donors within the selected radius are prioritized. |
| Donor Availability | Change donor availability status. | Unavailable donors are excluded. |
| Notification System | Create a sample emergency request. | Eligible donors receive notifications. |
| Duplicate Prevention | Send the same request more than once. | Duplicate alerts are prevented. |
| Data Privacy | Test access permissions for donor information. | Unauthorized users cannot access private information. |
| Response Tracking | Accept or decline a sample request. | The response status is updated correctly. |

**Validation Note:** AI-generated suggestions are not proof that the application works. The proposed features must be tested using actual application code, sample data, and appropriate medical validation before deployment.

## 12. CONCLUSION

This experiment demonstrates how different prompting techniques influence the quality of AI-generated engineering solutions. The comparison shows that providing clear context, specific constraints, and structured instructions helps generate more relevant, complete, and feasible responses. Constraint-based prompting was selected as the most suitable technique for the Hemo project because it addresses the important technical and operational requirements.

## RESULT: 

The prompt for the above said problem executed successfully
