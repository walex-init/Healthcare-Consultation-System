# Genetic Counseling Healthcare Platform

A decentralized healthcare management system built on Stacks blockchain for genetic counseling services, patient risk assessments, and secure session coordination between patients and licensed genetic counselors.

## Overview

This smart contract provides a comprehensive platform for managing genetic counseling services, including patient registration, counselor profiles, consultation scheduling, risk assessments, and payment processing. The system ensures secure, transparent, and efficient coordination of genetic counseling services while maintaining patient privacy and data integrity.

## Features

### Patient Management
- Patient registration with comprehensive medical history
- Genetic marker tracking and hereditary condition documentation
- Automated risk score calculation based on genetic markers and family history
- Profile management with timestamp tracking
- Secure wallet-based authentication

### Counselor Management
- Counselor profile registration with credential verification
- Expertise area specification and performance tracking
- Appointment slot management
- Consultation rate configuration
- Completed consultation tracking

### Consultation Sessions
- Session scheduling with conflict prevention
- Multiple session statuses: scheduled, active, completed, cancelled
- Payment integration with automatic fund transfers
- Session documentation and clinical notes
- Follow-up visit scheduling
- Genetic profile analysis recording

### Risk Assessment System
- Four-tier risk level classification: Low, Moderate, High, Critical
- Condition-specific risk profiling
- Genetic marker association tracking
- Environmental factor consideration
- Preventive care recommendations
- Automated risk-based recommendations

### Payment Processing
- Secure STX token-based payment system
- Automatic payment hold and release
- Refund processing for cancelled sessions
- Payment transaction tracking
- Configurable consultation fees

### Administrative Controls
- Platform operational status management
- Admin privilege system
- Emergency platform suspension capability
- Fee adjustment controls
- Multi-admin support

## Contract Architecture

### Data Structures

#### Patient Records
Stores comprehensive patient information including:
- Wallet address and personal details
- Clinical history and hereditary conditions
- Genetic markers (up to 20)
- Risk score calculation
- Profile status and timestamps

#### Counselor Profiles
Maintains counselor information including:
- Professional credentials and verification status
- Expertise areas (up to 10)
- Performance metrics and ratings
- Availability and consultation rates
- Completion statistics

#### Consultation Sessions
Tracks all consultation details:
- Patient and counselor assignment
- Appointment scheduling
- Session status and duration
- Payment information
- Genetic analysis results
- Clinical recommendations and documentation

#### Risk Profiles
Records condition-specific risk assessments:
- Risk level and occurrence probability
- Associated genetic markers
- Contributing environmental factors
- Preventive recommendations
- Assessment timestamps

#### Payment Records
Maintains payment transaction history:
- Participant wallet addresses
- Transaction amounts and timestamps
- Refund status tracking

#### Availability Schedule
Manages counselor availability:
- Date and time slot tracking
- Booking status management
- Session reservation system

## Constants

### Error Codes
- ERR-UNAUTHORIZED-ACCESS (401): Insufficient permissions
- ERR-RESOURCE-NOT-FOUND (404): Requested resource does not exist
- ERR-INVALID-PARAMETERS (400): Invalid input parameters
- ERR-DUPLICATE-ENTRY (409): Entry already exists
- ERR-INSUFFICIENT-PAYMENT (402): Payment amount too low
- ERR-INVALID-STATE (403): Invalid operation for current state
- ERR-SCHEDULING-CONFLICT (405): Time slot already booked
- ERR-CAPACITY-LIMIT-REACHED (406): Maximum capacity reached

### Risk Levels
- risk-level-low (1): Low genetic risk
- risk-level-moderate (2): Moderate genetic risk
- risk-level-high (3): High genetic risk
- risk-level-critical (4): Critical genetic risk requiring immediate attention

### Session Status
- session-status-scheduled (1): Appointment scheduled
- session-status-completed (2): Consultation completed
- session-status-cancelled (3): Session cancelled
- session-status-active (4): Currently in progress

## Public Functions

### Patient Functions

#### register-new-patient
Registers a new patient in the system.

Parameters:
- patient-full-name: Full name (string-ascii 100)
- patient-age: Age in years (uint)
- email-address: Contact email (string-ascii 100)
- phone-number: Contact phone (string-ascii 20)
- medical-history: Clinical history (string-utf8 1000)
- hereditary-conditions: Family health history (string-utf8 1000)
- genetic-markers: List of genetic markers (list 20 string-ascii 50)

Returns: New patient ID (uint)

