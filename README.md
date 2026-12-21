# Barberim.uz - Telegram Mini App MVP ✂️

An all-in-one Telegram Mini App for barbers and clients to manage haircut appointments, working schedules, and direct social media referral links in Uzbekistan.

---

## 🌟 Key Features

### 💈 Barber Admin Panel
- **Profile Setup**: Manage barber name, phone, bio, and salon address.
- **Service Management**: CRUD operations for services (Name, Duration in mins, Price in UZS).
- **Working Schedule**: Configure working days, start/end hours (e.g., 09:00 - 20:00), and lunch break times (13:00 - 14:00).
- **Booking Management**: Calendar list view of active bookings with client name, phone number, selected services, time slot, and status controls (Complete / Cancel).
- **Social Referral Link Generator**: Dedicated 1-click button to copy unique Telegram link (`t.me/BarberimBot?start=barber_{id}`) for Instagram Bio & Telegram channels.

### 📱 Client Interface
- **Direct Booking Flow**:
  1. Opens Mini App directly on the shared Barber's Profile.
  2. Selects one or multiple services with real-time total duration & price calculation.
  3. Chooses date from horizontal datepicker.
  4. Selects open time slot calculated dynamically based on total duration, working hours, lunch break, and existing bookings.
  5. Confirms booking with phone number.
- **Booking Management**: View upcoming appointments and past booking history with cancellation option.
