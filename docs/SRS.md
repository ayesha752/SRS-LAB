                                       SRS Review Activity
Requirement 1:
Original Requirement

The system should be user-friendly.

 Problems Identified

Not Clear

Not Measurable

Not Testable

Ambiguous

Not Specific

Improved Requirement

The system shall allow a new user to complete the registration process within 3 minutes without external assistance, and at least 90% of users shall rate the system usability 4 out of 5 or higher during user testing.

Requirement 2:
Original Requirement

The system shall store student records safely.

Problems Identified

Not Specific

Not Measurable

Not Testable

Ambiguous (“safely” is unclear)

Improved Requirement

The system shall store all student records in a database encrypted using AES-256 encryption, and only authenticated users with the role of Administrator shall be permitted to access, modify, or delete student records.

Requirement 3:
Original Requirement

The system should load quickly.

Problems Identified

Not Measurable

Not Testable

Ambiguous

Not Specific

Improved Requirement

The system shall load the main dashboard page within 2 seconds under normal operating conditions with up to 500 concurrent users.

 Requirement 4:
Original Requirement

The system shall allow users to register, login, and manage their profile.

Problems Identified

Not Atomic (contains multiple requirements)

Not Detailed

Partially Clear

Improved Requirements (Split into Atomic Requirements)

4.1 User Registration

The system shall allow users to create an account by providing a unique email address and a password that meets defined security requirements (minimum 8 characters, including one uppercase letter and one number).

4.2 User Login

The system shall authenticate registered users using their email and password before granting access to protected system features.

4.3 Profile Management

The system shall allow authenticated users to update their name, password, and profile picture.

 Requirement 5:
Original Requirement

The system shall send notifications.

Problems Identified

Not Specific

Not Complete

Not Testable

Not Measurable

Ambiguous

Improved Requirement

The system shall send an email notification to the user within 1 minute after successful account registration and password changes.