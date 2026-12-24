# Oral Boards App

A replacement for PowerPoint when running mock oral boards. Everything is in one file, `oral-boards.html`.
Copy it to a computer and double-click it (current Edge or Chrome). There is nothing to install. Conference room mode
works without internet, and nothing leaves the computer unless you start an online session.

## Conference room: one computer and a projector
1. Set Windows to **Extend** displays (Windows key + P).
2. Open `oral-boards.html` and click **Open resident screen**. Drag that window to the projector and click it to go full screen.
3. Pick a case and click whatever exhibit the resident asks for, in any order.

The resident window receives only slide titles, slide text, pictures and captions. Exhibit names, notes,
questions, scores and the timer are never sent to it. Press **?** in the app for keyboard shortcuts.

## Online: residents on their own computer, tablet or phone
1. Click **Go online**, then **Start online session**.
2. Copy the link and send it to the resident. They open it in any current browser. Talk by phone as usual.
3. Click **End online session** when finished. The link stops working and the slides are deleted from Firebase.

Slides are encrypted on the presenter's computer. The key is in the part of the link after `#`, so Firebase never
receives it. Anyone who has the link can watch until the session ends (12 hours at most). If the browser is closed
without ending the session, the encrypted slides stay in Firebase until the next session is started from that browser.
Only exhibits you put on screen are sent. Very large pictures are sent at a reduced size (2200 pixels).

### One-time Firebase setup
1. At console.firebase.google.com, create a project. Google Analytics is not needed. Stay on the free Spark plan.
2. **Realtime Database**: create a database in locked mode. On its **Rules** tab, paste `firebase-rules.json` and publish.
3. **Authentication**: under **Sign-in method**, enable **Anonymous**.
4. **Project settings**: add a web app and copy its `apiKey` and `databaseURL` into `CFG` in `oral-boards.html`.

## Building cases
**Edit cases** lets you create cases, import a `.pptx`, or add pictures by button, drag and drop, or paste.
PowerPoint import brings over text, pictures (with crops applied), tables and speaker notes. It does not keep the
original slide layout, charts, SmartArt, video, or shapes drawn over pictures.

## Saving and patient privacy
- Cases are kept in the browser on that computer. **Save all cases to file** makes the portable copy.
- Case files are not encrypted. Use de-identified images and store files where policy allows.
- Use **Hide/crop** to permanently remove burned-in names from radiographs.
- On a shared computer, use **Remove all from this computer** when finished.
