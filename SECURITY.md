# Security policy

## Supported versions

Only the [latest release](https://github.com/mizuiroame/kaireader/releases/latest)
gets security fixes. Please check that a problem still happens with it before
reporting.

## Reporting a vulnerability

Please don't open a public issue for a security problem. Report it privately
instead: on this repository's **Security** tab, choose **Report a
vulnerability**. Say which version you used, what you did and what happened,
and, if you can, attach the file or the server answer that shows it (a book, a
comic, an OPDS catalog page, a feed, a WebDAV listing).

KaiReader is a hobby project kept by one person. Reports are read and answered
as time allows; once a fix is released, the report can be made public, and
you're credited in the release notes unless you'd rather not be.

## Scope

In scope: KaiReader's own code and how it uses its libraries. For instance, a
book, a feed or a server's answer that can crash KaiReader or make it run code,
read or write files outside what it should, or send a password where it
shouldn't.

Out of scope: kaiHEN, the console's system software, the servers themselves
(Calibre-Web, Kavita, Komga, Samba, Windows sharing, WebDAV, FTP and SFTP
servers, the free catalogs, news sites) and bugs that belong to a bundled
library alone (please report those upstream too; KaiReader updates them when
there's a fix).

## How KaiReader handles your data

**[docs/security.md](docs/security.md)** has the details: the old libcurl it
has to use, how the network folder's and book server's passwords are kept on
the card, certificate checks, signed SMB, remembered SFTP keys, the limits on
what servers send, how updates are checked, and how books are read. In short:

- **What it connects to.** Only what you set up: the network folder, the book
  server, the free catalogs while Free books is open, and the news feeds you
  follow. Plus GitHub, for the update check, once a day (it can be turned off
  in Settings > About) and when you look for one.
- **News.** KaiReader asks each feed you follow for its stories when you go to
  the news (once a session) or press **Y**. When you open a story, its pictures
  (up to 20) come from the addresses the feed gives; **A** (Read the full
  article) brings the story's page from its site. Sites see a request from
  KaiReader, as from any feed reader; no account or cookie is sent. A feed is
  read up to 8 MB, an article's page up to 6 MB and a picture up to 6 MB, and at
  most 500 stories of a feed. Suggested feeds aren't contacted until you follow
  one. Certificates are checked, unless you turn **Certificate check** off for
  one feed (for a site of your own).
- **What's kept on the card**, in `config/`: your settings, library, reading
  places, bookmarks, the followed feeds (`feeds.txt`) and their last stories,
  and the accounts. Nothing there is encrypted: whoever has the card can read
  all of it, and an SMB password's hash or an encoded WebDAV, FTP or SFTP
  password is as good as the password (see the
  [details](docs/security.md#passwords-on-the-card)).

## Untrusted input

Books and comics are parsed by MuPDF and the libraries it uses, and libarchive
for comics; feeds and articles by KaiReader's own length-checked readers. The
`.nro` is built with `-fstack-protector-strong` and `-fwrapv`, and the host
tests run under AddressSanitizer and UndefinedBehaviorSanitizer.

The clearest known risks are the old libcurl (7.69.1, devkitPro's package) that
every web request goes through, and a malformed or hostile book. Use servers
and feeds you trust, prefer your own network and `https://`, and only open books
from sources you trust.
