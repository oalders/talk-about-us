# Lintwell: catches the config mistake before your pager does

Last spring, a volunteer at a small food bank pushed a one-character typo to
their scheduling app's config. Nobody noticed until Saturday morning, when
forty volunteers showed up to a locked warehouse because the shift
reminders had gone out with the wrong date.

Lintwell would have flagged that typo before it was merged.

Lintwell reads your YAML and TOML config files and checks them against the
schema your app actually uses. It runs in about two seconds on a typical
repository, and it tells you the line and the reason: "shift_date expects a
date, got the string '2025-13-04'."

Don't take our word for it. Run `lintwell check .` on your own repository.
It's free, open source, and takes no setup. If it finds nothing, you've lost
two seconds.
