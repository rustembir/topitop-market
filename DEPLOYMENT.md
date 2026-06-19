# Deployment Guide: TOPITOP MARKET GitHub Pages Edition

## Quick Start (5 steps)

### Step 1: Update Apps Script Code (2 minutes)

1. Open your Apps Script project: https://script.google.com/
2. Open the `Code.gs` file
3. **Delete all content** and replace with content from `Code.gs.updated`
4. Press **Ctrl+S** to save
5. Verify: You should see "Saved" confirmation

### Step 2: Deploy New Version (3 minutes)

1. Click **"Deploy"** button (top right)
2. Click **"New deployment"** (or manage if redeploying)
3. Click gear icon → Select **"Web app"**
4. Set:
   - Execute as: **Your email account**
   - Who has access: **Anyone**
5. Click **"Deploy"**
6. Copy the new **Deployment ID** (you'll need it if updating API_URL later)

### Step 3: Create GitHub Repository (2 minutes)

1. Go to https://github.com/rustembir
2. Click **"New repository"**
3. Name: `topitop-market`
4. Description: "Инвест-система управления портфелями и продажами"
5. Visibility: **Public** (required for GitHub Pages)
6. DO NOT initialize with README (we have one)
7. Click **"Create repository"**

### Step 4: Upload Files to GitHub (3 minutes)

**Option A: Using GitHub Web UI (Easiest)**

1. Go to your new repo: https://github.com/rustembir/topitop-market
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop these files:
   - `index.html`
   - `scanner.html`
   - `investor.html`
   - `manifest.json`
   - `Code.gs.updated`
   - `README.md`
   - `MIGRATION_NOTES.md`
   - `DEPLOYMENT.md`
   - Folder `icons/` (upload separately)

4. Add commit message: "Initial commit: GitHub Pages frontend"
5. Click **"Commit changes"**

**Option B: Using Git CLI (Better for future updates)**

```bash
cd /sessions/sleepy-laughing-cori/topitop-market
git init
git add .
git branch -M main
git remote add origin https://github.com/rustembir/topitop-market.git
git commit -m "Initial commit: GitHub Pages frontend"
git push -u origin main
```

### Step 5: Enable GitHub Pages (2 minutes)

1. Go to your repo settings: https://github.com/rustembir/topitop-market/settings/pages
2. Under **"Source"**, select:
   - **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
3. Click **"Save"**
4. Wait 1-2 minutes for deployment
5. Your site will be available at: `https://rustembir.github.io/topitop-market/`

## Verification Checklist

After deployment, verify everything works:

### Apps Script
- [ ] Open your Apps Script project
- [ ] Verify `doGet()` and `doPost()` functions exist
- [ ] Check that `handleApiRequest_()` routing is correct
- [ ] Confirm all original functions are still there

### GitHub Pages
- [ ] Visit https://rustembir.github.io/topitop-market/
- [ ] See landing page with 2 buttons
- [ ] Click "Сканер продаж" → Page loads with "Неделя X | Готов к сканированию"
- [ ] Click "Кабинет инвестора" → Login form appears

### API Connectivity
- [ ] Scanner: Try manual barcode input (e.g., "0001")
- [ ] Should show "Поиск: 0001" then product info
- [ ] Investor: Try login with test password (e.g., "111222333")
- [ ] Should show investor name and portfolio list

### PWA (Optional)
- [ ] On mobile: Click browser menu
- [ ] Should see "Install app" or "Add to Home Screen"
- [ ] Install and launch from home screen
- [ ] App should work offline for cached pages

## If Something Goes Wrong

### Issue: "Deployment not created" in Apps Script

**Solution:**
1. Check you're using the latest Apps Script (V8 runtime)
2. Verify you have Editor permissions
3. Try again with a simpler function first

### Issue: "404 on GitHub Pages"

**Solution:**
1. Verify repo is public
2. Check Settings → Pages shows "live"
3. Verify files are in **root**, not in a folder
4. Clear browser cache: Ctrl+Shift+Delete
5. Try incognito window

### Issue: "API calls fail with CORS error"

**Solution:**
1. Verify API_URL in scanner.html and investor.html is correct
2. Ensure Apps Script deployment is "Web app" not "Library"
3. Check Apps Script deployment is set to "Anyone" access
4. Apps Script CORS is automatic - no headers needed

### Issue: "Products not found in lookup"

**Solution:**
1. Verify test data exists in Google Sheet
2. Check "База" sheet has data with barcodes in column A
3. Test with barcode "0001" if using test data
4. Verify barcode format matches database exactly

## Updating Code Later

### To update Apps Script:

1. Edit Code.gs in your Apps Script project
2. Save (Ctrl+S)
3. Deploy → New deployment (or Manage → Update)
4. No need to redeploy GitHub Pages

### To update Frontend:

1. Edit HTML/JS files locally
2. Push to GitHub:
   ```bash
   git add .
   git commit -m "Description of changes"
   git push origin main
   ```
3. Changes live in 1-2 minutes

## API_URL Reference

Current URL in files:
```javascript
https://script.google.com/macros/s/AKfycbyRB5a3uGqBtfnZEslLuburRpwc8eqmaK9zUb-k90uTT7-6J6_fkGlrmpGWSX0F52iWQA/exec
```

If you redeploy Apps Script and get a new ID, update in:
- `/scanner.html` — line 174
- `/investor.html` — line 161

Format: `https://script.google.com/macros/s/{NEW_ID}/exec`

## Performance Tips

1. **Caching**: Browser caches all assets automatically
2. **Offline**: Works offline after first visit (PWA)
3. **Icons**: Already optimized PNG files
4. **Load time**: Should be <1 second on modern connections

## Security Notes

- **Passwords**: Not stored locally, only transmitted via HTTPS
- **Data**: All sensitive operations go through Apps Script
- **GitHub**: Frontend is public, backend requires proper deployment
- **CORS**: Handled automatically by Apps Script

## Testing Endpoints

### From browser console, test API:

```javascript
// Test lookupProduct
fetch('https://script.google.com/macros/s/AKfycbyRB5a3uGqBtfnZEslLuburRpwc8eqmaK9zUb-k90uTT7-6J6_fkGlrmpGWSX0F52iWQA/exec?action=lookupProduct&barcode=0001')
  .then(r => r.json())
  .then(d => console.log(d))

// Test loginInvestor
fetch('https://script.google.com/macros/s/AKfycbyRB5a3uGqBtfnZEslLuburRpwc8eqmaK9zUb-k90uTT7-6J6_fkGlrmpGWSX0F52iWQA/exec?action=loginInvestor&password=111222333')
  .then(r => r.json())
  .then(d => console.log(d))

// Test getCycleInfo
fetch('https://script.google.com/macros/s/AKfycbyRB5a3uGqBtfnZEslLuburRpwc8eqmaK9zUb-k90uTT7-6J6_fkGlrmpGWSX0F52iWQA/exec?action=getCycleInfo')
  .then(r => r.json())
  .then(d => console.log(d))
```

## Support & Questions

- Check `README.md` for API documentation
- Check `MIGRATION_NOTES.md` for technical details
- Review original `Code.gs` comments for business logic

## Rollback Plan

If something breaks:

1. **Apps Script**: Revert Code.gs to backup
2. **GitHub Pages**: Use git to revert commit: `git revert HEAD`
3. **Both**: Keep version history in git for safety

## Success Indicators

You'll know it's working when:
- ✓ Landing page loads at GitHub Pages URL
- ✓ Scanner accepts barcode input and gets product data
- ✓ Investor login shows portfolio information
- ✓ API calls complete in <1 second
- ✓ No console errors in DevTools
- ✓ Mobile version is responsive

---

**Deployment Time: ~12 minutes total**
**Difficulty: Easy (follow 5 steps)**
**Support: Check README.md or code comments**
