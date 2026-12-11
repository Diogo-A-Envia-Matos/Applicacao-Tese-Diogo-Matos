# Master's Thesis – An interactive solution of scheduling with ASP

Author: **Diogo Matos** – Computer Sciences, NOVA School of Science and Technology

## Examination Committee

- Chair: **Joao Lourenço** – Associate Professor, NOVA School of Science and Technology
- Examiner: **Francisco Manuel Gonçalves Coelho** – Assistant Professor, University of Évora
- Supervisor: **Matthias Knorr** – Associate Professor, NOVA School of Science and Technology

## Supplementary material to the thesis

Supplementary material that was created for the thesis after the submission is the "Supplementary Material" folder. This folder does not contain any of the code of the application.

This folder contains a document that contains the analysis of the Usability Tests, which were done after the submission. (**Usability-Testing-Results.pdf**)

## Testing the application

### Setup

In order to run the application, it is necessary to set new values to the following variables in the files listed below.

#### docker-compose.yml

- **SPRING_DATASOURCE_USERNAME** – Name of the user of the database
- **SPRING_DATASOURCE_PASSWORD** – Password of the user of the database
- **POSTGRES_USER** – Name of the user of the database (Must be equal to SPRING_DATASOURCE_USERNAME)
- **POSTGRES_PASSWORD** – Password of the user of the database (Must be equal to SPRING_DATASOURCE_PASSWORD)
- **JWT_KEY** – Private key with at least 2048 bits
  - Also set this value in **API-Kotlin\Dockerfile**

#### Frontend\frontendreact\\.env

- **NEXT_PUBLIC_GOOGLE_CLIENT_ID** (If you want to use Google Accounts) – Client ID of a Google Cloud client you created for a personal project
  - If you do not want to use Google Login, then comment the following lines of code:
    - Frontend\frontendreact\app\layout.tsx – Lines 15, 40 and 44 (Disables "GoogleOAuthProvider")
    - Frontend\frontendreact\app\ui\loginSignup\loginForm.tsx – Lines 173-180

### Running the application

In order to run the application, run the command **docker-compose up --build** in the root directory.

The Frontend of the application will then be available on **localhost:3000**.
