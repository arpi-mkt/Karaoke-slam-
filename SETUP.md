# Karaoke Night: setup guide (about 20 minutes, free)

## Two links, two views
| Who | Link | What they can do |
|---|---|---|
| Guests (QR code) | `your-site.netlify.app` | Add songs, see the queue, remove **their own** songs |
| Host (you only) | `your-site.netlify.app/host.html` | Sign in, reorder the queue, start/skip songs, edit BPM and phase, set times, clear the night |

The host page asks for an email and password. The database checks that login on every change, so guests can't change the queue even if they find the host link.

## Files
- `config.js`: **the only file you edit**
- `index.html` and `guest.js`: the guest page
- `host.html` and `host.js`: the host page
- `shared.js`, `style.css` and `lib/`: shared code (don't edit)
- `firebase-rules.json`: the database rules you paste into Firebase

---

## Step 1: Create the database and logins (Firebase)
1. Go to https://console.firebase.google.com, sign in with a Google account, and click **Create a project** (turn Analytics off).
2. **Build → Realtime Database → Create database**. Pick the location nearest you and choose **Start in locked mode**.
3. **Build → Authentication → Get started → Sign-in method**, then turn on two providers:
   - **Email/Password** (for you, the host)
   - **Anonymous** (lets guests add songs and remove their own, with no account)
4. **Authentication → Users → Add user**: enter your host email and a strong password. Use lowercase for the email.
5. **Realtime Database → Rules**: open `firebase-rules.json`, replace `HOST_EMAIL_HERE` with your host email (lowercase, keep the quotes), paste all of it and click **Publish**.
6. **Project settings** (gear icon) → **Your apps** → the **</>** icon. Register the app (any name), then copy the `firebaseConfig = { ... }` part.

## Step 2: Edit `config.js`
Open it in Notepad or TextEdit:
```js
EVENT_NAME: "Karaoke Night",
EVENT_ID: "karaoke-night",
HOST_EMAIL: "dj@yourmail.com",          // the same email as step 1.4, in lowercase
FIREBASE: { apiKey: "AIza...", authDomain: "...", databaseURL: "https://...firebaseio.com", projectId: "...", appId: "..." },
```
Make sure `databaseURL` is included. If it's missing, copy it from the top of the Realtime Database page.

## Step 3: Put it online (Netlify)
1. Go to https://app.netlify.com/drop.
2. Drag the whole `karaoke-night` folder onto the page.
3. Open `your-link/host.html`, sign in, and tap **Show QR code**.
4. Bookmark the host link on your phone or laptop. **Don't share it**. Only the QR code goes to guests.

To update later: in Netlify open your site → **Deploys**, then drag the folder in again.

---

## On the night
- **The night:** set your start and end times. The arc splits into Warm-Up 20%, Build 30%, Peak 30% and Cool-Down 20%.
- **Start**, then **Done, next singer** after each song. The next song starts automatically.
- **Changing the order:**
  - Drag a song by its ⋮⋮ handle, or use **↑ ↓**.
  - **Play next** moves a song to the top.
  - **Sing now** starts a song immediately.
  - Once you move anything, the queue switches to **Your order**. New requests then slot in after songs with the same energy and are marked NEW.
  - **Auto-sort by energy** hands control back to the app.
- **Edit** on a song: change its phase or BPM, or remove it.
- **Next event:** change `EVENT_ID` in `config.js` and redeploy, or tap **Clear the night**.

## Before the night: a 2-minute test
1. On phone A, scan the QR code and add a song.
2. On phone B, open `/host.html` and sign in. The song should appear. Move it with ↑ and check phone A's queue updates.
3. On phone A, open `/host.html` **without signing in**. You should only see the sign-in screen.

## Good to know
- **Tempo lookup:** Deezer's free catalogue first, then a built-in list of about 120 karaoke classics, then the guest's vibe pick. You can always type the BPM yourself.
- **Without Firebase** both pages run in demo mode: no login, sample songs, and data stays on one device. This is good for a rehearsal only.
