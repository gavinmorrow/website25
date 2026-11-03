# How to create App Passwords in ATProto (without using Bluesky)

(2026-10-31 through 2026-11-02)

I recently came across [wisp.place], an ATProto-based place to host static
sites. I specifically wanted something that was easy to deploy to from CI, which
it seemed to provide.

[wisp.place]: https://wisp.place

However, it required something called an *App Password*. At first I thought it
was something site-specific, and spent a while hunting through the wisp.place
dashboard for somewhere to create it. Eventually I looked it up, and found my
way to a page in [the spec].

[the spec]: https://atproto.com/specs/xrpc#app-passwords

> App Passwords are a mechanism to reduce security risks when logging in to
> third-party clients and web applications. Accounts can create and revoke app
> passwords separate from their primary password. They are used to log in the
> same way as the primary password, but grant slightly restricted permissions
> to the client application, preventing destructive actions like account or
> changes to authentication settings (including app passwords themselves).

There were one or two other mentions in other places, but they were all vague
and either linked back to that page or didn't link anywhere. (From what I could
gather, it had been deprecated when OAuth support started. Perhaps someone who
was around in the earlier days of ATProto could shed some light on this?) I now
had a good idea of what I was trying to generate, and how it fit into the whole
ATProto/wisp.place system, but no idea how to actually do it.

Since it was something account-level, I first tried to look in my PDS. I'd
recently learned about the [account page] on the reference PDS, and it was
available on my PDS (tngl.sh). However, it was nowhere to be found there. Since
the blog post announcing the account page on the PDS said that "'well,
technically the user interface to the PDS is [goat],'" I looked through all the
options in it for anything mentioning App Passwords. Still nothing.

[account page]: https://atproto.com/blog/pds-account-management
[goat]: https://github.com/bluesky-social/goat

Somewhere in this search, I came across a reference to the Bluesky settings
page. It seemed that the only way to actually create an App Password was through
Bluesky. I didn't have Bluesky, nor did I have any particular desire to sign up
my account for it and/or use it. I also figured that there must be a non-Bluesky
way to create one, since it looked a lot like an ATProto primitive that was
handled by the PDS. Seeing as I don't use the Bluesky PDS, I started hunting for
a way to get my PDS to do it.

Enter XRPC. I don't actually know a ton about it, but I belive that it's
essentially the low-level API calls that make up ATProto. In the documentation
for the Bluesky PDS, I found one called [com.atproto.server.createAppPassword]!
That looked to be exactly what I needed! `goat` even supported XRPC calls:
`goat xrpc post @pds com.atproto.server.createAppPassword name="<name>"
priviledged:=false`. And there we go! A fresh App Password was returned, ready
for use.

[com.atproto.server.createAppPassword]: https://endpoints.bsky.app/#bluesky-app/tag/comatprotoserver/POST/xrpc/com.atproto.server.createAppPassword

I was quite surprised by how little there was written about App Passwords
online. Hopefully this can be useful to someone else who is confused like me.