#### update-patient-information
Updates existing patient profile information.

Parameters:
- patient-identifier: Patient ID
- updated-medical-history: Updated clinical history
- updated-hereditary-conditions: Updated family history
- updated-genetic-markers: Updated genetic marker list

Returns: Success boolean

### Counselor Functions

#### register-genetic-counselor
Registers a new genetic counselor in the system.

Parameters:
- counselor-name: Professional name (string-ascii 100)
- license-credential: Credential identifier (string-ascii 50)
- specialization-areas: Areas of expertise (list 10 string-ascii 100)
- years-of-experience: Practice experience in years (uint)
- hourly-consultation-rate: Consultation fee (uint)
- available-slots: Number of available appointment slots (uint)

Returns: New counselor ID (uint)

#### update-counselor-availability
Updates counselor's available appointment slots.

Parameters:
- slot-adjustment-count: Number of slots to add or remove (uint)

Returns: Success boolean

#### configure-availability-slot
Sets availability for specific date and time.

Parameters:
- schedule-date: Date for availability (uint)
- schedule-time-hour: Hour of availability (uint)
- is-available: Availability status (bool)

Returns: Success boolean

### Session Management Functions

#### schedule-consultation-session
Creates a new consultation session booking.

Parameters:
- target-counselor-id: Counselor ID
- consultation-type: Type of consultation (string-ascii 50)
- appointment-date: Scheduled date (uint)
- appointment-hour: Scheduled hour (uint)
- duration-in-minutes: Session duration (uint)

Returns: New session ID (uint)

#### commence-consultation-session
Marks a scheduled session as active.

Parameters:
- session-identifier: Session ID

Returns: Success boolean

#### finalize-consultation-session
Completes a consultation session with results and recommendations.

Parameters:
- session-identifier: Session ID
- completed-genetic-analysis: Analysis results (list 10 string-ascii 100)
- provided-clinical-recommendations: Recommendations (string-utf8 2000)
- followup-visit-required: Follow-up needed flag (bool)
- proposed-followup-date: Follow-up date (optional uint)
- session-clinical-notes: Session notes (string-utf8 1500)

Returns: Success boolean

#### terminate-scheduled-consultation
Cancels a scheduled consultation with automatic refund.

Parameters:
- session-identifier: Session ID

Returns: Success boolean

### Risk Assessment Functions

#### document-genetic-risk-assessment
Records a comprehensive genetic risk assessment.

Parameters:
- subject-patient-id: Patient ID
- identified-medical-condition: Condition name (string-ascii 100)
- determined-risk-level: Risk level (1-4)
- calculated-probability-percentage: Risk percentage (0-100)
- relevant-genetic-markers: Associated markers (list 10 string-ascii 50)
- external-contributing-factors: Environmental factors (list 5 string-ascii 100)
- preventive-care-recommendations: Prevention guidance (string-utf8 1000)

Returns: Success boolean

### Administrative Functions

#### emergency-platform-suspension
Suspends all platform operations (admin only).

Returns: Success boolean

#### adjust-standard-consultation-fee
Updates the standard consultation fee (admin only).

Parameters:
- updated-fee-amount: New fee amount (uint)

Returns: Success boolean

## Read-Only Functions

### retrieve-patient-profile
Retrieves patient record by ID.

### retrieve-patient-by-wallet
Retrieves patient record by wallet address.

### retrieve-counselor-profile
Retrieves counselor profile by ID.

### retrieve-consultation-details
Retrieves consultation session details.

### retrieve-genetic-risk-data
Retrieves risk assessment for specific condition.

### retrieve-payment-transaction
Retrieves payment transaction details.

### retrieve-platform-statistics
Returns platform-wide statistics including total patients, counselors, and sessions.

### verify-administrator-status
Checks if a principal has admin privileges.

### retrieve-platform-owner
Returns the contract owner's principal.

### generate-risk-based-recommendations
Generates personalized recommendations based on patient risk level.

## Security Features

### Access Control
- Wallet-based authentication for all participants
- Administrative privilege system for platform management
- Role-based access for patients and counselors
- Session-specific authorization checks

### Data Validation
- Comprehensive input validation for all functions
- Range checking for risk levels and status codes
- Text length validation for all string inputs
- List size validation for arrays

### Payment Security
- Escrow-style payment holding
- Automatic fund release upon session completion
- Refund processing for cancellations
- Transaction tracking and audit trail

### Privacy Protection
- Decentralized data storage
- Wallet-based identity management
- No centralized database dependencies
- Tamper-proof record keeping