# CopyZone WhatsApp Manager - Fixed Full Package

## Pehle yeh install hona chahiye
- Node.js LTS
- Internet connection first install ke liye

## Run
```bash
npm install
npm start
```

## Windows installer build
```bash
npm run dist
```
Installer `release/` folder me banega.

## Agar npm start nahi chal raha
1. Folder path me special characters na rakho.
2. ZIP extract karo, ZIP ke andar se run mat karo.
3. Terminal/CMD us extracted folder me open karo.
4. Run karo:
```bash
npm install
npm start
```

## Fixed kya hai
- electron-store dependency hata di. Purani package me yahi crash kar sakti thi.
- CSV/Excel import main process me shift kiya.
- CDN dependencies hata di, app offline UI open karega.
- Data JSON file me save hota hai.

## License Flow
1. Customer app kholega.
2. Hardware ID copy karega.
3. Aap admin/license_generator.html open karke key generate karoge.
4. Customer app me key paste karega.

## Note
WhatsApp hidden auto-send / anti-ban / bypass included nahi hai.

---

## GitHub Actions se Windows EXE build

Is package me `.github/workflows/build-windows-exe.yml` already added hai.

Steps:
1. Is folder ko GitHub repository me upload karo.
2. GitHub me `Actions` tab kholo.
3. `Build Windows EXE` workflow run karo.
4. Build complete hone ke baad artifact download karo.
5. Artifact ke andar Windows `.exe` installer milega.

Detailed guide: `GITHUB_UPLOAD_STEPS_HINDI.md`
