# WordPress Security Checklist

The checks I run to keep a WordPress site safe, from first install to monthly maintenance. Most WordPress compromises come from outdated software and weak accounts, not from zero-day exploits.

## Accounts

- [ ] Strong, unique password for every admin account
- [ ] Two-factor authentication on all admin users
- [ ] No user named admin, and the fewest admins possible
- [ ] Delete inactive users, downgrade roles people no longer need

## Updates

- [ ] WordPress core, themes and plugins updated promptly
- [ ] Remove plugins and themes you do not use, inactive code is still attack surface
- [ ] Only install plugins from trusted sources with recent updates

## Hardening

- [ ] HTTPS everywhere with a valid certificate
- [ ] Disable file editing in the dashboard (`DISALLOW_FILE_EDIT`)
- [ ] Correct file permissions, wp-config.php not world readable
- [ ] Limit login attempts and protect the login page
- [ ] Disable XML-RPC if nothing needs it
- [ ] Hide the WordPress version where practical

## Backups

- [ ] Automated backups of files and database, stored off the server
- [ ] Test restoring a backup before you ever need it
- [ ] Keep several restore points, not only the latest

## Monitoring

- [ ] Security plugin or server level monitoring for file changes and logins
- [ ] Review admin users and scheduled posts regularly
- [ ] Watch for unknown files in uploads and wp-content
- [ ] Check Google Search Console for security warnings

## If a site is hacked

1. Take a full backup of the infected site for investigation
2. Change all passwords: WordPress, hosting, database, FTP and email
3. Reinstall core, theme and plugins from clean sources
4. Remove unknown users, files and scheduled tasks
5. Update everything, then monitor closely for two weeks

Prevention is mostly boring habits done on time. That is exactly why it works.

## Verification steps

After hardening, confirm the changes took effect:

- Visit the site logged out and confirm HTTPS loads with no warnings
- Try the old admin username and confirm it no longer exists
- Check that /wp-admin redirects to login and login attempts are limited
- Confirm a fresh backup completed and is stored off the server
- Review the security plugin log for blocked attempts
