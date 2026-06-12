# bookasession-invite

Landing page for **BookaSession** (Sessions - Scheduler) referral links, served via GitHub Pages at:

```
https://joeylee-22.github.io/bookasession-invite/?hostUID=<uid>
```

The iOS app shares this link in referral texts (see `ReferringView.swift` / `SelfInviteView.swift` in the app repo). When tapped, the page:

1. Tries to open the app via the `bookasession://invite?hostUID=<uid>` custom URL scheme.
2. If the app isn't installed, redirects to the App Store after ~1.6s:
   <https://apps.apple.com/app/id6776102950>
3. Also shows a manual "Get it on the App Store" button and a Safari smart banner.

`.well-known/apple-app-site-association` is groundwork for universal links
(`5982DZUBFJ.com.jlee.BookALesson`); they only activate if the app adds the
Associated Domains entitlement (`applinks:joeylee-22.github.io`).

This repo replaces the old `tw13572468/lessonappinstall` page, which had a broken
App Store fallback.
