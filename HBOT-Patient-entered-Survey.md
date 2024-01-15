# HBO Patient-entered REDCap Survey
> The most up-to-date version of this document is located: https://github.com/spacemedicinelab/public-wiki/wiki/HBOT-Patient-entered-Survey

A few centers are exploring the possibilities of allowing patients to enter questionnaire responses directly into REDCap in the form of surveys. To achieve that, I’ve edited the project template such that the clinical data don’t appear on the surveys. This involved adding REDCap “Action Tags” to the clinical data fields in the Data Dictionary. Everything else should still work the same.

#### Questionnaires supported
Pre and Post Treatment/Outcomes
- Bladder Questionnaire
- Bowel Symptoms Questionnaire
- Head & Neck Questionnaire
- Laryngeal Soft Tissue Radionecrosis Questionnaire
- Perianal Crohns Symptom Index
- HOOS Hip Survey (Hip dysfunction and Osteoarthritis Outcome Score)
- Anal Fissure Symptoms
- Neurobehavioral Symptom Inventory
- Long-COVID survey
- EQ5D survey
- Patient Exit Questionnaire (UK)

Pre Surgical Intervention
- Head & Neck Questionnaire

Followup Surveys
- (everything above)
- Hyperbaric Treatment Satisfaction Questionnaire
- Hyperbaric Visual Change Questionnaire
- UK-specific Measures
- Carbon Monoxide Followup Surveys
> ⚠️ Note that the 30-day Followup survey is not yet supported as it contains a few outcome measures. If you'd like to enable that as a survey, please contact us.

#### Questionnaires not supported
Some questionnaires contain clinical fields and are therefore hidden in the surveys. It includes but not limited to:
- DAN Scuba Epidemiology Reporting Form
- AAOS Hip Questionnaire

## Enable REDCap Instruments as Survey
Go to REDCap "Online Designer" page for the registry project. Click the "Enable" button next to the instruments:
* Pre Treatment Information
* Pre Surgical Intervention
* Treatment and Outcome

Then in the "Survey Settings" to the right, you can customize the appearance of the survey and more, including survey instructions, whether or not to send a confirmation email after the survey is submitted, etc.

![Enable-as-survey in REDCap Online Designer](https://user-images.githubusercontent.com/14019905/234993792-8bb87300-003b-4995-a637-6ddc96af79fd.png)

## Survey Settings
We HIGHLY recommend that you use the following settings for **_Allow 'Save & Return Later'_** and **_Allow respondents to return without a code_** (we think it is safe since none of the questionnaires ask for identifiable information).

![allow Save & Return Later](https://user-images.githubusercontent.com/14019905/234994960-a42b9e9c-b4c8-4cf8-8b3b-9629e2a6b0f5.png)

This is to prevent the situation that, under the default setting, when a patient submits a **partial** survey response without completing all the required fields, they would see the following notice.
<details><summary>(Click to expand)</summary>

> **You have partially completed this survey.**\
> You have not completed the entire survey, and your responses are thus considered only partially complete. For security reasons, you will not be allowed to continue taking the survey from the place where you stopped. So you have the option to 1) leave your survey responses unchanged as they are, or 2) you may start the survey over from the beginning so that you may complete it (this will delete all your previously existing responses when you begin again). To start the survey again, click the button below.\
> `Start Over`

`Start Over` button will _clear out all data entered_ in the form Pre Treatment Information/Treatment and Outcome (including clinical data and selected indications), not just the survey portion.
</details>

To avoid the risk of losing data, check the box **_Allow respondents to return without a code_** such that the `Start Over` option never shows up. After the survey is completed, the survey link will be closed.

### User Rights: Edit survey responses
For the REDCap users who are responsible for entering and updating the data in REDCap, check the following boxes to allow them to "Edit survey responses" for all 3 instruments.
You can find this setting by going to the **User Rights** page, then click the name of the user group to edit their role privileges:

![image](https://github.com/spacemedicinelab/public-wiki/assets/14019905/d235e67b-78b6-4ffb-ad17-25e76bdcdd4b) ![HBOT_survey_user_rights_edit](img/HBOT_survey_user_rights_edit.png)

After the patient submit the survey, the entire instrument (including clinical data) will be in read-only state and no longer editable. Only users with the above privilege can make further edits or add information in that page. You will find an `Edit response` button at the top of the record page to unlock the instrument.

![HBOT_survey_edit_response](img/HBOT_survey_edit_response.png)

## General Procedure

### Enter demographics info and HBOT indication
Make sure important demographics and clinical fields are filled out in "Demographics" and "Pre Treatment Information" before sending the survey to the patient, especially the **HBO or non-UHMS indication**. This is to **ensure that the branching logic of the registry works properly**, so the patient gets all the questionnaires required for that indication.

Key fields to enter before sending the survey:
- Date of referral
- Date of birth (or Age at referral)
- Is HBO2 treatment indicated: `Yes (will be treated at our unit)`
- Confirmed indication(s) for HBO2

Scroll down to see if the indication-specific questionnaires are showing up properly. Don't forget to save the page afterwards❕

![HBOT_clinical_fields_before_survey_0](https://github.com/spacemedicinelab/public-wiki/assets/14019905/069bf183-7b47-426f-a4d8-df58cb34422f)

### Indicate that patients can complete the questionnaires
There are a few questionnaires that you need to pay special attention to. See below for example, some questionnaires only show up in the survey after you check the box for "Yes" (patient _is_ able to complete the questionnaire).

![HBOT_clinical_fields_brefore_survey_1](img/HBOT_clinical_fields_brefore_survey_2.png)

![HBOT_clinical_fields_brefore_survey_2](img/HBOT_clinical_fields_brefore_survey_1.png)

### Send survey to patients
Before sending out the survey to patients, ensure that you have ***saved*** all the information entered in the "Pre treatment information" form (or whichever form of that survey), such that all the questionnaires are displayed correctly.


You will see this drop down menu `Survey Options` at the top of the form that have surveys enabled:

![HBOT_survey_options_1](https://user-images.githubusercontent.com/14019905/235525818-ff9c9f80-867b-4b6e-8cff-4fca418d298a.png)

The first two Survey Options will simply open the survey page in the current web browser on your computer. This is helpful for you to **preview** the survey, but it should NOT be used to hand out surveys to patients.

![HBOT_survey_options_2](https://user-images.githubusercontent.com/14019905/235525965-633e7d78-0cb0-4263-814c-99a9bc6a4264.png)

#### Option 1: Compose survey invitation (Email)
![HBOT_survey_options_3](https://user-images.githubusercontent.com/14019905/235526429-bec5be65-84f5-414d-b09e-d94c2064f519.png)

You can customize the email containing the survey link to send to patients. Note that the patient email you entered in this window will stay anonymized, which means it will not be saved into REDCap logs, or linked with the record in any way. In the page "Survey Invitation Log" you can only see the time that the survey invitation was sent, and whether it's been completed or not.

![HBOT_survey_invitation_log](https://user-images.githubusercontent.com/14019905/235528306-6fecbf1f-7754-449a-990a-fbc2716315b5.png)

#### Option 2: Survey Access Code + QR Code
Alternatively, you can hand out a QR Code for the patient to scan using a smart device, which will open the survey link in a web browser app on their devices.
![HBOT_survey_options_qrcode](https://user-images.githubusercontent.com/14019905/235532814-b0f5c46a-b31f-4c9b-9b6f-278f4e0fa129.png)
