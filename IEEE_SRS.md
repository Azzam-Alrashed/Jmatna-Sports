# Software Requirements Specification (SRS)
# Jmatna Sports — iOS App with Firebase Backend

**Document Version:** 1.0  
**Project Name:** Jmatna Sports  
**Platform:** iOS  
**Backend:** Firebase  
**Prepared For:** Product, Design, and Engineering Planning  
**Prepared By:** Azzam Alrashed  
**Date:** May 11, 2026

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification defines the functional, non-functional, interface, data, and system requirements for **Jmatna Sports**, an iOS mobile application that enables users to discover, book, organize, and manage sports court reservations.

The system is designed to help players easily find available courts, book time slots, invite friends, manage payments, and participate in sports gatherings. It also provides sports venue owners with tools to manage courts, availability, bookings, promotions, and revenue visibility.

This document is intended for:

- Product owners
- UI/UX designers
- iOS developers
- Firebase/backend developers
- QA testers
- Stakeholders and potential partners
- Future maintainers of the system

### 1.2 Scope

Jmatna Sports is a mobile-first sports court booking platform. The initial release will focus on an iOS application backed by Firebase services.

The MVP will allow users to:

- Create an account and manage their profile
- Browse sports venues and courts
- Search and filter courts by sport, location, availability, price, and rating
- View court details, photos, amenities, and available time slots
- Book a court
- Invite friends to a booking
- View upcoming and past bookings
- Cancel bookings according to venue rules
- Receive booking confirmations and notifications
- Rate and review venues after completed bookings

The MVP will allow venue owners/admins to:

- Manage venue profile information
- Add and manage courts
- Define court availability and pricing
- View and manage bookings
- Create promotions or flash deals
- View basic revenue and booking analytics

The system will use Firebase as the backend, including authentication, database, storage, server logic, analytics, and push notifications.

### 1.3 Product Vision

Jmatna Sports is not only a court booking app. It is a social sports coordination platform. The app should make it easier for people to gather, book, and play.

The product vision is:

> To become the easiest way for people to book sports courts, organize games, gather friends, and discover sports communities around them.

### 1.4 Intended Audience

The app is intended for:

- Casual sports players
- Friend groups organizing weekly games
- Padel, football, basketball, tennis, volleyball, and similar court users
- Sports venue owners
- Sports facility managers
- Local sports communities
- Coaches and organizers in future versions

### 1.5 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|---|---|
| SRS | Software Requirements Specification |
| MVP | Minimum Viable Product |
| User | A person using the mobile app to search, book, or join sports activities |
| Player | A user who books or participates in a game |
| Venue Owner | A user who manages one or more sports venues |
| Venue | A sports facility that contains one or more courts |
| Court | A specific playable area available for booking |
| Booking | A reserved time slot for a court |
| Time Slot | A specific period during which a court may be available or booked |
| Flash Deal | A time-limited discounted booking offer |
| Firebase | Google backend platform used for authentication, database, storage, functions, messaging, and analytics |
| Firestore | Firebase Cloud Firestore database |
| FCM | Firebase Cloud Messaging |
| RTL | Right-to-left language layout support |
| Admin | A user with elevated permissions to manage platform-level data |

### 1.6 References

This SRS follows the structure and intent of IEEE-style SRS documentation, including:

- Product description
- System constraints
- Functional requirements
- External interface requirements
- Non-functional requirements
- Data requirements
- Security and privacy considerations
- Acceptance criteria

### 1.7 Document Conventions

Requirements are labeled using the following format:

- **FR**: Functional Requirement
- **NFR**: Non-Functional Requirement
- **UIR**: User Interface Requirement
- **DIR**: Data Interface Requirement
- **SIR**: Security Requirement
- **BR**: Business Rule

Priority levels:

- **High**: Required for MVP
- **Medium**: Important but may be deferred
- **Low**: Nice-to-have or future enhancement

---

## 2. Overall Description

### 2.1 Product Perspective

Jmatna Sports is a standalone iOS mobile application with Firebase as its backend. The system consists of:

1. **iOS Player App**  
   Used by regular users to browse venues, book courts, invite friends, and manage bookings.

2. **Venue Owner Experience**  
   A dedicated role within the app or a future admin interface that allows venue owners to manage venues, courts, availability, pricing, and bookings.

3. **Firebase Backend**  
   Provides authentication, data storage, media storage, server-side logic, push notifications, analytics, and security rules.

4. **Payment Integration Layer**  
   Handles payment initiation, confirmation, and transaction tracking. The initial MVP may support manual payment confirmation or integrate with a payment provider depending on launch requirements.

5. **Notification System**  
   Sends reminders, confirmations, cancellation notices, flash deals, and friend invitations.

### 2.2 Product Functions

At a high level, the system shall provide:

- User registration and login
- User profiles
- Venue discovery
- Sports category browsing
- Court search and filtering
- Venue and court details
- Real-time availability display
- Court booking
- Booking management
- Friend invitation to bookings
- Notifications
- Ratings and reviews
- Venue owner court management
- Venue owner schedule management
- Venue owner promotions
- Basic analytics dashboard
- Firebase-powered backend services

### 2.3 User Classes and Characteristics

#### 2.3.1 Guest User

A guest user can browse limited public information without signing in.

Characteristics:

- May be exploring the app for the first time
- Cannot book until authenticated
- Should experience a simple onboarding flow

#### 2.3.2 Registered Player

A registered player can book courts and participate in sports activities.

Characteristics:

- Uses the app to find and book courts
- May invite friends
- May rate venues
- May receive notifications

#### 2.3.3 Booking Organizer

A booking organizer is a registered player who creates a booking and invites others.

Characteristics:

- Responsible for selecting court/time
- May manage invite status
- May handle payment or split payment

#### 2.3.4 Venue Owner

A venue owner manages venue information, courts, availability, pricing, and bookings.

Characteristics:

- Needs a simple operational dashboard
- May not be technical
- Needs clear schedule visibility
- Needs revenue and booking summaries

#### 2.3.5 Platform Admin

A platform admin manages platform-level operations.

Characteristics:

- Verifies venues
- Handles disputes
- Reviews reports
- Manages app content and configuration

### 2.4 Operating Environment

#### 2.4.1 Mobile Environment

The app shall run on:

- iOS 17 or later for MVP recommendation
- iPhone devices supported by the selected iOS deployment target

The app should be designed for:

- Portrait orientation as the primary experience
- Arabic and English interface
- RTL and LTR layout support
- Light mode initially, with optional dark mode support

#### 2.4.2 Backend Environment

The backend shall use Firebase services:

- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Firebase Cloud Functions
- Firebase Cloud Messaging
- Firebase Analytics
- Firebase Crashlytics
- Firebase Remote Config, optional

