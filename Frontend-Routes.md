# Frontend Routes


* `'/'`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

---

* `/spots`
  * `SpotIndex`
    * `SpotIndexItem`

* `/spots/new`
  * `SpotForm`

* `/spots/:spotId`
  * `SpotShow`
    * `ReviewIndex`
      * `ReviewIndexItem`

---

* `/bookings/new`
  * `BookingForm`

* `/bookings/:bookingId`
  * `BookingShow`

---

* `/users/:userId`
  * `UserShow`
    * `BookingIndex`
    * `SpotIndex`
    * `ReviewIndex`
