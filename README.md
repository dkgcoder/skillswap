Here is a README you can paste in. On the repository page, click **Add a README**, paste it, replace the live link placeholder with your Vercel URL, and click **Commit changes**. The same text also works as your short note.

````markdown
# SkillSwap: Peer Skill Exchange & Time-Credit Platform

**Roll No:** 2601030029
**Live link:** https://YOUR-VERCEL-LINK.vercel.app
**Source:** https://github.com/dkgcoder/skillswap

Students teach what they know, learn what they need, and pay each other in time credits instead of money. No sign-in is needed. Switch between demo members from the dropdown in the top bar to test both sides of a session.

## Tech stack
Plain HTML, CSS and JavaScript in a single `index.html`. Data is stored in the browser's localStorage, so it survives a page refresh. There is no backend.

## Completed features

**Skill Marketplace**
- 13 skill offers with title, mentor, category, level, duration (30 or 60 min), credit cost, average rating and open slots
- Search by title or mentor, category and level filters, sorting by cost or rating; all work together
- Offers with no open slots show Fully Booked and can't be booked
- A member can't book their own offer

**Credit Wallet**
- Every member starts with 10 credits
- Live balance and a full ledger of bookings, refunds and earnings with date, amount and session
- Balance always equals the starting credits plus the sum of the ledger

**Session Booking**
- Immediate credit deduction and a unique booking ID on confirmation
- Five blocked cases, each with a clear message: not enough credits, slot taken or in the past, 3 active bookings reached, overlapping time with another session, own offer
- One learner per slot

**My Sessions**
- Shows booking ID, skill, mentor, time, credits and status (Booked, Completed, Cancelled)
- Cancellation: full refund at least 2 hours before the start, otherwise 50% rounded down; the slot reopens and a refund is recorded
- One rating (1 to 5) per completed session; the offer's average rating updates

**Mentor Desk**
- Create offers with validation (title, category, level, duration, cost 1 to 5, at least one future slot)
- See bookings on your offers sorted by start time
- Mark a session Completed only after its start time; credits go to the mentor's wallet only then
- A Cancelled session can't be completed

**Extras**
- Reset-demo button, light and dark mode, and responsive layout
- Cartoon-style design with 3D animated coins and an animated people-network background
- Confetti and coin burst on booking confirmed and session completed
- Level badges on offer cards (Beginner, Intermediate, Advanced)
- Live countdown on booked sessions with a warning before free cancellation closes
- Optional coin sound (off by default) and a first-visit onboarding tour

## How to test quickly
1. Book a session as one member and check the balance and ledger.
2. Try each blocked case (own offer, taken slot, overlap, 3-booking limit, low credits).
3. Cancel a session, both well before the start and within 2 hours.
4. Switch to the mentor, complete a session that has started, and check the mentor's wallet.
5. Switch back to the learner and rate the completed session once.
6. Refresh the page to confirm everything is still there.

## AI tools used
Claude (Anthropic) was used to generate and iterate on the code. I reviewed and tested the app myself.

## Known issues
- Demo time slots are created relative to the first time the page is opened, so they become old after about a week. Use **Reset demo data** in the footer to regenerate them.
- Data is stored per browser, so each visitor starts from the demo data.
- A session that has already started can still be cancelled while its status is Booked, with a 50% refund.
- A cancellation within 2 hours of a 1-credit session refunds 0 credits; the 0-credit refund is still recorded in the ledger.
- The 45 min coins are part of the animation only; bookable durations are 30 or 60 minutes as required.
````

Two things to do before you commit this:
- Put in your real Vercel link.
- Check the "How to test quickly" steps on your live site first. I haven't run them, so only keep a claim if it works when you click through. If you find a bug, add it under **Known issues** rather than leaving it out.
