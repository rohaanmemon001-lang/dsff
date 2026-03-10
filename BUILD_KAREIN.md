# Stornix — Apne Laptop pe Build Karna

## Step 1: Node.js Install Karein (agar nahi hai)
👉 https://nodejs.org  se **LTS version** download karein aur install karein.

---

## Step 2: Ye Folder Open Karein Terminal/CMD mein

**Windows:**
- `stornix-fixed` folder mein jaayein
- Address bar mein `cmd` type karein aur Enter dabaayein

**Mac/Linux:**
- Terminal open karein
- `cd /path/to/stornix-fixed` likhein

---

## Step 3: Yeh Commands Chalayein (ek ek karke)

```bash
npm install
npm run build
```

---

## Step 4: `dist` Folder Upload Karein

Build complete hone ke baad **`dist`** folder ban jaayega.  
Yahi folder apne server pe (cPanel / File Manager) upload karein.

---

## Notes
- `npm install` sirf ek baar chalana hai
- Agar koi error aaye toh: `npm install --legacy-peer-deps`
- Build ~2-3 minutes leta hai
