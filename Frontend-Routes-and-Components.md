## Routes
- `/` - Homepage
- `/login` - Log in form
- `/signup` - Sign up form
- `/listings` - Listings index page
- `/listings/:litingId` - Listings show page
- `/bookings/` - Bookings index page for a specific user
- `/bookings/:id` - Booking show page

## Components

### Component Hierarchy
- `Root`
  - `App`
    - `NavBar`
    - (main components goes here)
    - `Footer`

### Main Components
- Session
  - `SessionForm` - for log in & sign up
- Listings 
  - `ListingIndex`
    - `ListingIndexItem`
  - `ListingShow`
    - `CreateBookingForm`
    - `EditBookingForm`
    - `ReviewForm`
    - `ReviewIndex`
      - `ReviewIndexItem`
- Bookings
  - `BookingIndex`
    - `BookingIndexItem`
