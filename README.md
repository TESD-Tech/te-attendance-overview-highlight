# TE Tech - Attendance Overview Enhancements

A simple plugin to highlight the current day on the student's Attendance Overview page.

## Features
* **Highlights & Navigation:** Highlights Today, Yesterday, Entry Date, and Exit Date, plus adds "Jump to Today" and "Jump to Yesterday" buttons.
* **Standardization:** Set District and School-level default colors.
* **Access Control:** Admins can lock settings for all users. A dedicated admin page (`System > Attendance Highlights`) controls which Security Groups can manage these defaults.
* **Server-Side Storage:** Settings are saved directly to PowerSchool preferences rather than relying on local browser cookies.

## Version History

* **26.07.05** - Major Standardization Update! Added District/School defaults with locking, role-based admin page under System > Attendance Highlights, native page cataloging, and server-side preference storage.
* **25.07.02** - Corrected upload to PS Exchange
* **25.7.0** - Corrected upload to PS Exchange
* **25.2.0** - Corrected Jumps. Thanks Vicki!
* **25.1.3** - Normalized the date DATs. Thanks again, Rich! ;D
* **25.1.2** - Added Exit Date and refactored code.
* **25.1.1** - Added Entry Date highlight, color picker for highlights, and highlight toggle. Migrated to non-JS yesterday picker. Thanks, Rich Moeller!
* **25.1.0** - Added non-chromatic distinction between today and other days, yesterday is now light blue.
* **24.4.15** - Added "Jump to Today" button!
* **24.4.10** - Removed errant tilde.
* **24.4.9** - Switched to a PS DAT code / CSS method provided by Jim Parsons. Thanks, Jim!

## Contributing

Pull Requests Accepted:
https://github.com/TESD-Tech/te-attendance-overview-highlight.git
