# Ahamad & Company — WhatsApp Order Parser & Lorry Loading Verifier

An offline-first, mobile-friendly dispatch and lorry loading verification tool built for **Ahamad & Company / Ahamed Agencies** (No. 9 Madurai Road, Palakkarai & Varaganery Road Depot, Trichy).

## Key Features

- **Multi-Stop Tanglish & English Order Parser:** Extracts unloading stops (*Manamelkudi, Ariyalur, Tanjore, Salem, Karaikal, Perambalur*), sheet profiles (*Tata Durashine, Tata Shaktee GC, Kosh GP, Castle Tile*), foot lengths (`8'`, `10'`, `12x3`, `24G 8 1/4 x 3 1/4`), thickness gauges (`0.20mm`, `0.25mm`, `0.30mm`), screws (`19mm–75mm`), crowbars (`கடப்பாறை`), coils (`பிளைன்` rolls), and hammers (`1 LB–12 LB`).
- **AI Handwritten Slip Smart Scan (Gemini Vision):** Snap or upload handwritten order slips or WhatsApp screenshots to automatically extract items, ignore crossed-out edits, and strip rates (`2300/-`, `120/-`).
- **Custom Party & Shorthand Dictionary:** Add recurring customer names and Tanglish/Tamil product shorthands directly in the browser (`localStorage`).
- **LIFO Lorry Bed Loading Guide:** Automatically flips stop order so loaders place final-destination sheets at the bottom of the lorry bed and first-drop sheets on top.
- **Gatekeeper Mismatch Check & WhatsApp Dispatch Report:** Prevents short or extra sheets before gate sign-off and generates a formatted WhatsApp dispatch summary with one-tap share/copy.
- **100% Static & Offline-Ready:** Runs from a single `index.html` file with automatic `localStorage` persistence—zero backend server or database required.

---

## How to Upload & Host on GitHub Pages (Free)

1. **Create a new GitHub repository** (e.g., `ahamad-lorry-verifier`).
2. **Upload both files** (`index.html` and `README.md`) to the root of the repository.
3. Go to **Settings → Pages** in your GitHub repository:
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Choose the `main` branch and `/ (root)` folder, then click **Save**.
4. Within 1–2 minutes, your live web app will be available at:
   `https://<your-github-username>.github.io/ahamad-lorry-verifier/`

## Install on Depot Phones (Android / iPhone)

1. Open your GitHub Pages link in **Chrome** (Android) or **Safari** (iPhone).
2. Tap **Menu (⋮) → Add to Home Screen** (Android) or **Share (□↑) → Add to Home Screen** (iPhone).
3. Launch it like a native app at the Varaganery Road Depot or Madurai Road counter.
4. *(Optional)* To enable **AI Smart Scan** on handwritten slips, tap **✨ AI & Custom Dictionary** inside the app and paste your free Google AI Studio API key (saved locally on your device only).