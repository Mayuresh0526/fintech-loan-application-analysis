
# Functional Requirements Document (FRD)

## 1. Project Name
Digital Personal Loan Application Improvement

## 2. Purpose
This document describes how the digital loan application system should function.

## 3. Scope
The system will support:
- Customer login
- Personal details entry
- PAN verification
- Document upload
- Application submission
- Application status tracking

## 4. Functional Requirements

### FR-01: Customer Login
- The system shall allow customers to enter their registered mobile number.
- The system shall generate an OTP.
- The system shall verify the OTP before allowing login.
- The system shall display an error for an invalid or expired OTP.

### FR-02: Personal Details
- The system shall allow customers to enter their name, date of birth and monthly income.
- The system shall validate mandatory fields.
- The system shall display an error if required information is missing.

### FR-03: PAN Verification
- The system shall accept the customer's PAN details.
- The system shall validate PAN details through an authorised verification service.
- The system shall display the verification result.
- The system shall handle verification failures with an appropriate message.

### FR-04: Document Upload
- The system shall allow customers to upload required documents.
- The system shall validate file format and size based on configured business rules.
- The system shall display upload success or failure messages.
- The system shall allow customers to retry failed uploads.

### FR-05: Application Submission
- The system shall check whether all mandatory details are completed.
- The system shall allow eligible applications to be submitted for further processing.
- The system shall generate an application reference number.
- The system shall display the submission confirmation.

### FR-06: Application Status
- The system shall allow customers to view their application status.
- The system shall display statuses such as Submitted, Under Review, Approved or Rejected, according to the lender's workflow.

## 5. Error Handling
- Invalid OTP: Display an error message.
- Invalid PAN: Display verification failure.
- Unsupported document: Ask the customer to upload a valid file.
- Upload failure: Provide an option to retry.
- Missing mandatory details: Highlight the incomplete fields.

## 6. Assumptions
- Verification services are available through authorised integrations.
- Loan eligibility and approval rules are defined by the lender.
- File formats and size limits need business confirmation.

## 7. Expected Outcome
A clear, reliable and user-friendly loan application journey.

## 8. Project Status
In Progress
