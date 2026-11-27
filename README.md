# Orbit – spending tracker

A single-page spending tracker that runs on GitHub Pages and installs on iPhone as a home-screen app. Bank SMS are forwarded by an iPhone Shortcut to a **private** GitHub repo, and Orbit adds them automatically. All amounts are in SAR, and foreign amounts are converted.

## How it fits together

```
Bank SMS ──► iPhone Shortcuts automation ──► comment on "Orbit SMS inbox" issue (private repo)
                                                        │
Orbit (GitHub Pages, on your iPhone/computer) ◄─────────┘  reads new comments every 15 s while open
        │
        └──► ledger.json in the same private repo (your transactions, settings, sync between devices)
```

You need two repositories:

| Repo | Visibility | Holds |
|---|---|---|
| `orbit` (this folder) | Public (free GitHub Pages) | The app code only: no data, no secrets |
| `orbit-data` | **Private** | `ledger.json` and the SMS inbox issue |

Your token is never in the code. You enter it in the app, and it is stored only on that device.

## 1. Publish the app (5 min)

1. Create a new **public** repository called `orbit`.
2. Upload every file in this folder (`index.html`, `manifest.webmanifest`, `icon-*.png`, `README.md`).
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. After a minute the app is live at `https://<your-username>.github.io/orbit/`.

## 2. Create the private data repo and token (5 min)

1. Create a new **private** repository called `orbit-data` and tick *Add a README*.
2. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   - Repository access: *Only select repositories* → `orbit-data`
   - Permissions → Repository permissions: **Contents: Read and write**, **Issues: Read and write**
   - Expiration: the longest you're comfortable with. Put a reminder in your calendar to renew it.
3. Copy the token (`github_pat_…`).

## 3. Connect Orbit (each device)

Open the app → **Settings → Live bank SMS and sync** → enter your username, `orbit-data` and the token → **Connect**.
Orbit creates an issue called **Orbit SMS inbox** and shows the exact URL the Shortcut needs.
Any transactions already in the app on that device are uploaded to the ledger.

## 4. iPhone: add to Home Screen

Open the app in **Safari** → Share → **Add to Home Screen**. It opens full screen. Its storage is kept separately from Safari, so the token isn't cleared after a week like normal website data can be.

## 5. iPhone: one automation per bank (2 min each)

Shortcuts → **Automation** → **+** → **Message**

- **Sender**: the bank (AlRajhiBank, SAB, STC Bank…). If the bank isn't listed, open its conversation in Messages, tap the name, and *Add contact* first.
- Choose **Run Immediately**, turn off *Notify When Run* → Next → **New Blank Automation**.
- Add action **Get Contents of URL**:
  - URL: `https://api.github.com/repos/<username>/orbit-data/issues/<number>/comments` (copy it from Orbit → Settings)
  - Method: **POST**
  - Headers:
    - `Authorization` = `Bearer github_pat_…`
    - `Accept` = `application/vnd.github+json`
  - Request Body: **JSON**, add a **Text** field named `body` with this value:

    ```
    [<Shortcut Input → Sender>]
    <Shortcut Input → Content>
    ```
    To build it, type `[`, insert the *Shortcut Input* variable and tap it to choose *Sender*, then type `]`. Start a new line and insert *Shortcut Input* again, this time choosing *Content*.
- Duplicate the automation for every other bank and change only the sender.

The first time a message arrives, iOS may ask once to let the automation connect to `api.github.com`. Choose **Always Allow**.

## What happens to each SMS

- **Purchases, withdrawals, salary, incoming transfers and refunds** are added straight away, with merchant, category, bank and date. Amounts are in SAR; foreign amounts are converted using the rates in Settings, and the original amount is kept.
- **OTPs, declined payments and balance-only alerts** are ignored.
- **Messages it can't read, possible duplicates of manual entries, and transfers between your own accounts** wait in **SMS → Inbox** (red badge) for one tap.
- Every SMS is processed once, even with Orbit open on several devices.

## Troubleshooting

- **Red "Offline · will sync later"**: no connection or GitHub is down. Changes stay on the device and sync later.
- **"GitHub rejected the token"**: the token expired or was revoked. Create a new one, update it in Orbit (Settings → Disconnect this device → Connect), and update the `Authorization` header in each Shortcut.
- **SMS not arriving**: open the automation in Shortcuts and check *Run Immediately* is on. Then look at the *Orbit SMS inbox* issue on GitHub. If comments are appearing there, Orbit will pick them up the next time it's opened.
- **A bank's format is misread**: fix the entry in Orbit; the category you choose is remembered for that merchant next time.
