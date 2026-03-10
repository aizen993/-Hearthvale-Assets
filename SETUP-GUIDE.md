# Hearthvale — Quick Setup for Base44

## Your Files (compressed from 121MB → 18MB total)

| File | Size | Used As |
|------|------|---------|
| Meshy_AI_stylized_fantasy_fore_*.glb | 4.1MB | Forest environment |
| Meshy_AI_stylized_fantasy_fron_*.glb | 4.4MB | Forest extension |
| Meshy_AI_stylized_fantasy_alch_*.glb | 4.2MB | Alchemy Lab building |
| Meshy_AI_stylized_fantasy_craf_*.glb | 2.3MB | Workshop building |
| city1_model.glb | 0.8MB | Village environment |
| ironcity.glb | 0.8MB | Iron City zone |
| map3.glb | 0.4MB | Map zone 3 |
| map5.glb | 0.6MB | Map zone 5 |
| rivercity.glb | 0.4MB | River City zone |

All files under 5MB — easy GitHub web upload.

---

## Step 1: Create GitHub Repo

1. Go to github.com/new
2. Name: **Hearthvale-Assets**
3. Make it **Public**, add README
4. Create

## Step 2: Upload the Compressed GLBs

1. Click **Add file → Upload files**
2. Drag all 9 .glb files (the COMPRESSED ones you downloaded here, NOT the originals)
3. Commit

## Step 3: Enable GitHub Pages

1. Settings → Pages
2. Source: Deploy from branch
3. Branch: main / root
4. Save — wait 1-2 min

Your assets will be at:
https://aizen993.github.io/Hearthvale-Assets/

## Step 4: Give HTML to Base44

**Option A** — Paste hearthvale.html contents directly into Base44 custom code editor

**Option B** — Upload hearthvale.html to the same repo, then iframe it in Base44:

```html
<iframe src="https://aizen993.github.io/Hearthvale-Assets/hearthvale.html" 
        style="width:100%;height:100vh;border:none;"></iframe>
```

## How It Works

Base44 → loads hearthvale.html → Three.js requests GLBs → GitHub Pages serves them → 3D models appear

If any GLB fails to load, the procedural 3D world keeps running as fallback.
