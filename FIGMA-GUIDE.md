# Building your Spacez Figma submission

Everything in this kit comes from the prototype. Screens are 390 x 844 (iPhone 13/14), exported at 2x for sharpness.

## 1. Make your copy
1. Open the Figma link Spacez sent you.
2. Click the file name at the top, then **Duplicate to your drafts**.
3. Rename it, for example "Spacez design assignment – [Your name]".
4. **Put your screens next to theirs.** The kit is matched to their Figma: bottom tab bar, serif villa names, amenity tags, wishlist date and guest chips, Lexend, Crimson Pro for villa names, copper #C26B3E, brown #854A2B and text #4C4E4B sampled from their exports. Your trip list builds on their **Wishlist** page, so place it right after their Wishlist frames.

## 2. Set up a page
Add a new page called **My submission**, with three areas from left to right:
1. **Notes**: paste `NOTES-paste-into-figma.txt` into a text box (about 600 px wide).
2. **Main flow**: screens 01 → 05 in a row, then 06, 07 and 08 below as supporting screens.
3. **Extra explorations** (optional): the problem2 and problem3 folders, clearly labelled as beyond the brief.

## 3. Put each screen in a phone frame
For each PNG in `screens/problem1-main-flow`:
1. Press **F** (Frame tool) and pick **iPhone 13 / 14** (390 x 844) in the right panel.
2. Drag the PNG into the frame.
3. With the image selected, set **X 0, Y 0, W 390, H 844**. The PNGs are 2x, so they shrink to fit exactly.
4. Rename the frame to match the file name, for example `03-sold-out-failure`.

Want editable layers instead of images? Deploy `index.html` (step 6), then import the URL with a website-to-Figma plugin such as html.to.design at 390 px wide. Clean up the layers afterwards.

## 4. Wire up the clickable prototype
1. Switch to the **Prototype** tab (right panel).
2. For each row below, draw a rectangle (**R**) inside the frame at the given position. Set its fill to 0% opacity and name it `hotspot`.
3. Drag the blue **+** circle from the hotspot to the target frame. Set **On tap → Navigate to**, animation **Smart animate**, 250 ms.
4. Select frame `01-trip-list`, and in the Prototype panel add a **flow starting point** named "Group booking: main flow".
5. Under **Device**, pick **iPhone 13 / 14**.

| Frame | Tap on | Hotspot position | Goes to |
|---|---|---|---|
| 01-trip-list | "I'm in" on Casa Blu | X 199, Y 725, W 152, H 41 | 02-trip-list-majority |
| 01-trip-list | "Invite" button | X 299, Y 226, W 67, H 37 | 06-friend-view |
| 01-trip-list | Date or guest chip | X 24, Y 143, W 94, H 28 | 07-trip-details |
| 02-trip-list-majority | "Hold and book" button | X 213, Y 520, W 126, H 56 | 03-sold-out |
| 03-sold-out-failure | "Hold" next to Urban escape | X 306, Y 468, W 60, H 35 | 04-hold-and-pay |
| 03-sold-out-failure | Back link at top | X 24, Y 105, W 199, H 29 | 02-trip-list-majority |
| 04-hold-and-pay | "Pay ₹33,276" button | X 242, Y 774, W 128, H 44 | 05-booked |
| 06-friend-view | "Join with phone number" button | X 20, Y 774, W 350, H 44 | 08-sign-in |
| 07-trip-details | "Update for everyone" button | X 20, Y 772, W 350, H 44 | 01-trip-list |
| 08-sign-in | "Request OTP" button | X 20, Y 772, W 350, H 44 | 01-trip-list |

The main path is **01 → 02 → 03 (something goes wrong) → 04 → 05**.

## 5. Mark the failure moment
Next to frame `03-sold-out-failure`, add a sticky note or red label: **"Something goes wrong: Casa Blu sells out mid-vote. The guest recovers by holding an alternative, with votes kept."** The brief specifically asks for this moment, so make it easy to find.

## 6. Bonus: publish the web version
1. Put `index.html` in its own folder.
2. Go to app.netlify.com/drop and drag the folder on.
3. Sign up (free) so the site doesn't expire, and rename it, for example `spacez-yourname.netlify.app`.

## 7. Final checks before sending
- Press **Present** (▶) and click through the whole flow once.
- **Share → Anyone with the link → can view**. Copy the file link and the prototype link.
- Open both links, plus the Netlify link, in a **private window**.
- Don't edit anything after you send.
