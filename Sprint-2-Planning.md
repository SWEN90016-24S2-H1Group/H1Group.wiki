# Sprint Planning for Sprint 2

**Date:** 09/09/2024  
**Attendees:** Everyone

## Sprint Goal

To implement key booking functionalities including a temporary hold feature for customers, an enhanced booking management interface for administrators, and refined booking processes to improve user experience and efficiency in handling reservations.

## User Stories for Sprint 2

**U09:**  
*As a customer, I want to temporarily hold a booking for 2 days so that I can finalize my plans and confirm the reservation later.*

**U10:**  
*As an admin user, I want to view and manage all bookings in the system so that I can track, update, and ensure the accuracy of booking statuses.*

## Sprint Objectives

### Implement Booking Hold Feature
- Develop functionality to allow customers to place a temporary hold on a booking for up to 2 days.
- Ensure the system handles automatic release of held bookings if not confirmed within the specified timeframe.

### Develop Admin Booking Management Interface
- Create a user interface for administrators to view and manage all bookings in the system.
- Implement search, sorting, and filtering options to enable efficient tracking and updates of booking statuses.
- Allow admin users to perform actions based on the booking status, such as confirming, releasing, or canceling bookings.

## Sprint Deliverables

### Booking Hold Feature
- A completed feature allowing customers to hold a booking for 2 days, with automated systems to manage release if not confirmed.

### Admin Booking Management Interface
- A comprehensive interface that provides the following functionalities:
  - **View Bookings:** Admins can see all bookings, with options to search by booking ID, customer name, or email.
  - **Sort Bookings:** Ability to sort bookings by creation date (ascending/descending).
  - **Filter by Status:** Admins can filter bookings by status (CONFIRMED, ONHOLD, CANCELLED).
  - **Action Buttons:** Bookings will have different actions available based on their status:
    - **ONHOLD:** Options to RELEASE or CONFIRM.
    - **CONFIRMED:** Option to CANCEL.
    - **RELEASED/CANCELLED:** No further actions permitted.
  - **Detailed View:** Each booking will have a "View Booking" button to see customer details, room types booked, and check-in/check-out dates.
