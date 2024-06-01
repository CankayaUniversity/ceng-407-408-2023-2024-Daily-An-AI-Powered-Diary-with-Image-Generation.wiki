# Daily: An AI Powered Journaling Application

## Table of Contents

1. [Introduction](#introduction)

    1.1 [Version Control](#version-control)

    1.2 [Overview](#overview)

    1.3 [Scope](#scope)

    1.4 [Terminology](#terminology)

2. [Features to be Tested](#features-to-be-tested)

    2.1 [Login (LG)](#login-lg)

    2.2 [Register (RG)](#register-rg)

    2.3 [View Homepage (VH)](#view-homepage-vh)

    2.4 [Viewing Album (VA)](#viewing-album-va)

    2.5 [Viewing Statistics (VS)](#viewing-statistics-vs)

    2.6 [Writing Dailies (WD)](#writing-dailies-wd)

    2.7 [Explore Dailies (ED)](#explore-dailies-ed)


3. [Features Not to be Tested](#features-not-to-be-tested)
    
    3.1 [Email Verification](#email-verification)

4. [Item Pass/Fail Criteria](#item-passfail-criteria)

    4.1 [Exit Criteria](#exit-criteria)

5. [Test Design Specifications](#test-design-specifications)

    5.1 [Login (LG)](#login-lg-1)

    5.2 [Register (RG)](#register-rg-1)

    5.3 [View Homepage (VH)](#view-homepage-vh-1)

    5.4 [View Album (VA)](#view-album-va)

    5.5 [View Statistics (VS)](#view-statistics-vs-1)

    5.6 [Writing Dailies (WD)](#writing-dailies-wd-1)

    5.7 [Explore Dailies (ED)](#explore-dailies-ed-1)

6. [Detailed Test Cases](#detailed-test-cases)

    6.1 [Login (LG)](#login-lg-2)

    6.2 [Register (RG)](#register-rg-2)

    6.3 [View Homepage (VH)](#view-homepage-vh-2)

    6.4 [View Album (VA)](#view-album-va-1)

    6.5 [View Statistics (VS)](#view-statistics-vs-2)

    6.6 [Writing Dailies (WD)](#writing-dailies-wd-2)

    6.7 [Explore Dailies (ED)](#explore-dailies-ed-2)

7. [References](#references)

---

## Introduction

### Version Control

| Version No | Description of Changes | Date         |
|------------|-------------------------|--------------|
| 1.0        | First Version           | May 22, 2024 |

### Overview

This document outlines the testing process for Daily, an AI-powered journaling application. The purpose of testing is to ensure that selected features of the application function as intended and meet the requirements specified in the Software Requirements Specification (SRS) document.

### Scope

This document describes the test plan of the use cases, test design specifications, and test cases corresponding to the test plan.

### Terminology

| Acronym | Definition      |
|---------|------------------|
| LG      | Login            |
| RG      | Register         |
| VH      | View Homepage    |
| VA      | View Album       |
| VS      | View Statistics  |
| WD      | Write Dailies    |
| ED      | Explore Dailies   |

---

## Features to be Tested

This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

### Login (LG)

The application serves a login page for existing users to log in to their accounts. The login system uses the backend server to validate users and is served to the clients through our React Native application. Both backend and frontend systems may be tested.

### Register (RG)

The application serves a register page for users to register to the application. The registration system uses the backend server to validate registration and is served to the clients through our React Native application. Both backend and frontend systems may be tested.

### View Homepage (VH)

The homepage navigates the user to other components of the GUI. The homepage is the same for all users and the view is always consistent. This use case doesn’t need to be tested.

### Viewing Album (VA)

User albums connect to the backend server to retrieve user dailies. These dailies are presented in a grid view format with images identifying each daily entry. This component may be tested for correct retrieval of user data.

### Viewing Statistics (VS)

The statistics page displays user statistics such as how many dailies the user has written, last month's activity charts, writing streaks, a daily calendar view, and wows. Analysis such as streak information and mood calendar are retrieved from the backend.

### Writing Dailies (WD)

The write a daily page first displays a textbox that the user can write on. There is a slider which the user can use to specify whether the daily should be saved privately or shared anonymously with other users. Then the daily can be saved via a button, and the application serves an appropriate image to the user and saves the daily to the user album.

### Explore Dailies (ED)

Some dailies are shared anonymously with other users. This screen first displays an image, then the daily can be viewed after clicking. The user can also slide down to see another daily. Dailies can be flagged as inappropriate content, and users can wow the daily (like).

---

## Features Not to be Tested

### Email Verification

The email verification system cannot be tested due to the lack of technical capabilities of end-to-end or unit testing platforms.

---

## Item Pass/Fail Criteria

### Exit Criteria

The testing of the product is considered successful under the following conditions:

- 100% of the test cases are executed
- 95% of the test cases passed
- All High and Medium Priority test cases passed

---

## Test Design Specifications

### Login (LG)

#### Subfeatures to be tested

- Login (LG): Two textboxes, one of which takes email address input and the other one password must be displayed to the user. User input must be sent to the server to be validated via the Login button.

#### Test Cases

| TC ID | Priority | Scenario Description                                                     |
|-------|----------|---------------------------------------------------------------------------|
| LG.01 | High     | Send a valid user id and valid password to the server for the login procedure |
| LG.02 | High     | Send an invalid user id and invalid password to the server for the login procedure |
| LG.03 | High     | Send an invalid user id and valid password to the server for the login procedure |
| LG.04 | High     | Send a valid user id and invalid password to the server for the login procedure |

### Register (RG)

#### Subfeatures to be tested

- Register (RG): Two textboxes, one of them takes email address input and the other one password must be displayed to the user. User input must be sent to the server to be validated via the Login button.

#### Test Cases

| TC ID | Priority | Scenario Description                                          |
|-------|----------|--------------------------------------------------------------|
| RG.01 | High     | Try to register with valid input                              |
| RG.02 | High     | Try to register with invalid input (invalid email format or address) |

### View Homepage (VH)

#### Subfeatures to be tested

- View Homepage (VH): User navigates to different screens of the application. Components with navigation properties are displayed on the screen.

#### Test Cases

| TC ID | Priority | Scenario Description                     |
|-------|----------|-----------------------------------------|
| VH.01 | High     | All necessary components are displayed on the screen. |
| VH.02 | High     | Try to navigate Statistics page          |
| VH.03 | High     | Try to navigate Profile page             |
| VH.04 | High     | Try to navigate Explore page             |
| VH.05 | High     | Try to navigate Write a Daily page       |
| VH.06 | High     | Try to navigate Your Daily page          |

### View Album (VA)

#### Subfeatures to be tested

- View All Daily Entries (VA.DE): Dailies are rendered to the page in a grid view with their corresponding images.
- Display Selected Daily (VA.SD): Selected daily is displayed on the screen.

#### Test Cases

| TC ID   | Priority | Scenario Description                                      |
|---------|----------|-----------------------------------------------------------|
| VA.DE.01 | High     | Dailies are rendered to the page in a grid view with their corresponding images. |
| VA.SD.01 | Medium   | Selected daily is displayed on the screen.                |

### View Statistics (VS)

#### Subfeatures to be tested

- View All Statistic Components (VS.SC): User statistics consisting of wows, written dailies, streak, views, and topics are displayed on the screen.
- Go to corresponding daily entry from Calendar component (VS.CA): Marked days in the calendar should be clickable and must navigate to the corresponding daily.

#### Test Cases

| TC ID   | Priority | Scenario Description                                         |
|---------|----------|--------------------------------------------------------------|
| VS.SC.01 | Medium   | User statistics consisting of wows, written dailies, streak, views, and topics must be correctly rendered with the data. |
| VS.CA.01 | Medium   | Try to click marked days on the calendar and verify the daily entry. |

### Writing Dailies (WD)

#### Subfeatures to be tested

- Write a Daily (WD): A textbox that accepts text input is displayed on the screen. A slider is provided that controls private or public saving of the daily. Users can save the daily by clicking at the save button.

#### Test Cases

| TC ID   | Priority | Scenario Description                                          |
|---------|----------|---------------------------------------------------------------|
| WD.01   | High     | Try to write a sample text to the textbox and click to the button when the slider is off. |
| WD.02   | High     | Try to write a sample text to the textbox and click to the button when the slider is on. |

### Explore Dailies (ED)

#### Subfeatures to be tested

- View Anonymous Dailies (ED.VD): Explore screen provides a slider mechanic which displays a different shared daily each time user slides down.
- Report Daily (ED.RD): Users can report the selected daily for inappropriate content.
- Wow Daily (ED.WD): Users can wow the daily, indicating a like.

#### Test Cases

| TC ID   | Priority | Scenario Description                                             |
|---------|----------|------------------------------------------------------------------|
| ED.AD.01 | High     | Try to display different shared dailies each time user slides down. |
| ED.RD.01 | Medium   | Try to tap the report button for selected daily to report daily with a reason text. |
| ED.WD.01 | Medium   | Try to tap the wow button for wowing the daily, indicating a like. |

---

## Detailed Test Cases

### Login (LG)

#### TC_ID: LG.01

**Purpose:** Send a valid user id and valid password to the server for the login procedure.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** Add User test cases should pass

**Setup:** A valid user must exist in the database.

**Procedure:**
- [A01] Go to the login page.
- [A02] Enter a valid user id.
- [A03] Enter the valid password for this user.
- [A04] Click on the “Login” button.
- [V01] Observe that the login is successful and the user dashboard appears.

**Cleanup:** Logout

#### TC_ID: LG.02

**Purpose:** Send an invalid user id and invalid password to the server for the login procedure.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Go to the login page.
- [A02] Enter an invalid user id.
- [A03] Enter an invalid password.
- [A04] Click on the “Login” button.
- [V01] Observe that the login fails and an error message appears.

**Cleanup:** None

#### TC_ID: LG.03

**Purpose:** Send an invalid user id and valid password to the server for the login procedure.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Go to the login page.
- [A02] Enter an invalid user id.
- [A03] Enter a valid password.
- [A04] Click on the “Login” button.
- [V01] Observe that the login fails and an error message appears.

**Cleanup:** None

#### TC_ID: LG.04

**Purpose:** Send a valid user id and invalid password to the server for the login procedure.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** A valid user must exist in the database.

**Procedure:**
- [A01] Go to the login page.
- [A02] Enter a valid user id.
- [A03] Enter an invalid password.
- [A04] Click on the “Login” button.
- [V01] Observe that the login fails and an error message appears.

**Cleanup:** None

### Register (RG)

#### TC_ID: RG.01

**Purpose:** Try to register with valid input.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Go to the registration page.
- [A02] Enter a valid email address.
- [A03] Enter a valid password.
- [A04] Click on the “Register” button.
- [V01] Observe that the registration is successful and the user is redirected to the login page.

**Cleanup:** None

#### TC_ID: RG.02

**Purpose:** Try to register with invalid input (invalid e-mail format or address).

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Go to the registration page.
- [A02] Enter an invalid email address.
- [A03] Enter a valid password.
- [A04] Click on the “Register” button.
- [V01] Observe that the registration fails and an error message appears.

**Cleanup:** None

### View Homepage (VH)

#### TC_ID: VH.01

**Purpose:** All necessary components are displayed on the screen.

**Priority:** High

**Estimated Time Needed:** 3 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the homepage.
- [V01] Verify that all necessary components (e.g., navigation bar, buttons, etc.) are displayed correctly.

**Cleanup:** None

#### TC_ID: VH.02

**Purpose:** Try to navigate to the Statistics page.

**Priority:** High

**Estimated Time Needed:** 3 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the homepage.
- [A03] Click on the Statistics page link/button.
- [V01] Verify that the Statistics page is displayed correctly.

**Cleanup:** None

### View Album (VA)

#### TC_ID: VA.DE.01

**Purpose:** Dailies are rendered to the page in a grid view with their corresponding images.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** Ensure there are dailies in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the album page.
- [V01] Verify that dailies are displayed in a grid view with their corresponding images.

**Cleanup:** None

#### TC_ID: VA.SD.01

**Purpose:** Selected daily is displayed on the screen.

**Priority:** Medium

**Estimated Time Needed:** 3 Minutes

**Dependency:** VA.DE.01

**Setup:** Ensure there are dailies in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the album page.
- [A03] Click on a daily entry.
- [V01] Verify that the selected daily is displayed correctly on the screen.

**Cleanup:** None

### View Statistics (VS)

#### TC_ID: VS.SC.01

**Purpose:** User statistics must be correctly rendered with the data.

**Priority:** Medium

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** Ensure there are statistics data in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the statistics page.
- [V01] Verify that user statistics (e.g., wows, written dailies, streak views, topics) are correctly rendered with the data.

**Cleanup:** None

#### TC_ID: VS.CA.01

**Purpose:** Try to click marked days on the calendar and verify the daily entry.

**Priority:** Medium

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** Ensure there are marked days in the calendar.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the statistics page.
- [A03] Click on a marked day in the calendar.
- [V01] Verify that the corresponding daily entry is displayed correctly.

**Cleanup:** None

### Writing Dailies (WD)

#### TC_ID: WD.01

**Purpose:** Try to write a sample text to the textbox and click the button when the slider is off.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the write daily page.
- [A03] Enter a sample text in the textbox.
- [A04] Set the slider to private.
- [A05] Click the “Save” button.
- [V01] Verify that the daily is saved and displayed in the user album as private.

**Cleanup:** None

#### TC_ID: WD.02

**Purpose:** Try to write a sample text to the textbox and click the button when the slider is on.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** None

**Setup:** None

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the write daily page.
- [A03] Enter a sample text in the textbox.
- [A04] Set the slider to public.
- [A05] Click the “Save” button.
- [V01] Verify that the daily is saved and displayed in the user album as public.

**Cleanup:** None

### Explore Dailies (ED)

#### TC_ID: ED.AD.01

**Purpose:** Try to display different shared dailies each time the user slides down.

**Priority:** High

**Estimated Time Needed:** 5 Minutes

**Dependency:** User must be logged in; Shared dailies must exist in the database

**Setup:** Ensure there are shared dailies in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the explore dailies page.
- [A03] Slide down to view different shared dailies.
- [V01] Verify that different shared dailies are displayed correctly each time the user slides down.

**Cleanup:** None

#### TC_ID: ED.RD.01

**Purpose:** Try to tap the report button for the selected daily to report daily with a reason text.

**Priority:** Medium

**Estimated Time Needed:** 5 Minutes

**Dependency:** User must be logged in; Shared dailies must exist in the database

**Setup:** Ensure there are shared dailies in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the explore dailies page.
- [A03] Select a daily entry.
- [A04] Tap the report button.
- [A05] Enter a reason text for the report.
- [A06] Submit the report.
- [V01] Verify that the report is successfully submitted.

**Cleanup:** None

#### TC_ID: ED.WD.01

**Purpose:** Try to tap the wow button for wowing the daily indicating a like.

**Priority:** Medium

**Estimated Time Needed:** 3 Minutes

**Dependency:** User must be logged in; Shared dailies must exist in the database

**Setup:** Ensure there are shared dailies in the database.

**Procedure:**
- [A01] Log in to the application.
- [A02] Navigate to the explore dailies page.
- [A03] Select a daily entry.
- [A04] Tap the wow button.
- [V01] Verify that the wow count for the daily entry increases.

**Cleanup:** None

---

## Results

| Test Name       | Pass |
|-----------------|------|
| LG.01           | Pass |
| LG.02           | Pass |
| LG.03           | Pass |
| LG.04           | Pass |
| RG.01           | Pass |
| RG.02           | Pass |
| VH.01           | Pass |
| VH.02           | Pass |
| VH.03           | Pass |
| VH.04           | Pass |
| VH.05           | Pass |
| VH.06           | Pass |
| VA.DE.01        | Pass |
| VA.SD.01        | Pass |
| VS.SC.01        | Pass |
| VS.CA.01        | Pass |
| WD.01           | Pass |
| WD.02           | Pass |
| ED.AD.01        | Pass |
| ED.RD.01        | Pass |
| ED.WD.01        | Pass |


## References

1. Group15_DAILY SRS.pdf, January 6, 2024
