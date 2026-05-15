# GitHub par upload karke EXE banane ka seedha tareeka

## 1) GitHub par new repository banao
- GitHub open karo
- New repository banao
- Naam rakho: `copyzone-whatsapp-manager`
- Public ya Private kuch bhi rakh sakte ho

## 2) Is ZIP ka sara content repository me upload karo
- ZIP extract karo
- GitHub repository me `Add file > Upload files`
- Saari files/folders upload karo:
  - `src/`
  - `admin/`
  - `docs/`
  - `.github/`
  - `package.json`
  - `README_HINDI.md`
  - `.gitignore`
- Commit changes dabao

## 3) EXE build karo
- Repository me `Actions` tab kholo
- Left side me `Build Windows EXE` select karo
- `Run workflow` dabao
- Build complete hone do

## 4) EXE download karo
- Completed workflow open karo
- Neeche `Artifacts` section me jao
- `CopyZone-WhatsApp-Manager-Windows-EXE` download karo
- ZIP ke andar Windows installer `.exe` milega

## Local build command
Agar Windows PC par build karna ho:

```bash
npm install
npm run dist
```

Output:

```text
release/CopyZone WhatsApp Manager Setup.exe
```

## Dhyan do
Ye unsigned EXE hoga. Windows SmartScreen warning dikha sakta hai. Commercial release ke liye code signing certificate chahiye.
