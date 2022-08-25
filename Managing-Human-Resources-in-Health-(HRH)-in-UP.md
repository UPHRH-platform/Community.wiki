# About UP HRH Platform

The Uttar Pradesh State Medical Faculty (UPSMF) wants to set up an online platform to manage multiple functions regarding educational training, assessments, and job placement of allied healthcare professionals (AHPs) such as nurses, paramedical staff, lab technicians etc. The overall objective of the platform is to improve the quality of AHP medical education in the state, and eventually, improve the overall quality of healthcare delivery. 

Following entities will need to be onboarded onto the platform to achieve the platform’s objective:

* AHP course students
* Medical institutes
* Experienced AHPs (nurses, paramedical staff etc.)
* Hospitals or healthcare centres
* UP SMF and other allied departments
* Field assessors (for institute verification and assessments)

Functionalities for the current roadmap of the platform have been identified, bucketed into 5 functional modules:

1. **Accreditation and Affiliation** for regular verification and grading of institutes and enable transparent decision-making for prospective students during the admission process

2. **Centralised Admissions** for prospective candidates looking to enrol in medical institutes for AHP courses (diploma / degree programs) to reduce the burden of institute-specific application process and remove discretion from the admissions process

3. **Competency based Assessments** of medical students and experienced professionals to enable tracking of role and function wise core competencies required by professionals to perform at their workplace

4. **Verifiable Resume** to enable ease of access and verification of a professional’s education and work history when applying for jobs in hospitals and health centres

5. **Aspirational Profession** module encompasses two key functionalities - (1) a job discovery and tracking platform to enable institute graduates to search for and apply for jobs, and (2) a learning management system (LMS) to enable access to online skilling courses to bridge the competency gaps identified as part of the competency based assessments

A layered architecture is envisioned for building the platform with a _**Core Layer**_ including the registries, credentials and masters as per defined standards and specifications. Above that is the _**Transaction Layer**_ with transactional event data storage, intelligence engine, and communication engine. The _**Application Layer**_ includes the five functional modules (described above) and platform UI. An open API layer connects the core with the application layer. 

<img width="701" alt="image" src="https://user-images.githubusercontent.com/73831409/186727495-9c82031e-1e5c-4725-9a32-81a0bfe9af59.png">

The platform will be built leveraging open-source [Sunbird](https://www.sunbird.org/) building blocks, which form the base of Ministry of Education’s (MoE) DIKSHA platform and Department of Personnel and Training’s (DoPT) human resource management platform, iGOT. Having Sunbird form the base of the UP HRH platform, will allow it to be contributed back to Sunbird repository for use by any other government entity in the country.

<img width="708" alt="image" src="https://user-images.githubusercontent.com/73831409/186727655-5f1a048c-130a-4ba0-b877-685896976681.png">

### Detailed Platform Requirements Documents

1. Platform Core - [link](https://docs.google.com/document/d/1bHP5QOmm-ODdFQ_z0XtRC5snNyjndmkNGx7qcozQGrw/edit#)
2. Accreditation of Institutes - [MVP](https://docs.google.com/document/d/1BjeGL5XquDXCjw_XI6TTNHXzvQJ24xKFkdCVskbkY98/edit#)