---
title: Migrating away from 1Password
date: 2026-11-30
---

I downloaded "1Password for iPhone" (then an app from "Agile Web Solutions")
on September 10th, 2008. I was trying out all the apps for my new iPhone 3G
that I had just gotten. And 1Password was one of those favorites of everyone.
I don't remember my setup back then exactly but for a while I ran
["Wallet"][wallet] as my password manager of choice on then Mac OS X and only
consolidated to 1Password everywhere in 2012 or so. Starting with the then
built-in local wifi sync between my iPhone and my laptop. So depending on how
you want to see it, I was a 1Password user for 14 - 18 years. I'm saying "was"
because I'm not anymore. A couple of months ago they released a very proud
statement about how they are sponsoring a Linux "distribution" that is awful
and hateful in so many ways. I won't repeat all of it here since others have
done a [much better job detailing it already][tante]. I emailed 1Password
about it and wanted to voice my disagreement as a customer with them and got
the same canned response that seemingly everyone got. So I decided that
doesn't work for me and told them that I would cancel my subscription. And
that's what I did.

## What now?

I had some time before my subscription would run out next summer, but I didn't
wanna put this one off. And so with that the search started for what I wanna
use instead to store my passwords. I looked at all the usual suspects like
[dashlane][], [bitwarden][], and also the [keepass][] app and ecosystem. I
read the reddits and the blogs and talked to friends about it. I tried to
weigh things like what a company currently stands for, the flexibility to
change things when their stance changes, and whether or not there is an option
to self host parts or all of it. And as I was researching and reading through
what people were using I realized for myself that I didn't wanna put my
passwords into another proprietary format and would like to have the option to
self host the syncing storage. So for me that meant the only real solution was
to go with the [keepass][] format.

And with that the next decision was which clients to use. The most important
platforms that needed to be supported for me were (and still are) iOS and
macOS. And from what I had found the strongest contenders with the most active
user base, maintained status, and information about external security testing
and assessment there were [Keepassium][keepassium] and [Strongbox][strongbox].
So I installed the trial versions of both apps to get a feel for how I would
like them. I exported my whole 1password database to the "1pux" format, and
[imported it via Strongbox][strongbox_import] into a keepass database. And it
went pretty smoothly. At first I just used the apps with my actual passwords
on macOS and a dummy database on iOS because I wasn't sure yet how I felt
about putting my passwords on iCloud Drive. This was for about a week or so. I
would default to using either Strongbox or Keepassium whenever I needed a
password on the laptop and still use 1password on iOS and have some local
testing databases to try out the apps as well. And slowly I got a feel for the
apps. With that I decided to try the syncing with some extra security. I
changed the Keepass database to require a key file in addition to the password
(out of an abundance of paranoia) and put it on iCloud Drive. By then I had
mostly settled on Keepassium (more on that later) so I only set the database
up in there. And then I started using it for real on iOS as well.

## Verdict

Keepassium has been my main password manager for many weeks now. And I have to
say it's been pretty smooth and I don't really miss 1password. There are some
minor inconveniences like any passwords despite the main one on an item are no
longer concealed (shown as *** until you click "show"). But that's a quick fix
whenever I see find one of those entries. So I don't mind it that much. The
other thing is the fact that I now enter my main database password much more
often because the Touch ID/Face ID integration is mostly on the app level and
not on the database level. So while I can unlock the app easily, I then still
have to enter my password to unlock the database. I'm sure I can technically
change that and have the app cache the password for longer. But to be honest I
don't mind the muscle memory exercises of typing the database password more
often. And I don't need passwords often enough that it annoys me either.

Another thing I need to mention in addition is that I don't really use
passkeys that much. So I have not made any larger attempt to migrate them. I
decided that I wanted to also test having passkeys and TOTP on a hardware key.
So I got a new [Yubikey 5C + NFC][yubikey] for myself and changed some
passkeys to that. And whenever I find another login where I still have a
passkey in 1password, I just migrate it then. So that hasn't been a big
problem for me. I know the keepass format and Keepassium also have passkey
support, but I just found the prospect of having them on my yubikey more fun.
I've also been moving TOTP over to the yubikey as well and kinda really like
having the option to generate them on the phone or laptop.

One thing I haven't really bothered with either is family sharing. We've used
1Password for that to some extent but not enough that we needed to find a
solution right away. Presumably a new keepass database file on a shared iCloud
Drive folder would work pretty well. I'm also still considering self hosting
the sync via WebDAV or something like that (which I have done in the past when
I used [Omnifocus][of_post]), but that's also a future me problem.

And one thing I really like as well is the fact that the database is just one
file now (2 if you count the key file). So I can more easily integrate it into
my regular backup flow and know that if the file is included in the right
location, it's getting backed up as well. And not relying on a company to do
it properly or have it somewhere in an app folder.

Overall I have to say I'm really happy with the move. Keepassium is nice so
far and I like the feel of having a database file that I can put somewhere or
backup without too much being hidden from me. The decision for Keepassium was
also kind of a coin flip because both Strongbox and Keepassium are really nice
apps. In the end I went with Keepassium because it seemed a little bit more
actively maintained and I liked the password copy UX a tiny bit more. But
honestly I don't think you can go wrong with either one.



[keepass]: https://keepass.info/
[strongbox]: https://strongboxsafe.com/
[strongbox_import]: https://strongbox.reamaze.com/kb/migrate-your-data/move-your-data-from-1password-to-strongbox
[keepassium]: https://keepassium.com/
[wallet]: https://www.acrylicapps.com/wallet/mac/
[tante]: https://tante.cc/2026/09/11/power-grab/
[bitwarden]: https://bitwarden.com
[dashlane]: https://www.dashlane.com/
[yubikey]: https://www.yubico.com/product/yubikey-5c-nfc/
[of_post]: https://unwiredcouch.com/2014/05/13/omnifocus.html
