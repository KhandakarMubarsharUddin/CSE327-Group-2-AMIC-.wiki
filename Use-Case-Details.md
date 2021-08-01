# Use Case Details

### Patients' Health Record
**Actor:** Patient

**Scenario:**
1. Patients must be logged in.
2. Patients can track their meetings, appointments, prescriptions, medications.

**Exception:**
1. Too many requests might slow down our server.


**Precondition:**
1. Successful: Patients can check their health records.
2. Unsuccessful: Redirect to the home page.
3. Exception: Redirect to the home page.

***

### Doctors' Article Portal
**Primary Actor:** Doctor

**Secondary Actor:** Patient

**Scenario:**
1. Doctors must be logged in in order to post new articles.
2. Doctors can post articles about recent situations, breakthroughs in medical fields, etc.
2. Any type of user can read the articles.

**Exception:**
1. Too many articles with images can slow down the loading time.


**Precondition:**
1. Successful: Users can read articles posted by doctors.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### E-prescription
**Primary Actor:** Doctor

**Secondary Actor:** Patient

**Scenario:**
1. Doctors must be logged in.
2. Patients must be logged in.
3. Doctors can prescribe patients they had an appointment with.
4. Patients can check their prescriptions, and request clarifications.

**Exception:**
1. Pdf converter tool might fail to export a prescription as pdf.
2. Too many requests at a time might slow down our server.


**Precondition:**
1. Successful: Doctors can prescribe medicine, and patients can check the prescription. The system will generate a downloadable version of the prescription.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Video Conference over Google Meet
**Primary Actor:** Doctor

**Secondary Actor:** Patient

**Scenario:**
1. Doctors must be logged in.
2. Patients must be logged in.
3. Doctors can attach a Google Meet link while accepting an appointment.
4. Patients can log in to the link and consult with a doctor.

**Exception:**
1. Any problem occurring in Google Meet will hamper the video conference.


**Precondition:**
1. Successful: Interaction between doctor and patient.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Online Appointment
**Actor:** Patient

**Scenario:**
1. Patients must be logged in.
2. Patients can request a specific doctor's appointment.

**Exception:**
1. Too much request for a specific doctor might affect the appointment schedule.

**Precondition:**
1. Successful: Patients can successfully request appointments.
2. Unsuccessful: Request creation will fail and redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Blood Donation Service
**Actor:** User (Patient & Doctor)

**Scenario:**
1. Any type of user can see the donor list.
2. Only logged-in users can request for donation service.

**Exception:**
1. If too many requests are made then there might not be enough donors to donate blood.


**Precondition:**
1. Successful: Users can create or read blogs.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Plasma Donation
**Actor:** User (Patient & Doctor)

**Scenario:**
1. Any type of user can see the donor list.
2. Only logged-in users can request for donation service.

**Exception:**
1. Handling too many users requests at the same time can slow down the server.


**Precondition:**
1. Successful: Users can create or provide service.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Emergency Service
**Actor:** User (Patient & Doctor)

**Scenario:**
1. Any type of user can see the service list, and use it to their need.

**Exception:**
1. Too many requests might make the server down.


**Precondition:**
1. Successful: Users can access the services successfully;
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Health Advisor
**Actor:** Patient

**Scenario:**
1. Any type of user can get pre-posted advice from reputed doctors.

**Exception:**
1. The advisor program might not have advice for all the problems.


**Precondition:**
1. Successful: Users can access the page and read the instructions.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.

***

### Patients' Community
**Actor:** Patient

**Scenario:**
1. Patients must be logged in.
2. Patients can write articles about their experience of various diseases.

**Exception:**
1. Loading too many user stories can cause server traffic.


**Precondition:**
1. Successful: Patients can create or read blogs.
2. Unsuccessful: Redirect to the 404 error page.
3. Exception: Redirect to the home page.