### 2.5 Design and Implementation Constraints

- The app shall be developed for iOS.
- The backend shall use Firebase as the primary backend platform.
- Firestore security rules shall protect all user and venue data.
- The system shall support Arabic and English.
- The system shall support right-to-left layout for Arabic.
- The MVP shall prioritize speed, reliability, and clear booking flow.
- Real-time booking availability must avoid double booking.
- Payment logic must be implemented carefully to avoid confirmed bookings without valid payment status, unless manual payment is intentionally supported.
- The system shall be designed to support future expansion to Android and web.

### 2.6 Assumptions and Dependencies

#### 2.6.1 Assumptions

- Users will have internet access while using the app.
- Venue owners will maintain accurate court availability.
- Firebase will be available and configured correctly.
- Location-based search may depend on user permission.
- Payment integration may depend on regional payment gateway availability.
- Some venue owners may require onboarding support before using the system.

#### 2.6.2 Dependencies

- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Firebase Cloud Functions
- Firebase Cloud Messaging
- Apple Push Notification service
- Map provider, such as Apple MapKit or Google Maps SDK
- Payment gateway provider, if online payment is included in MVP

---

## 3. System Features and Functional Requirements

## 3.1 User Authentication and Account Management

### Description

The system shall allow users to register, log in, log out, and manage their account.

### Functional Requirements

**FR-001 — User Registration**  
The system shall allow new users to create an account using phone number, email, or supported authentication provider.  
**Priority:** High

**FR-002 — User Login**  
The system shall allow registered users to log in securely.  
**Priority:** High

**FR-003 — User Logout**  
The system shall allow authenticated users to log out.  
**Priority:** High

**FR-004 — User Profile Creation**  
The system shall create a user profile after successful registration.  
**Priority:** High

**FR-005 — User Profile Editing**  
The system shall allow users to edit their display name, phone number, profile image, favorite sports, and city.  
**Priority:** Medium

**FR-006 — Account Role Assignment**  
The system shall assign each account a role such as player, venueOwner, or admin.  
**Priority:** High

**FR-007 — Account Deletion**  
The system shall allow users to request or perform account deletion according to platform policy.  
**Priority:** High

### Acceptance Criteria

- A user can create an account and access the app.
- A user cannot book a court without authentication.
- A user can log out and log back in.
- Firestore contains a valid user document after registration.

---

## 3.2 Onboarding

### Description

The system shall introduce the product and collect basic user preferences.

### Functional Requirements

**FR-008 — Welcome Screens**  
The system shall display onboarding screens explaining the app’s value.  
**Priority:** Medium

**FR-009 — Language Selection**  
The system shall allow the user to choose Arabic or English.  
**Priority:** High

**FR-010 — Favorite Sports Selection**  
The system should allow users to select favorite sports during onboarding.  
**Priority:** Medium

**FR-011 — Location Permission Request**  
The system shall request location permission when needed for nearby venue discovery.  
**Priority:** High

### Acceptance Criteria

- New users see onboarding on first launch.
- Users can choose language.
- The app works even if location permission is denied.

---

## 3.3 Venue Discovery

### Description

Users shall be able to browse and discover sports venues.

### Functional Requirements

**FR-012 — Browse Venues**  
The system shall display a list of available sports venues.  
**Priority:** High

**FR-013 — Browse by Sport**  
The system shall allow users to browse venues by sport type.  
**Priority:** High

**FR-014 — Nearby Venues**  
The system shall show nearby venues based on the user’s location when permission is granted.  
**Priority:** High

**FR-015 — Venue Search**  
The system shall allow users to search venues by name, city, district, or sport.  
**Priority:** High

**FR-016 — Venue Filters**  
The system shall allow filtering by sport, price range, rating, location, available time, and amenities.  
**Priority:** High

**FR-017 — Venue Sorting**  
The system should allow sorting by nearest, price, rating, and soonest available.  
**Priority:** Medium

**FR-018 — Featured Venues**  
The system may display featured or promoted venues.  
**Priority:** Low

### Acceptance Criteria

- Users can view available venues.
- Users can filter venues by sport and availability.
- Users can search by venue name or location.

---

## 3.4 Venue Details

### Description

Users shall be able to view detailed information about each venue.

### Functional Requirements

**FR-019 — Venue Detail Page**  
The system shall display venue name, photos, address, rating, sports offered, opening hours, description, and amenities.  
**Priority:** High

**FR-020 — Venue Photos**  
The system shall display venue images stored in Firebase Storage.  
**Priority:** High

**FR-021 — Venue Location Map**  
The system shall show venue location on a map.  
**Priority:** High

**FR-022 — Contact Venue**  
The system should allow users to contact the venue through phone or supported contact methods.  
**Priority:** Medium

**FR-023 — Venue Reviews**  
The system shall display user reviews and ratings for the venue.  
**Priority:** Medium

**FR-024 — Venue Rules**  
The system shall display cancellation policy, payment policy, and venue rules.  
**Priority:** High

### Acceptance Criteria

- Users can open a venue and understand what it offers.
- Users can see location, photos, available sports, and rules.

---

## 3.5 Court Management and Court Details

### Description

Each venue may contain one or more courts. Users shall be able to view court-specific information.

### Functional Requirements

**FR-025 — Court List**  
The system shall display courts belonging to a selected venue.  
**Priority:** High

**FR-026 — Court Details**  
The system shall display court name, sport type, size, capacity, price, surface type, indoor/outdoor status, and availability.  
**Priority:** High

**FR-027 — Court Photos**  
The system should display court-specific images.  
**Priority:** Medium

**FR-028 — Court Amenities**  
The system should display court amenities such as lighting, changing rooms, parking, seating, and equipment rental.  
**Priority:** Medium

### Acceptance Criteria

- Users can select a court from a venue.
- Users can view court price and availability.

---

## 3.6 Availability and Scheduling

### Description

The system shall show available booking time slots and prevent double bookings.

### Functional Requirements

**FR-029 — Availability Calendar**  
The system shall display available time slots for a selected court.  
**Priority:** High

**FR-030 — Date Selection**  
The system shall allow users to select a date for booking.  
**Priority:** High

**FR-031 — Time Slot Selection**  
The system shall allow users to select an available time slot.  
**Priority:** High

**FR-032 — Unavailable Slot Display**  
The system shall visually distinguish unavailable, booked, closed, and blocked time slots.  
**Priority:** High

**FR-033 — Real-Time Availability Updates**  
The system shall update availability when bookings are created, cancelled, or modified.  
**Priority:** High

**FR-034 — Double Booking Prevention**  
The system shall prevent two users from booking the same court at the same time.  
**Priority:** High

**FR-035 — Venue Operating Hours**  
The system shall respect venue-defined operating hours.  
**Priority:** High

