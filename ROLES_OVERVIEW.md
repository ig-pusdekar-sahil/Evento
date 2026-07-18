# 🎭 Evento - Roles Overview

The project is designed around three main user roles. Here is a breakdown of what each role does and their capabilities within the application:

## 👨‍🎓 1. Student Role
**Purpose:** Attend events and stay updated with what's happening on campus.

### What they can do:
- Browse a list of all upcoming, approved events.
- View the public events calendar.
- Register for events (the system automatically enforces capacity limits so they can't register if it's full).
- View a list of events they are currently registered for.
- Unregister from an event if they can no longer attend.

**Demo Login:** `student@demo.com` / `demo123`

---

## 👔 2. Club Admin Role
**Purpose:** Organize events specifically for their assigned club and secure venues for them.

### What they can do:
- Create new events hosted by their club.
- Edit or delete their own club's events.
- Submit **Venue Booking Requests** for the events they create.
- Track the status of their booking requests (to see if the Super Admin marked them as Pending, Approved, or Rejected).
- Cancel their own bookings.

**Demo Login (e.g., Tech Club):** `techclub@demo.com` / `demo123`

---

## 👑 3. Super Admin Role
**Purpose:** Manage the entire system, ensure there are no venue conflicts, and oversee all users.

### What they can do:
- **Booking Management:** This is the most crucial role. They receive all venue booking requests from Club Admins and must **Approve** or **Reject** them. The system helps them by automatically preventing double-booking for the same venue and time.
- **Venue Management:** They can add new venues (e.g., adding a new "Seminar Hall"), edit venue capacities, or delete venues.
- **User Management:** They can view all registered users and change their roles (e.g., promoting a Student to a Club Admin).
- **Analytics:** They have access to a dashboard showing system-wide statistics, event popularity, and venue utilization charts.

**Demo Login:** `admin@demo.com` / `demo123`

---

## 🔄 How it all connects (The Workflow):
1. A **Club Admin** decides to host a workshop.
2. They create an event and request a venue.
3. The **Super Admin** reviews the request and approves it.
4. The event goes live on the public calendar.
5. **Students** see the event and register for it.
