Tinda360
An offline point of sale for small shops in the Philippines
Ytteria Studios

A shopkeeper should be able to record a sale and check today's earnings
even when the internet connection drops. Tinda360 brings checkout, stock
tracking, customer credit (utang) and daily reports to an Android phone.

How we built it

We built the interface in Flutter. A local SQLite database keeps the
shop's records on the phone. When the cashier completes a sale, the app
updates inventory and uses the saved transaction to calculate reports.
A cashier can enter a barcode manually when camera access is unavailable.

Yumi, the store assistant, runs on the phone. A compact language model
interprets a question and selects a store operation. For a sales question,
the reporting logic calculates the answer from recorded transactions.
This lets a shopkeeper check sales without sending the question or the
sales ledger to a cloud model.

What we verified

We tested an isolated installation on a Samsung phone running Android 17.
After a cash sale and an app restart, the inventory, sales report and
assistant answer agreed. We also tested setup, cart changes and an offline
stock question on an Android 7 emulator with 1.5 GB of memory. Testing on
physical older phones remains a priority.

What grant support could fund

We would expand testing on entry-level phones, evaluate the assistant
with shopkeepers using Filipino and English, and measure checkout time,
stock accuracy and the frequency of incorrect assistant answers.
These are proposed pilot measures. No pilot outcomes are claimed here.

This public overview contains no application source, shop records,
training examples, model weights or signing materials.
