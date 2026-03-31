Project Overview (Detailed)

The Smart Parking Finder with Booking & QR Verification is a web-based application designed to simplify the process of locating, reserving, and accessing parking spaces in urban environments. The system combines map-based navigation, parking slot visualization, and a simulated secure booking mechanism to deliver a smooth, end-to-end user experience.

🧭 Core Idea

Instead of users randomly searching for parking (which wastes time and fuel), this system provides:

A real-time-like view of nearby parking availability
A guided navigation system to reach the selected slot
A structured booking flow that mimics real-world secure systems (OTP + QR)

The goal is not just visualization, but to simulate how a modern smart parking ecosystem would function in practice.

🗺️ System Functionality Breakdown
1. User Location & Map Interaction

The application initializes an interactive map using the Google Maps JavaScript API. It attempts to fetch the user’s current location using the browser’s Geolocation API.

If permission is granted → user location is shown on the map
If denied → a fallback location is used

The map supports:

Zooming and panning
Dynamic marker rendering
Viewport adjustment based on selected points

This module acts as the foundation layer for all other features.

2. Destination Selection

Users can define where they want to go using:

A search input (Places Autocomplete)
Or direct interaction with the map

Once selected:

A destination marker is placed
Coordinates are stored in application state

This enables the system to calculate routes and filter nearby parking options.

3. Parking Slot Discovery

Parking data is simulated using mock datasets, representing nearby parking spaces with attributes such as:

Location (latitude/longitude)
Availability status
Basic metadata (ID, name)

These slots are displayed as color-coded markers:

🟢 Available
🔴 Occupied
🟡 Limited

Users can click on any marker to view details and initiate booking.

This module represents the core functionality of the system.

4. Route & Navigation

Once a parking slot is selected, the system calculates a route from:

User Location → Selected Parking Slot

Using the Google Directions API, the application:

Draws a route polyline on the map
Displays estimated travel time (ETA)
Shows distance

This gives users a navigation-like experience similar to Google Maps or Uber.

5. Booking System (Simulated)

When a user selects a parking slot and clicks “Book Now”, the system initiates a simulated booking process:

A unique booking ID is generated
A random OTP is created and shown (simulating SMS/email delivery)

The user must:

Enter the correct OTP
Complete verification within a limited timeframe

Only after successful OTP validation:

The booking is confirmed
The system proceeds to generate a QR code

This simulates a secure authentication flow without requiring external services.

6. QR Code-Based Entry (Simulated)

After booking confirmation:

A QR code is generated using the booking ID
This QR acts as a digital access pass

Since real scanning hardware is not implemented, the system includes a:

👉 “Simulate Entry” button

When triggered:

The system validates the booking
The parking slot status is updated to Occupied

This mimics how QR-based access systems work in real smart parking setups.

7. Booking Management

The application allows basic booking control:

Cancel Booking
Releases the slot
Resets booking state
Reschedule
Clears current booking
Allows selection of a new slot

All updates are reflected immediately in the UI, simulating real-time behavior.

8. State Management & Integration

All modules are connected using a centralized state (React Context), storing:

User location
Destination
Parking slots
Selected slot
Booking details

This ensures:

Consistent data flow
Instant UI updates
Smooth interaction between components
