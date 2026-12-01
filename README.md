# NeuroInsight-PD | Web Portal

A Flutter web portal for doctors and radiologists to review patient assessments and manage clinical reports within the NeuroInsight-PD project.

NeuroInsight-PD is a graduation project developed at King Abdulaziz University, Faculty of Computing and Information Technology, Department of Information Technology. The project uses separate AI models to analyze MRI images, drawing samples, and voice features to support Parkinson’s disease assessment.

This repository contains the **staff web portal**. The patient mobile application and AI model backends are maintained separately.

## Features

### Doctor Portal

- Sign in using an employee ID and password.
- View assigned patients and their assessment history.
- Review MRI, drawing, and voice prediction results.
- View uploaded MRI and drawing images.
- Create and submit diagnostic reports.
- Track tests awaiting review and completed reviews.
- View account information.

### Radiologist Portal

- Sign in using an employee ID and password.
- View assigned patients and their MRI history.
- Upload MRI images for analysis.
- Save MRI predictions and image references.
- View account information.

## Technology Stack

| Component | Technology |
| --- | --- |
| Web application | Flutter and Dart |
| Navigation | GoRouter |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Image storage | Cloudinary |
| AI integration | HTTP APIs for separate MRI, drawing, and voice models |

## How It Works

1. A staff member enters an employee ID and password.
2. The portal looks up the staff account in Firestore and authenticates it through Firebase Authentication.
3. The staff role determines the dashboard displayed.
4. Doctors retrieve assessment results and review patient tests.
5. Radiologists submit MRI images to the connected image storage and MRI prediction services.
6. Doctors submit reports, and the corresponding tests are marked as reviewed.

Each assessment modality has its own prediction result. The portal does not combine the three model outputs into a single prediction.

Drawing and voice results can be retrieved from saved patient test records; viewing these results does not initiate a new model request.

## Project Structure

```text
lib/
├── app/             # Application setup and routing
├── features/        # Authentication and portal features
├── shared/          # Shared services, repositories, models, and widgets
└── main.dart        # Application entry point

test/                # Unit tests
integration_test/    # Automated integration tests
test_driver/         # Flutter integration test driver
web/                 # Web platform files
pubspec.yaml         # Dependencies and assets
```

## Getting Started

### Prerequisites

- Flutter SDK compatible with the constraints in `pubspec.yaml`
- Google Chrome
- Access to the configured Firebase project
- Configured Cloudinary upload settings and model service endpoints

### Installation

Clone this repository and open its project directory.

Run the following commands from the directory containing `pubspec.yaml`:

```bash
flutter pub get
flutter run -d chrome
```

### Service Configuration

Before running the connected workflows, verify that:

- Firebase initialization uses the intended project configuration.
- Firebase Authentication supports the staff accounts being used.
- Firestore contains the required staff, patient, and test records.
- Patient assignments allow the staff account to access the selected records.
- Cloudinary upload settings and model API endpoints are configured in the corresponding services.

Staff sign-in requires an existing employee account. A patient’s national ID is not a staff employee ID.

## Testing

### Static Analysis

```bash
flutter analyze
```

### Unit Tests

```bash
flutter test
```

### Automated Web Integration Tests

The automated authentication cases cover:

| ID | Test |
| --- | --- |
| WEB-IT01 | Doctor sign-in and account details |
| WEB-IT02 | Radiologist sign-in and account details |
| WEB-IT03 | Rejection of a patient national ID entered as an employee ID |
| WEB-IT04 | Rejection of an unregistered employee ID |

WEB-IT03 verifies rejection during employee-ID lookup. It does not independently verify patient-role rejection after authentication.

To run the web integration tests:

1. Install ChromeDriver compatible with the installed Chrome version.
2. Start ChromeDriver in a separate terminal:

   ```bash
   chromedriver --port=4444
   ```

3. For tests requiring valid staff credentials, create the local file `integration_test/local_config.json`:

   ```json
   {
     "DOCTOR_PASSWORD": "YOUR_TEST_DOCTOR_PASSWORD",
     "RADIOLOGIST_PASSWORD": "YOUR_TEST_RADIOLOGIST_PASSWORD"
   }
   ```

4. Run a test from the project directory:

   ```bash
   flutter drive --driver=test_driver/integration_test.dart --target=integration_test/web_auth_integration_test.dart -d web-server --browser-name=chrome --no-headless --dart-define-from-file=integration_test/local_config.json
   ```

Available authentication test files:

```text
integration_test/web_auth_integration_test.dart
integration_test/web_radiologist_integration_test.dart
integration_test/web_patient_login_integration_test.dart
integration_test/web_unknown_employee_integration_test.dart
```

Replace the `--target` value to run another test. Keep ChromeDriver running during execution.

These tests use connected Firebase services and require the corresponding test records. Keep `integration_test/local_config.json` excluded from version control and use dedicated test accounts.

## Scope and Limitations

- This repository contains the staff web portal.
- AI models and their hosting services are separate from the Flutter application.
- Model service availability and response times depend on the connected backends.
- Software integration tests verify application behavior and data consistency; they do not measure model classification accuracy.
- Testing has been performed in Chrome. Compatibility with other browsers requires additional verification.

## Medical Disclaimer

NeuroInsight-PD is an academic prototype. AI predictions provide decision-support information and do not constitute a confirmed diagnosis or replace assessment by a qualified healthcare professional.
