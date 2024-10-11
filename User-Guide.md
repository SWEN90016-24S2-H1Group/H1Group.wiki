## User Guide for Hotel System
### 1. User Sign Up
**Role**: Customer, Franchisee  
**Description**: Customers and franchisees can sign up through a registration form.  
**Steps**:
1. Click 'dont't have an account?' and Go to the registration page and fill in the required details (name, email, phone number, etc.).
<img width="1187" alt="截屏2024-10-11 下午7 10 32" src="https://github.com/user-attachments/assets/7e4ebadd-aedd-4bf9-8631-c10238d6b2b0">
2. Upload an identifying document (e.g., ID card).
<img width="804" alt="截屏2024-10-11 下午7 12 18" src="https://github.com/user-attachments/assets/0ffb42de-9d33-4ba0-8010-d4f7d4c08b00">
3. Click **Register** to complete the process.
4. A confirmation email will be sent for account verification.
5. Verify the account using the provided OTP in the email.

### 2. Capturing Customer Information
**Role**: Customer, Franchisee  
**Description**: Capture essential information before making a booking.  
**Steps**:
1. Log in to the platform and navigate to the **Profile** or **Customer Information** section.
2. Fill in details like name, age, contact information, and passport number.
3. Ensure that both shipping and billing addresses are accurate.
4. Save the information before proceeding to booking.

### 3. Importing Inventory of Hotels
**Role**: Admin  
**Description**: Import hotel data using a CSV file.  
**Steps**:
1. Navigate to the **Import Inventory** section in the admin dashboard.
2. Click **Upload CSV** and select the file containing hotel details.
3. Ensure the CSV includes Hotel Name, Address, Room Types, Availability, Contact Info, and Pricing.
4. Click **Import** and verify the uploaded data.
5. Confirm the import to update the hotel listings.

### 4. List/Search/Filter for Hotels
**Role**: Customer  
**Description**: View and filter available hotels.  
**Steps**:
1. Go to the **Hotels** page from the main menu.
2. Use filters for city, star rating, or price range to narrow the search.
3. Use the search bar to find a hotel by name.
4. Click on a hotel result to view room availability and details.
5. Click the **Book** button next to a room type to proceed with the booking.

### 5. Create a Booking Hold
**Role**: Customer  
**Description**: Temporarily hold a booking for up to 2 days.  
**Steps**:
1. Select a hotel and desired room type.
2. Choose check-in and check-out dates.
3. Review room availability and select the number of rooms.
4. Click **Hold Booking** to reserve the room temporarily.
5. A booking ID with **ONHOLD** status will be generated.
6. The hold expires after 2 days if not confirmed.

### 6. Create a Booking List
**Role**: Admin  
**Description**: View and manage all bookings.  
**Steps**:
1. Access the **Booking List** from the admin dashboard.
2. Search for bookings using Booking ID, customer name, or email.
3. Sort bookings by creation date or filter by status (**CONFIRMED**, **ONHOLD**, **CANCELLED**).
4. Click **View Booking** to see detailed information for each booking.
5. Use the **Confirm** or **Cancel** buttons based on the booking's current status.

### 7. Booking Confirmation/Cancellation
**Role**: Customer, Admin  
**Description**: Confirm or cancel bookings and update inventory.  
**Steps**:
1. For **Confirmation**:
   - **Customers**: Select a booking under **ONHOLD** and click **Confirm**.
   - **Admins**: Navigate to the booking list and click **Confirm** for the chosen booking.
   - An email will be automatically sent to the customer with the confirmation details and invoice.
2. For **Cancellation**:
   - **Customers**: Click **Cancel** for a booking under **CONFIRMED** or **ONHOLD**.
   - **Admins**: Access the booking list and click **Cancel**.
   - An email with cancellation details is sent to the customer.
3. Inventory updates automatically after each confirmation or cancellation.

### 8. Verify the User of the Portal
**Role**: Admin, Franchisee, Customer  
**Description**: Ensure user verification for security.  
**Steps**:
1. During registration or booking, the user receives an OTP via email or SMS.
2. Enter the OTP in the verification field when prompted.
3. Click **Verify** to complete the process.

### 9. Email Functionality
**Role**: Admin  
**Description**: Automatically send emails for key events.  
**Scenarios**:
- **Welcome Email**: Sent when a new franchisee registers, highlighting key features and benefits.
- **Booking Email**: Sent to customers when a booking is created, including details such as booking ID, hotel name, room type, and dates.

**Steps**:
1. Ensure the email templates are configured in the **Email Settings** of the Tourfic plugin.
2. Check the **Email Logs** section to verify that emails are being sent correctly.
3. Customize email content if necessary using the available template editor.

---

This markdown version maintains the structure and clarity needed for each user story and is formatted for easy reading and reference. Let me know if any adjustments are needed!