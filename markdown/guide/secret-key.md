---
title: "The secret key"
description: "Set ACCESSBAY_SECRET before going live, what happens without it, and how to change it safely."
---
AccessBay protects the licence keys, tokens and service credentials it stores with keys derived from one site secret,
`ACCESSBAY_SECRET`. The secret lives in your server configuration or in a key file on disk, never in the database, so
a database backup or leak alone can't open what it protects. It does not depend on WordPress's salts: changing those leaves AccessBay alone.

## Set the secret

1. Generate 32 random bytes:

   ```sh
   openssl rand -base64 32
   ```

2. Add the result to `wp-config.php`, above the line that says "That's all, stop editing!":

   ```php
   define( 'ACCESSBAY_SECRET', 'paste-the-value-here' );
   ```

   Or set an environment variable named `ACCESSBAY_SECRET` for PHP. When both exist, the constant wins.

3. If the site has already run AccessBay without a secret, move its records to the new key:

   ```sh
   wp accessbay keys rotate
   ```

The value must decode to exactly 32 bytes: base64, base64url or 64 hexadecimal characters. Anything else is refused
and Site Health reports it as critical.

<!-- screenshot: Site Health showing the "AccessBay secret and key ids" test as passed -->

Keep a copy of the secret somewhere safe and separate from your database backups. Without it, the records it protects
can't be read.

## The secret key file

Activating AccessBay writes no file. If no secret is defined, an administrator creates the key file under **Tools >
AccessBay secret key** (the **Create the secret key file** button) or with `wp accessbay keys init`. It never replaces
a secret that already exists. On that screen, **Download the recovery key** (you confirm with your password) gives you
the key that restores the file on a new server.

- **Where it lives:** in a folder named `accessbay-private`, in the folder above WordPress (outside the web root). If
  that isn't possible, in `wp-content/accessbay-private`.
- **A file inside `wp-content`:** AccessBay checks that the web can't read it. Until that check passes, live mode does
  not count it as a secret.
- **A constant or environment secret wins.** With `ACCESSBAY_SECRET` defined, AccessBay creates no new file.

Run these commands as the web server user, not as root.

- `wp accessbay keys recovery` prints a recovery key. Save it offline, outside the WordPress folder:
  `( umask 077; wp accessbay keys recovery > ~/ab-recovery.txt )`.
- `wp accessbay keys restore < ~/ab-recovery.txt` creates the key file again from a recovery key, for example on a new
  server.
- `wp accessbay keys rotate --generate` makes a new key file secret and moves every record to it. The old file stays as
  a `.previous` copy until every record has moved.
- `wp accessbay keys init --force-new --yes` makes a new secret even though records exist under one nobody holds. Those
  records become unreadable, so use it only as a last resort.

## Without the secret

- **In test mode**, AccessBay generates a key and stores it in the database, so you can try things out. Site Health
  warns that a generated test-mode key is in use.
- **In live mode**, AccessBay refuses to issue live licences or save live credentials until it has a secret: `ACCESSBAY_SECRET`, or a key file that passed its check.
  Site Health reports it as critical, and requests that need it answer `503` with the error code
  `accessbay_temporarily_unavailable`, which means "try again later", never "your key is invalid".

## Change the secret

1. Move the current value into `ACCESSBAY_SECRET_PREVIOUS`, so existing records stay readable. Several old values can
   be listed, separated by commas.
2. Set a new `ACCESSBAY_SECRET`.
3. Run `wp accessbay keys rotate`. It moves every record to the new key and ends with "Every record is under key id
   …". If it warns that records are still under an older key id, run it again. Once it succeeds, you can remove the
   old value from `ACCESSBAY_SECRET_PREVIOUS`.

If records were protected by a secret that is no longer configured, Site Health reports it as critical and those
records answer `503` until you add that secret to `ACCESSBAY_SECRET_PREVIOUS`.

## The public signing key

AccessBay also signs some of its answers so that client software can check they really came from your site.
`wp accessbay keys show` prints the public half of that signing key. It doesn't change when you change the secret.
