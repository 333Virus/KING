# RYZN Launcher (Windows)

Minecraft Java launcher — KINGDEV & BANANAAFRUIT

## GitHub → EXE (recommended)

1. Create/open your GitHub repo
2. Upload ALL files from this folder to the **root** of the repo
   - You must see `package.json` at the root (not inside another folder)
3. Push to `main`
4. Open **Actions** tab → run **Build RYZN Launcher Windows**
5. When green, download the artifact (the real `.exe` installer)

Do NOT use online "ZIP to EXE" websites. Those produce fake/corrupt files.

## Local build (on Windows PC)

```bat
npm install
npm run make
```

Output: `release\RYZN-Launcher-Setup-*.exe`