**FR-036 — Court Maintenance Blocks**  
Venue owners shall be able to block time slots for maintenance or private use.  
**Priority:** Medium

### Acceptance Criteria

- Users only see valid available slots.
- Two users cannot successfully book the same slot.
- Availability changes after successful booking.

---

## 3.7 Booking Flow

### Description

Users shall be able to reserve a court through a clear booking flow.

### Functional Requirements

**FR-037 — Booking Summary**  
The system shall show a booking summary before confirmation, including venue, court, date, time, duration, price, and cancellation policy.  
**Priority:** High

**FR-038 — Create Booking**  
The system shall allow authenticated users to create a booking for an available court time slot.  
**Priority:** High

**FR-039 — Booking Status**  
The system shall assign a status to each booking, such as pendingPayment, confirmed, cancelled, completed, rejected, or expired.  
**Priority:** High

**FR-040 — Booking Confirmation**  
The system shall confirm the booking after payment success or approved manual confirmation.  
**Priority:** High

**FR-041 — Booking Expiration**  
The system shall expire pending bookings if payment or confirmation is not completed within a defined time.  
**Priority:** High

**FR-042 — Booking Cancellation by User**  
The system shall allow users to cancel eligible bookings according to venue cancellation rules.  
**Priority:** High

**FR-043 — Booking Cancellation by Venue**  
The system shall allow venue owners to cancel bookings with a required reason.  
**Priority:** Medium

**FR-044 — Booking History**  
The system shall allow users to view upcoming, completed, and cancelled bookings.  
**Priority:** High

**FR-045 — Booking Details**  
The system shall allow users to view full booking information.  
**Priority:** High

### Acceptance Criteria

- Users can book a valid available slot.
- Booking status is accurately tracked.
- Users can view booking details after confirmation.
- Bookings cannot be created for unavailable slots.

---

## 3.8 Friend Invitations and Social Booking

### Description

The system shall allow users to invite others to join a booking.

### Functional Requirements

**FR-046 — Invite Friends to Booking**  
The system shall allow booking organizers to invite friends to a booking.  
**Priority:** Medium

**FR-047 — Share Booking Link**  
The system should allow users to share booking details through a link or message.  
**Priority:** Medium

**FR-048 — Invitation Status**  
The system should track invite statuses such as invited, accepted, declined, and maybe.  
**Priority:** Medium

**FR-049 — Player Count**  
The system should show the number of confirmed participants.  
**Priority:** Medium

**FR-050 — Open Spots**  
The system may allow organizers to mark a booking as open for public joining.  
**Priority:** Low

### Acceptance Criteria

- Booking organizers can invite people.
- Participants can see booking details.
- Invite status can be tracked for confirmed users.

---

## 3.9 Payments

### Description

The system shall support payment tracking and optionally online payment processing.

### Functional Requirements

**FR-051 — Payment Method Selection**  
The system shall allow users to choose an available payment method.  
**Priority:** High if payments are included in MVP; Medium otherwise

**FR-052 — Online Payment Processing**  
The system should integrate with a payment provider to process booking payments.  
**Priority:** Medium

**FR-053 — Manual Payment Support**  
The system may support cash or venue-confirmed payment for early MVP launch.  
**Priority:** Medium

**FR-054 — Payment Status Tracking**  
The system shall track payment status such as unpaid, pending, paid, failed, refunded, or partiallyRefunded.  
**Priority:** High

**FR-055 — Payment Receipt**  
The system should provide users with a payment receipt or confirmation record.  
**Priority:** Medium

**FR-056 — Refund Handling**  
The system should support refund status tracking for cancelled bookings.  
**Priority:** Medium

**FR-057 — Split Payment**  
The system may allow multiple participants to split booking payment.  
**Priority:** Low for MVP, High for future social experience

### Acceptance Criteria

- Every booking has a payment status.
- Confirmed bookings are tied to a valid payment or manual confirmation rule.
- Users can view payment status in booking details.

---

## 3.10 Notifications

### Description

The system shall notify users and venue owners of important booking-related events.

### Functional Requirements

**FR-058 — Booking Confirmation Notification**  
The system shall notify users when a booking is confirmed.  
**Priority:** High

**FR-059 — Booking Cancellation Notification**  
The system shall notify affected users when a booking is cancelled.  
**Priority:** High

**FR-060 — Booking Reminder Notification**  
The system should send reminders before upcoming bookings.  
**Priority:** Medium

**FR-061 — Friend Invitation Notification**  
The system should notify users when they are invited to a booking.  
**Priority:** Medium

**FR-062 — Flash Deal Notification**  
The system should send promotional notifications for flash deals if the user has opted in.  
**Priority:** Medium

**FR-063 — Venue Owner Booking Notification**  
The system shall notify venue owners when a new booking is created or cancelled.  
**Priority:** High

### Acceptance Criteria

- Notifications are sent for key booking events.
- Users can receive push notifications after granting permission.
- Notification records may be stored for in-app notification history.

---

## 3.11 Ratings and Reviews

### Description

Users shall be able to rate and review venues after completed bookings.

### Functional Requirements

**FR-064 — Submit Review**  
The system shall allow users to submit a rating and review after a completed booking.  
**Priority:** Medium

**FR-065 — One Review per Booking**  
The system shall allow only one review per completed booking per user.  
**Priority:** High

**FR-066 — Display Venue Rating**  
The system shall calculate and display average venue rating.  
**Priority:** Medium

**FR-067 — Review Moderation**  
The system should allow admins to hide or remove inappropriate reviews.  
**Priority:** Medium

### Acceptance Criteria

- Users can review only venues they booked.
- Venue average rating updates after reviews.

---

## 3.12 Favorites

### Description

Users should be able to save favorite venues.

### Functional Requirements

**FR-068 — Add Venue to Favorites**  
The system should allow users to save a venue as a favorite.  
**Priority:** Medium

**FR-069 — Remove Venue from Favorites**  
The system should allow users to remove a venue from favorites.  
**Priority:** Medium

**FR-070 — View Favorite Venues**  
The system should allow users to view saved favorite venues.  
**Priority:** Medium

### Acceptance Criteria

- Users can save and unsave venues.
- Favorites persist across sessions.

---

## 3.13 Venue Owner Management

### Description

Venue owners shall be able to manage venue information, courts, availability, and bookings.

### Functional Requirements

**FR-071 — Venue Owner Dashboard**  
The system shall provide venue owners with a dashboard showing today’s bookings, upcoming bookings, revenue summary, and court status.  
**Priority:** High

**FR-072 — Manage Venue Profile**  
Venue owners shall be able to update venue name, description, address, contact details, opening hours, amenities, and photos.  
**Priority:** High

**FR-073 — Add Court**  
Venue owners shall be able to add a court to their venue.  
**Priority:** High

