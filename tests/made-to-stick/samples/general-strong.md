# Lintwell: catches the config mistake before your volunteers do

Last spring, a volunteer at a small food bank pushed a typo that swapped two digits in
their scheduling app's config, turning `2025-03-14` into `2025-13-04`. The app
couldn't read the date, so it quietly skipped sending shift reminders.
Nobody noticed until Saturday morning, when forty volunteers showed up to a
locked warehouse.

We ran Lintwell on that exact commit afterwards. It flagged the line in under
two seconds.

Lintwell reads your YAML and TOML config files and checks them against the
types your app's code already declares, so there's no schema to write. It
tells you the line and the reason: "shift_date expects a date, got the
string '2025-13-04'."

Don't take our word for it. Run `lintwell check .` on your own repository.
It's free and open source. If it finds nothing, you've lost two seconds.
