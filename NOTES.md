### 5. A short write-up (`NOTES.md`)
Please include a `NOTES.md` with three quick things — keep it brief, no essays:

- **Explain one fix.** Pick any one of the bugs above and, in a few sentences, say what was actually wrong and how your fix addresses it.

For my end, The last bug I fixed was the number ### 2. The PHP 0 booking bug. Because I overlooked the issue. It shows correctly on the UI but You can only see the issue when it triggers in backend and return the data.
But I easily fixed it by only adding 1 to count also the day 0 or day one to avoid undercharged.

- **Show the failure.** For the double-booking bug (Task 1), give one concrete example — just the dates — of a booking the *original* code **wrongly allowed**, but that your fix now correctly **blocks**. One line is fine.

example date that wrongly allowed is 01-11-2026 to 01-16-2026
because start_b <= start_a <= end_b it only checks the start_a(booked.from) if the date is after start_a it returns true. 

- **AI use (this won't count against you).** Tell us roughly what you used AI tools for, if anything — and, importantly, **how you checked that its output was correct.** We use AI here every day; we're just looking for people who understand what they ship, not people who avoided the tools.

Mostly in debuging I havent used AI as I dont have any subscription.
But I use AI(Chatgpt and Claude) free plan for like in task one. to explain further the old code why it is not correct and what is overlapping in booking system about. and let The AI research what is commonly used on Overlapping Booking code.

In my Vscode Copilot is free and its suggesting solutions or predicting my next code.
I just read first copilot's suggestion and check it if its right or wrong.