**FR-074 — Edit Court**  
Venue owners shall be able to edit court information, price, sport type, and availability settings.  
**Priority:** High

**FR-075 — Disable Court**  
Venue owners shall be able to temporarily disable a court from public booking.  
**Priority:** High

**FR-076 — Manage Schedule**  
Venue owners shall be able to manage available and blocked time slots.  
**Priority:** High

**FR-077 — View Bookings**  
Venue owners shall be able to view bookings for their venues and courts.  
**Priority:** High

**FR-078 — Update Booking Status**  
Venue owners should be able to update certain booking statuses, such as confirmed, cancelled, or completed, according to permissions.  
**Priority:** Medium

**FR-079 — Create Promotion**  
Venue owners should be able to create promotional offers for selected courts or time slots.  
**Priority:** Medium

**FR-080 — View Basic Analytics**  
Venue owners should be able to view simple analytics such as total bookings, revenue, popular time slots, and utilization rate.  
**Priority:** Medium

### Acceptance Criteria

- Venue owners can manage their venues and courts.
- Venue owners cannot manage venues they do not own.
- Court changes affect public availability.

---

## 3.14 Promotions and Flash Deals

### Description

The system should support discounted offers for selected time slots.

### Functional Requirements

**FR-081 — Create Flash Deal**  
Venue owners should be able to create a flash deal for specific courts and time slots.  
**Priority:** Medium

**FR-082 — Display Flash Deals**  
The system should display available flash deals to users.  
**Priority:** Medium

**FR-083 — Flash Deal Expiration**  
The system shall automatically stop displaying expired flash deals.  
**Priority:** Medium

**FR-084 — Discounted Booking Price**  
The system shall apply the correct discounted price when a user books a flash deal slot.  
**Priority:** Medium

### Acceptance Criteria

- Valid flash deals appear in the app.
- Expired flash deals do not appear.
- Discounted price is reflected in booking summary.

---

## 3.15 Admin Features

### Description

Platform admins shall be able to manage platform-level content, users, venues, and reports.

### Functional Requirements

**FR-085 — Admin Role Access**  
The system shall restrict admin features to authorized admin users.  
**Priority:** High

**FR-086 — Venue Verification**  
Admins should be able to approve or reject venue owner applications.  
**Priority:** Medium

**FR-087 — User Management**  
Admins should be able to view and manage users according to policy.  
**Priority:** Medium

**FR-088 — Review Moderation**  
Admins should be able to moderate reviews.  
**Priority:** Medium

**FR-089 — Report Handling**  
Admins should be able to view and respond to user reports.  
**Priority:** Low for MVP

### Acceptance Criteria

- Only admin users can access admin capabilities.
- Admin actions are logged where appropriate.

---

## 3.16 Localization

### Description

The system shall support Arabic and English.

### Functional Requirements

**FR-090 — Arabic Language Support**  
The system shall provide Arabic text for core user-facing features.  
**Priority:** High

**FR-091 — English Language Support**  
The system shall provide English text for core user-facing features.  
**Priority:** High

**FR-092 — RTL Layout Support**  
The system shall support right-to-left layout for Arabic.  
**Priority:** High

**FR-093 — Language Switching**  
The system should allow users to switch language from app settings.  
**Priority:** Medium

### Acceptance Criteria

- Arabic interface renders correctly in RTL.
- English interface renders correctly in LTR.
- No important user-facing text is hardcoded in only one language.

---

## 4. External Interface Requirements

## 4.1 User Interface Requirements

### 4.1.1 General UI Requirements

**UIR-001 — Mobile-First Interface**  
The app shall provide a mobile-first interface optimized for iPhone screens.  
**Priority:** High

**UIR-002 — Simple Booking Flow**  
The app shall allow users to move from discovery to booking confirmation with minimal steps.  
**Priority:** High

**UIR-003 — Clear Status Labels**  
The app shall clearly display booking, payment, invitation, and availability statuses.  
**Priority:** High

**UIR-004 — Bilingual UI**  
The app shall support Arabic and English layouts.  
**Priority:** High

**UIR-005 — Accessibility**  
The app should support Dynamic Type, VoiceOver labels, sufficient contrast, and tappable controls.  
**Priority:** Medium

### 4.1.2 Core Screens

The iOS app shall include the following main screens:

1. Splash screen
2. Onboarding screens
3. Language selection screen
4. Authentication screens
5. Home screen
6. Sports category screen
7. Venue list screen
8. Search and filters screen
9. Venue detail screen
10. Court detail screen
11. Availability calendar screen
12. Booking summary screen
13. Payment screen or payment instruction screen
14. Booking confirmation screen
15. My bookings screen
16. Booking detail screen
17. Invite friends screen
18. Notifications screen
19. Profile screen
20. Settings screen
21. Favorites screen
22. Venue owner dashboard
23. Venue management screen
24. Court management screen
25. Schedule management screen
26. Promotions screen
27. Venue analytics screen

---

## 4.2 Hardware Interfaces

The system may use the following iPhone hardware capabilities:

- GPS/location services for nearby venues
- Camera/photo library for profile image and venue image upload, if enabled
- Push notification capability
- Network connectivity

---

## 4.3 Software Interfaces

### 4.3.1 Firebase Authentication

Used for:

- User registration
- User login
- Role-based access
- Session management

### 4.3.2 Cloud Firestore

Used for storing:

- Users
- Venues
- Courts
- Availability rules
- Bookings
- Payments
- Reviews
- Notifications
- Promotions
- Reports

### 4.3.3 Firebase Storage

Used for storing:

- User profile images
- Venue photos
- Court photos
- Optional documents for venue verification

### 4.3.4 Firebase Cloud Functions

Used for:

- Booking conflict validation
- Payment webhook handling
- Notification triggering
- Booking expiration jobs
- Review aggregation
- Revenue summary calculation
- Role assignment logic

### 4.3.5 Firebase Cloud Messaging

Used for:

- Push notifications
- Booking reminders
- Flash deal alerts
- Invitation notifications

### 4.3.6 Map Provider

The app should use Apple MapKit or Google Maps SDK to display venue locations.

### 4.3.7 Payment Provider

The payment provider shall be selected based on launch region. The system should be designed so payment providers can be changed or extended later.

---

## 4.4 Communication Interfaces

**CIR-001 — Internet Connectivity**  
The app shall communicate with Firebase over secure HTTPS connections.

**CIR-002 — Push Notifications**  
The app shall use APNs through Firebase Cloud Messaging.

**CIR-003 — Offline Handling**  
The app should show cached data where appropriate and display clear error states when network access is unavailable.

---

## 5. Data Requirements

## 5.1 Firestore Data Model

The following is a recommended high-level Firestore structure.

### 5.1.1 users Collection

