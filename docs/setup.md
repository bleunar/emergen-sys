# Emergen-Sys

- **Title:** WALA PA 
- **Description:** Mobile and web application used to facilitate emergency response for local communities.

# Roles
Core system roles:
- Root Admin (Full Access) - Handled and used by IT dept
- Systems Management Group - Handles issues regarding account recovery, etc.
- Incident Report Group - Facilitates the assignment of emergency incident report submissions from the citizens to the appropriate response groups.
- Responder Group - Handles the reponses on assigned tasks and incidents.
- Citizen (Verified) - Regular citizens with accounts
- Citizen (Unverified) - Regular citizens that has not logged in/registered

Citizens (Unverified) has access to:
1. Quick Contact information to Emergency Response Hotlines
2. Incident Report Builder - Helps citizens on which emergency response to contact based on emergency situations.
3. Incident Alert - Users will receive push notifications on emergency incidents near the citizens, and issues happening around the community.
4. Community News - Dedicated tab to show the latest news about the community

Citizens (Verified) has access to:
1. All of the `Unverified Citizens` features
2. Incident Report Submissions - Ability for citizens to submit detailed information about incidents
3. Status of Incidents (Chismosa Report) - Citizens around/near a reported incident will be prompted to verify and confirm the truthfullness of the incident, and confirms if the incident has actually happened. To be used by emergency responders to measure the authenticity of the incident report, and avoid false incident report.


# Emergency Report Scales
### Authenticity Classification
1. Reported
    - An emergency report has been issued.
    - Based on the information filled up of the emergency report, LGU staff may contact the original poster based on the content of the emergency report to confirm the urgency of the incident
    LGU Respondent may contact the original poster based on the contact information linked by verified citizens.
    - Response team is notified based on the intensity of the report. 
2. Elevated
    - Reported incident has submissions from multiple (first hand, verified citizens, confirmation respondents) report sources.
3. Confirmed
    - Emergency Report is confirmed to be true
    - confirmed by first hand reporter (original poster, verified citizen), second hand reporter (confirmation respondents), and emergency responders 


### Intensity
0. None
    - Incident reports that may be classified as false, nuiance, or accidental submissions.
1. Informative
    - Incident reports that contain information that concerns the citizen/s. 
2. Elevated
    - Incident reports that involves potential risks to citizen/s
3. Urgent
    - Incident reports that urgently needs response 