```text
users/{userId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | User ID |
| displayName | String | User display name |
| email | String | User email |
| phoneNumber | String | User phone number |
| profileImageUrl | String | Profile image URL |
| role | String | player, venueOwner, admin |
| favoriteSports | Array<String> | User selected sports |
| city | String | User city |
| language | String | ar or en |
| createdAt | Timestamp | Account creation date |
| updatedAt | Timestamp | Last update date |
| isDeleted | Boolean | Account deletion flag |

### 5.1.2 venues Collection

```text
venues/{venueId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Venue ID |
| ownerId | String | Venue owner user ID |
| nameAr | String | Arabic venue name |
| nameEn | String | English venue name |
| descriptionAr | String | Arabic description |
| descriptionEn | String | English description |
| city | String | City |
| district | String | District |
| address | String | Full address |
| geoPoint | GeoPoint | Location coordinates |
| phone | String | Contact phone |
| sports | Array<String> | Supported sports |
| amenities | Array<String> | Venue amenities |
| imageUrls | Array<String> | Venue images |
| ratingAverage | Number | Average rating |
| ratingCount | Number | Number of ratings |
| isVerified | Boolean | Verification status |
| isActive | Boolean | Public availability status |
| openingHours | Map | Weekly opening hours |
| cancellationPolicy | Map | Cancellation policy |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update date |

### 5.1.3 courts Collection

```text
courts/{courtId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Court ID |
| venueId | String | Parent venue ID |
| nameAr | String | Arabic court name |
| nameEn | String | English court name |
| sport | String | Sport type |
| pricePerHour | Number | Base price per hour |
| capacity | Number | Suggested player capacity |
| surfaceType | String | Grass, hard court, indoor, etc. |
| isIndoor | Boolean | Indoor status |
| isActive | Boolean | Whether court is bookable |
| imageUrls | Array<String> | Court images |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update date |

### 5.1.4 availabilityRules Collection

```text
availabilityRules/{ruleId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Rule ID |
| venueId | String | Venue ID |
| courtId | String | Court ID |
| dayOfWeek | Number | 1-7 |
| startTime | String | Start time |
| endTime | String | End time |
| slotDurationMinutes | Number | Slot duration |
| priceOverride | Number | Optional custom price |
| isActive | Boolean | Active rule status |

### 5.1.5 blockedSlots Collection

```text
blockedSlots/{blockedSlotId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Block ID |
| venueId | String | Venue ID |
| courtId | String | Court ID |
| startAt | Timestamp | Start time |
| endAt | Timestamp | End time |
| reason | String | Maintenance/private/other |
| createdBy | String | User ID |
| createdAt | Timestamp | Creation date |

### 5.1.6 bookings Collection

```text
bookings/{bookingId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Booking ID |
| userId | String | Booking organizer ID |
| venueId | String | Venue ID |
| courtId | String | Court ID |
| sport | String | Sport type |
| startAt | Timestamp | Booking start time |
| endAt | Timestamp | Booking end time |
| durationMinutes | Number | Booking duration |
| price | Number | Final price |
| currency | String | Currency code |
| status | String | pendingPayment, confirmed, cancelled, completed, expired |
| paymentStatus | String | unpaid, pending, paid, failed, refunded |
| participantIds | Array<String> | Confirmed participant user IDs |
| invitedUserIds | Array<String> | Invited user IDs |
| cancellationReason | String | Optional cancellation reason |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update date |

### 5.1.7 payments Collection

```text
payments/{paymentId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Payment ID |
| bookingId | String | Related booking ID |
| userId | String | Paying user ID |
| provider | String | Payment provider |
| providerPaymentId | String | External payment ID |
| amount | Number | Payment amount |
| currency | String | Currency |
| status | String | pending, paid, failed, refunded |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update date |

### 5.1.8 reviews Collection

```text
reviews/{reviewId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Review ID |
| userId | String | Reviewer ID |
| bookingId | String | Booking ID |
| venueId | String | Venue ID |
| rating | Number | Rating from 1 to 5 |
| comment | String | Review text |
| isVisible | Boolean | Moderation visibility |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update date |

### 5.1.9 promotions Collection

```text
promotions/{promotionId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Promotion ID |
| venueId | String | Venue ID |
| courtId | String | Optional court ID |
| titleAr | String | Arabic title |
| titleEn | String | English title |
| discountType | String | percentage or fixed |
| discountValue | Number | Discount value |
| startAt | Timestamp | Promotion start |
| endAt | Timestamp | Promotion end |
| applicableSlotStart | String | Optional daily slot start |
| applicableSlotEnd | String | Optional daily slot end |
| isActive | Boolean | Active status |

### 5.1.10 notifications Collection

```text
notifications/{notificationId}
```

Fields:

| Field | Type | Description |
|---|---|---|
| id | String | Notification ID |
| userId | String | Receiver ID |
| title | String | Notification title |
| body | String | Notification body |
| type | String | booking, invite, promotion, system |
| relatedId | String | Related booking, venue, or promotion ID |
| isRead | Boolean | Read status |
| createdAt | Timestamp | Creation date |

---

## 5.2 Data Validation Rules

**DIR-001 — Required User Fields**  
Every user document shall contain id, role, createdAt, and updatedAt.

**DIR-002 — Required Booking Fields**  
Every booking shall contain userId, venueId, courtId, startAt, endAt, status, and paymentStatus.

**DIR-003 — Valid Booking Time**  
Booking endAt shall be later than booking startAt.

**DIR-004 — Valid Rating**  
Review rating shall be between 1 and 5.

**DIR-005 — Venue Ownership**  
Only the owner of a venue or an admin shall be allowed to modify venue data.

**DIR-006 — Court Ownership**  
Only the owner of the parent venue or an admin shall be allowed to modify court data.

---

## 6. Non-Functional Requirements

## 6.1 Performance Requirements

**NFR-001 — App Launch Time**  
The app should reach the first meaningful screen within 3 seconds under normal conditions.  
**Priority:** Medium

**NFR-002 — Venue List Loading**  
The app should load the initial venue list within 2 seconds under normal network conditions.  
**Priority:** High

**NFR-003 — Search Response Time**  
Search and filtering should return results within 2 seconds for typical usage.  
**Priority:** High

**NFR-004 — Booking Confirmation Time**  
Booking creation should complete within 5 seconds after confirmation under normal network conditions.  
**Priority:** High

**NFR-005 — Firestore Query Efficiency**  
Firestore queries shall be designed with proper indexes to avoid unnecessary reads and high costs.  
**Priority:** High

---

## 6.2 Reliability Requirements

**NFR-006 — Booking Consistency**  
The system shall prevent double booking using transactions or server-side validation.  
**Priority:** High

**NFR-007 — Error Recovery**  
The app shall display clear error messages and allow users to retry failed actions.  
**Priority:** High

**NFR-008 — Crash Monitoring**  
The system shall use Firebase Crashlytics or equivalent crash monitoring.  
**Priority:** High

**NFR-009 — Payment Reliability**  
Payment status shall be confirmed through trusted provider callbacks or server-side validation.  
**Priority:** High if online payment is enabled

---

## 6.3 Usability Requirements

**NFR-010 — Simple User Flow**  
A user should be able to complete a booking in no more than five main steps after selecting a court.  
**Priority:** High

**NFR-011 — Clear Empty States**  
The app shall provide helpful empty states when no venues, courts, bookings, or notifications are found.  
**Priority:** Medium

**NFR-012 — Arabic UX Quality**  
Arabic UI shall feel natural and not like a broken translation.  
**Priority:** High

**NFR-013 — Accessibility Support**  
The app should support accessibility features such as readable text, VoiceOver labels, and sufficient contrast.  
**Priority:** Medium

---

## 6.4 Security Requirements

**SIR-001 — Authentication Required for Booking**  
Only authenticated users shall be allowed to create bookings.  
**Priority:** High

**SIR-002 — Role-Based Access Control**  
The system shall enforce role-based access for player, venueOwner, and admin capabilities.  
**Priority:** High

**SIR-003 — Firestore Security Rules**  
Firestore security rules shall prevent unauthorized reads and writes.  
**Priority:** High

**SIR-004 — User Data Protection**  
Users shall only be allowed to update their own profile data, except for admin-controlled fields.  
**Priority:** High

**SIR-005 — Venue Data Protection**  
Venue owners shall only be allowed to modify venues they own.  
**Priority:** High

**SIR-006 — Payment Data Protection**  
Sensitive payment data shall not be stored directly in Firestore unless permitted and required.  
**Priority:** High

**SIR-007 — Server-Side Booking Validation**  
Critical booking validation shall be performed server-side or through secure transaction logic.  
**Priority:** High

**SIR-008 — Audit Logging**  
Important actions such as booking cancellation, venue approval, and payment updates should be logged.  
**Priority:** Medium

---

## 6.5 Privacy Requirements

**NFR-014 — Location Privacy**  
The app shall request location access only when needed and explain the purpose.  
**Priority:** High

**NFR-015 — Notification Consent**  
The app shall request push notification permission before sending notifications.  
**Priority:** High

**NFR-016 — Account Deletion**  
The app shall provide a way to delete or request deletion of a user account.  
**Priority:** High

**NFR-017 — Data Minimization**  
The system should collect only data required for the booking and user experience.  
**Priority:** Medium

---

## 6.6 Scalability Requirements

**NFR-018 — City Expansion**  
The system shall support expansion to multiple cities.  
**Priority:** High

**NFR-019 — Multiple Sports Support**  
The system shall support multiple sport categories.  
**Priority:** High

**NFR-020 — Multiple Venues per Owner**  
The system should support one venue owner managing multiple venues.  
**Priority:** Medium

**NFR-021 — Future Cross-Platform Support**  
The backend architecture should support future Android and web apps.  
**Priority:** Medium

---

## 6.7 Maintainability Requirements

**NFR-022 — Modular iOS Architecture**  
The iOS codebase should use a modular architecture separating UI, domain logic, data services, and models.  
**Priority:** High

**NFR-023 — Clear Firebase Service Layer**  
Firebase interactions should be wrapped in service/repository classes instead of being scattered across views.  
**Priority:** High

**NFR-024 — Testable Logic**  
Booking validation, pricing, filtering, and formatting logic should be testable.  
**Priority:** Medium

**NFR-025 — Configuration Management**  
Environment-specific values should be managed safely and not hardcoded in production code.  
**Priority:** Medium

---

## 7. Business Rules

**BR-001 — Authentication Before Booking**  
Users must be logged in before creating a booking.

**BR-002 — One Booking per Slot**  
A court time slot can only have one confirmed booking.

**BR-003 — Pending Booking Timeout**  
Pending bookings should expire after a configurable time if payment or confirmation is not completed.

**BR-004 — Venue Cancellation Policy**  
Booking cancellation eligibility depends on the venue’s cancellation policy.

**BR-005 — Review Eligibility**  
Users can only review a venue after completing a booking at that venue.

**BR-006 — Venue Owner Permission**  
Venue owners can only manage venues assigned to their account.

**BR-007 — Flash Deal Validity**  
Flash deals are valid only during their configured active period and applicable time slots.

**BR-008 — Price Calculation**  
The final booking price is calculated based on court base price, duration, applicable promotions, and platform fees if any.

**BR-009 — Platform Fee**  
The system may support a configurable platform fee in future versions.

**BR-010 — Booking Completion**  
A booking may be marked completed automatically after its end time or manually by venue owner/admin.

---

## 8. Use Cases

## 8.1 Use Case: Register Account

**Actor:** Guest User  
**Goal:** Create an account  
**Preconditions:** User is not authenticated  
**Main Flow:**

1. User opens the app.
2. User selects sign up.
3. User enters required information.
4. System validates information.
5. System creates Firebase Auth account.
6. System creates Firestore user profile.
7. User enters the app.

**Postconditions:** User account exists and user is authenticated.

---

## 8.2 Use Case: Search for a Court

**Actor:** Registered Player or Guest User  
**Goal:** Find a suitable court  
**Preconditions:** Venue data exists  
**Main Flow:**

1. User opens home screen.
2. User selects a sport.
3. User applies filters such as date, time, city, price, or rating.
4. System displays matching venues and courts.
5. User selects a venue.
6. System displays venue and court details.

**Postconditions:** User can proceed to select a court and time slot.

---

## 8.3 Use Case: Book a Court

**Actor:** Registered Player  
**Goal:** Reserve a court  
**Preconditions:** User is authenticated and selected an available slot  
**Main Flow:**

1. User selects court and time slot.
2. System displays booking summary.
3. User confirms booking.
4. System validates availability.
5. System creates pending booking.
6. User completes payment or chooses supported confirmation method.
7. System confirms booking.
8. System sends confirmation notification.

**Alternative Flow:** Payment fails.

1. System marks payment as failed.
2. Booking remains pending or expires.
3. User is prompted to retry.

**Postconditions:** Booking is confirmed or marked according to result.

---

## 8.4 Use Case: Cancel Booking

**Actor:** Registered Player  
**Goal:** Cancel an upcoming booking  
**Preconditions:** User owns the booking and cancellation is allowed  
**Main Flow:**

1. User opens booking details.
2. User selects cancel booking.
3. System displays cancellation policy.
4. User confirms cancellation.
5. System updates booking status.
6. System releases the time slot.
7. System sends cancellation notification.

**Postconditions:** Booking is cancelled and slot may become available.

---

## 8.5 Use Case: Venue Owner Adds a Court

**Actor:** Venue Owner  
**Goal:** Add a new court  
**Preconditions:** User is authenticated as venue owner  
**Main Flow:**

1. Venue owner opens dashboard.
2. Venue owner selects add court.
3. Venue owner enters court details.
4. Venue owner sets pricing and availability.
5. System validates data.
6. System creates court record.
7. Court becomes available if marked active.

**Postconditions:** New court exists in the system.

---

## 8.6 Use Case: Venue Owner Creates a Flash Deal

**Actor:** Venue Owner  
**Goal:** Offer discounted slots  
**Preconditions:** Venue owner has an active court  
**Main Flow:**

1. Venue owner opens promotions.
2. Venue owner creates a new flash deal.
3. Venue owner selects court, time range, and discount.
4. System validates deal period.
5. System saves promotion.
6. Promotion appears to eligible users.

**Postconditions:** Flash deal is active during configured period.

---

## 9. Firebase Backend Requirements

## 9.1 Authentication Requirements

- Firebase Authentication shall manage user identity.
- Authentication state shall be observed by the iOS app.
- User roles shall be stored in Firestore and/or custom claims.
- Sensitive role changes should be handled by admin or Cloud Functions.

## 9.2 Firestore Requirements

- Firestore shall store app data in structured collections.
- Security rules shall enforce ownership and role access.
- Composite indexes shall be created for common queries.
- Queries shall avoid unbounded reads.
- Pagination shall be used for venue lists, reviews, bookings, and notifications where needed.

## 9.3 Cloud Functions Requirements

Cloud Functions should be used for:

- Booking conflict checks
- Booking creation flow if client-side transactions are insufficient
- Payment webhook processing
- Push notification dispatch
- Expiring pending bookings
- Aggregating ratings
- Calculating venue analytics
- Admin role management

## 9.4 Firebase Storage Requirements

- Images shall be stored in structured paths.
- Storage rules shall prevent unauthorized upload or deletion.
- File type and size should be validated.
- Public image URLs or controlled download URLs shall be used based on security needs.

Recommended storage paths:

```text
users/{userId}/profile/{imageId}
venues/{venueId}/photos/{imageId}
courts/{courtId}/photos/{imageId}
verification/{venueId}/{documentId}
```

## 9.5 Firebase Cloud Messaging Requirements

- FCM tokens shall be stored per user/device.
- Invalid tokens should be removed.
- Users should be able to opt out of promotional notifications.
- Transactional booking notifications should be separated from marketing notifications.

---

## 10. iOS Application Architecture Requirements

## 10.1 Recommended Architecture

The iOS app should use a clean modular architecture. A recommended approach is:

- SwiftUI for UI where possible
- MVVM or a clean architecture variant
- Firebase service layer
- Repository layer for data access
- Dedicated models for domain entities
- ViewModels for screen logic
- Coordinators or navigation management for app flow

## 10.2 Suggested Modules

1. **AppCore**
   - App entry
   - Navigation
   - Environment configuration

2. **Authentication**
   - Login
   - Registration
   - Session handling

3. **UserProfile**
   - Profile management
   - Favorites
   - Settings

4. **Venues**
   - Venue listing
   - Venue details
   - Search and filters

5. **Courts**
   - Court details
   - Availability calendar

6. **Bookings**
   - Booking creation
   - Booking history
   - Booking detail
   - Cancellation

7. **Payments**
   - Payment method selection
   - Payment status
   - Receipts

8. **Notifications**
   - Push notification handling
   - In-app notification list

9. **VenueOwner**
   - Dashboard
   - Venue management
   - Court management
   - Schedule management
   - Promotions

10. **SharedUI**
   - Reusable components
   - Buttons
   - Cards
   - Empty states
   - Loading states

11. **FirebaseServices**
   - Auth service
   - Firestore service
   - Storage service
   - Functions service
   - Messaging service

---

## 11. Search and Filtering Requirements

The system shall support the following filters:

- Sport type
- City
- District
- Date
- Start time
- Price range
- Venue rating
- Indoor/outdoor
- Amenities
- Flash deals

The system should support the following sorting options:

- Nearest
- Lowest price
- Highest rated
- Soonest available
- Most popular

For MVP, the search implementation may use Firestore queries and indexes. For advanced future search, the system may integrate Algolia, Typesense, or another search provider.

---

## 12. Availability and Double Booking Strategy

Because booking conflicts are critical, the system must implement a reliable strategy.

Recommended approach:

1. When a user selects a slot, the client displays availability based on current Firestore data.
2. When user confirms booking, the app calls a Cloud Function or Firestore transaction.
3. The backend checks whether any confirmed or pending valid booking exists for the same court and overlapping time.
4. If no conflict exists, the booking is created.
5. If conflict exists, the system rejects the booking and returns an error.
6. Pending bookings expire automatically after a configured period.

The system shall not rely only on UI-level validation.

---

## 13. Analytics Requirements

The system should track key product and business events.

### 13.1 User Analytics

- App opened
- Signup completed
- Login completed
- Sport selected
- Venue viewed
- Court viewed
- Search performed
- Filter applied
- Booking started
- Booking confirmed
- Booking cancelled
- Review submitted

### 13.2 Venue Owner Analytics

- Total bookings
- Confirmed bookings
- Cancelled bookings
- Revenue summary
- Court utilization
- Popular time slots
- Promotion performance

### 13.3 Technical Analytics

- Crash events
- Failed booking attempts
- Payment failures
- Notification delivery failures
- Firestore permission errors

---

## 14. Error Handling Requirements

**ER-001 — Network Error**  
The app shall show a clear message when network connection is unavailable.

**ER-002 — Booking Conflict Error**  
The app shall inform the user if the selected time slot is no longer available.

**ER-003 — Payment Error**  
The app shall explain payment failure and allow retry where appropriate.

**ER-004 — Permission Error**  
The app shall explain when the user does not have permission to perform an action.

**ER-005 — Missing Data Error**  
The app shall handle missing venue images, ratings, and optional fields gracefully.

**ER-006 — Location Permission Denied**  
The app shall continue functioning and allow manual location/city search if location is denied.

---

## 15. Testing Requirements

## 15.1 Unit Testing

The following logic should be covered by unit tests:

- Price calculation
- Promotion application
- Booking duration validation
- Time slot generation
- Cancellation eligibility
- Search filter logic
- Localization formatting

## 15.2 Integration Testing

The following flows should be tested:

- Authentication
- Venue loading
- Booking creation
- Booking cancellation
- Review submission
- Venue owner court creation
- Notification creation

## 15.3 UI Testing

The following UI flows should be tested:

- New user onboarding
- Login/register
- Browse venue
- Select court
- Complete booking
- View booking history
- Cancel booking
- Switch language

## 15.4 Firebase Rules Testing

Security rules should be tested for:

- User profile read/write permissions
- Venue owner permissions
- Booking access control
- Review creation rules
- Admin-only operations

## 15.5 Acceptance Testing

The MVP shall be considered acceptable when:

- Users can sign up and log in.
- Users can browse venues and courts.
- Users can select available time slots.
- Users can create bookings without double booking conflicts.
- Users can view and cancel bookings.
- Venue owners can manage courts and availability.
- Notifications work for core booking events.
- Arabic and English interfaces are usable.
- Firebase security rules prevent unauthorized access.

---

## 16. MVP Scope

## 16.1 MVP Must-Have Features

The MVP shall include:

1. User authentication
2. User profile
3. Arabic/English support
4. Venue listing
5. Venue details
6. Court listing
7. Availability calendar
8. Booking creation
9. Booking status tracking
10. Booking history
11. Booking cancellation
12. Push notifications for booking events
13. Venue owner dashboard
14. Court management
15. Availability management
16. Basic Firebase security rules
17. Firebase Storage for images
18. Basic analytics and crash reporting

## 16.2 MVP Should-Have Features

The MVP should include:

1. Ratings and reviews
2. Favorite venues
3. Flash deals
4. Friend invitations
5. Venue owner basic analytics
6. Map view
7. Search filters

## 16.3 Future Features

Future versions may include:

1. Android app
2. Web app
3. Public open matches
4. Team profiles
5. Player ratings
6. Amateur leagues
7. Tournament management
8. Coaches marketplace
9. Equipment rental
10. Loyalty points
11. Membership plans
12. Split payments
13. Advanced recommendations
14. AI-based game suggestions
15. Smart waitlist for fully booked slots

---

## 17. Risks and Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Double booking | High | Use transactions/Cloud Functions for booking creation |
| Venue data is inaccurate | High | Provide owner dashboard and verification process |
| Payment integration complexity | Medium | Start with manual confirmation or simple payment flow |
| Low venue adoption | High | Start with a small number of partner venues |
| Firebase cost growth | Medium | Optimize queries and indexes early |
| Poor Arabic UX | High | Design Arabic UI from the start, not as an afterthought |
| Notification spam | Medium | Separate transactional and promotional notifications |
| Users do not have full teams | Medium | Add invite friends and future open-match features |

---

## 18. Success Metrics

The success of Jmatna Sports should be measured by:

- Number of registered users
- Number of active venues
- Number of courts listed
- Booking conversion rate
- Confirmed bookings per week
- Repeat booking rate
- Average booking value
- Venue utilization rate
- Cancellation rate
- User retention
- Venue owner retention
- App crash-free sessions
- Average rating/review score

---

## 19. Suggested Development Phases

## Phase 1 — Foundation

- Project setup
- Firebase setup
- Authentication
- User model
- Localization setup
- Core navigation
- Basic UI system

## Phase 2 — Venue and Court Discovery

- Venue list
- Venue details
- Court list
- Court details
- Firebase Storage images
- Search and filters

## Phase 3 — Booking Core

- Availability rules
- Time slot generation
- Booking creation
- Double booking prevention
- Booking history
- Booking detail
- Cancellation

## Phase 4 — Venue Owner Tools

- Venue owner dashboard
- Manage courts
- Manage availability
- View bookings
- Basic analytics

## Phase 5 — Social and Notifications

- Push notifications
- Friend invitations
- Booking reminders
- Favorites
- Reviews

## Phase 6 — Payments and Promotions

- Payment integration
- Payment status tracking
- Receipts
- Flash deals
- Promotion pricing logic

## Phase 7 — Polish and Launch

- QA testing
- Firebase rule testing
- Performance optimization
- App Store assets
- Production Firebase setup
- Launch monitoring

---

## 20. Acceptance Criteria Summary

The first production-ready version of Jmatna Sports shall be accepted when:

1. Users can register, log in, and manage their profiles.
2. Users can browse venues and courts.
3. Users can search and filter courts.
4. Users can view accurate court availability.
5. Users can create valid bookings.
6. The system prevents double bookings.
7. Users can view and cancel their bookings.
8. Venue owners can manage courts and schedules.
9. Notifications are sent for important booking events.
10. The app supports Arabic and English.
11. Firebase security rules protect user, booking, and venue data.
12. The app is stable enough for App Store release.
13. Core flows are tested on real iPhone devices.

---

## 21. Appendix A — Recommended Sports Categories

Initial sports categories may include:

- Football
- Padel
- Tennis
- Basketball
- Volleyball
- Badminton
- Squash

Future categories may include:

- Table tennis
- Swimming lanes
- Fitness classes
- Martial arts sessions
- Running groups
- Esports rooms

---

## 22. Appendix B — Recommended Amenities

Venue amenities may include:

- Parking
- Changing rooms
- Showers
- Lighting
- Indoor court
- Outdoor court
- Seating area
- Cafe
- Equipment rental
- Prayer room
- Restrooms
- Air conditioning
- Wheelchair accessibility

---

## 23. Appendix C — Example Booking Status Lifecycle

```text
pendingPayment → confirmed → completed
pendingPayment → expired
confirmed → cancelled
confirmed → completed
confirmed → refunded/cancelled if cancellation policy allows
```

---

## 24. Appendix D — Example User Roles

```text
guest
player
venueOwner
admin
```

Role permissions:

| Feature | Guest | Player | Venue Owner | Admin |
|---|---:|---:|---:|---:|
| Browse venues | Yes | Yes | Yes | Yes |
| Book court | No | Yes | Yes | Yes |
| Review venue | No | Yes | Yes | Yes |
| Manage own bookings | No | Yes | Yes | Yes |
| Manage venue | No | No | Own venues only | Yes |
| Manage courts | No | No | Own venues only | Yes |
| Create promotions | No | No | Own venues only | Yes |
| Moderate reviews | No | No | No | Yes |
| Manage users | No | No | No | Yes |

---

## 25. Appendix E — Recommended App Store Positioning

### App Name

Jmatna Sports

### Arabic Name

جمعتنا سبورتس

### Tagline

Book the court. Gather the team.

### Arabic Tagline

احجز ملعبك. اجمع فريقك. العب.

### Short Description

Jmatna Sports helps you discover sports courts, book available time slots, invite friends, and organize your next game with ease.

---

## 26. Final Notes

Jmatna Sports should be built with the mindset that the real value is not only the booking transaction. The real value is helping people gather and play more often.

The MVP should stay focused on the essential loop:

```text
Find court → Choose time → Book → Invite friends → Play
```

If this loop feels fast, reliable, and enjoyable, the product has a strong foundation for growth into a larger sports community platform.

