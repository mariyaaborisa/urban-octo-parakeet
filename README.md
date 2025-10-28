# Multiverse-Quest-Campus-Map
This is a starter map kit for Multiverse Campus Maps including custom Cyberpunk Tiles. 
# Multiverse-Campus-Quest
Multiverse Campus Quest
# WorkAdventure Map: DataNexus
#TheRookie

This repository contains the Tiled map(s) and assets for the WorkAdventure room "DataNexus".

## Files

- `datanexus.tmj` — Main map file exported from Tiled
- `/tilesets/` — Folder containing all tileset images used in the map
- `/assets/` — Any additional assets used in the map

## Usage

1. Clone this repository.
2. Use the WorkAdventure uploader tool to deploy the map.
3. Open the map in your WorkAdventure instance or via GitHub Pages.


Credits: Workadventure v1.26.8 https://workadventu.re
Credits Cyberpunk Tileset Kokoro Reflections: https://kokororeflections.com/

##Additions to Multiverse Campus Quest:
1. The Quest Environment uses The Multiverse School Branding Only. 
2. Private Brands, Businesses, or Niche Communities can add a shop in the upcoming Multiverse-Bazaar Map. (coming soon!)
3. Please contact tk@themultiverse.school with any comments or ideas. 

=======
# WorkAdventure Map Starter Kit - Public Folder

In this directory you can put static files (audio files, PDFs, videos, images except tilesets...) that you want to be present to the players.



# Multiverse Quest Campus Map - Setup Guide

This guide documents the complete process of setting up the Multiverse Quest Campus Map project from scratch.

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Installing Dependencies](#installing-dependencies)
3. [Adding Custom Tilesets](#adding-custom-tilesets)
4. [Configuring for MAP_STORAGE](#configuring-for-map_storage)
5. [Setting Up GitHub Repository](#setting-up-github-repository)
6. [Working with Tiled](#working-with-tiled)
7. [Building and Uploading](#building-and-uploading)

---

## Initial Setup

### 1. Clone the WorkAdventure Map Starter Kit

Open your terminal and navigate to your development directory:

```bash
cd ~/Desktop/dev
```

Clone the official WorkAdventure map starter kit and rename it:

```bash
git clone https://github.com/workadventure/map-starter-kit.git Multiverse-Quest-Campus-Map
cd Multiverse-Quest-Campus-Map
```

---

## Installing Dependencies

### 2. Install Node Packages

Install all required dependencies:

```bash
npm install
```

This installs:
- Vite (build tool)
- TypeScript
- WorkAdventure API typings
- Map optimizer
- Upload tools

---

## Adding Custom Tilesets

### 3. Copy Custom Tileset Files

The project uses custom cyberpunk tilesets. Copy them from your tileset collection:

```bash
cp ~/Desktop/dev/tilesets/acyberpunk*.png ~/Desktop/dev/Multiverse-Quest-Campus-Map/tilesets/
```

This copies all 13 acyberpunk tileset files:
- acyberpunk-1.png through acyberpunk13.png

**Important:** The default WorkAdventure tilesets (WA_*.png) must remain in the tilesets folder. The build process requires them even if you don't use them.

### 4. Verify Tilesets

Check that all tilesets are present:

```bash
ls -la tilesets/
```

You should see:
- All WA_*.png files (default WorkAdventure tilesets)
- All acyberpunk*.png files (custom cyberpunk tilesets)

---

## Configuring for MAP_STORAGE

### 5. Edit Environment Configuration

Open the `.env` file:

```bash
nano .env
```

Ensure the upload mode is set to MAP_STORAGE:

```
UPLOAD_MODE=MAP_STORAGE
```

(Comment out or remove `UPLOAD_MODE=GH_PAGES` if present)

Save and exit (Ctrl+O, Enter, Ctrl+X)

---

## Setting Up GitHub Repository

### 6. Create GitHub Repository

1. Go to [GitHub.com](https://github.com)
2. Click the "+" icon in the top right
3. Select "New repository"
4. Repository name: `Multiverse-Quest-Campus-Map`
5. Make it **Public**
6. **Do NOT** initialize with README (we already have one)
7. Click "Create repository"

### 7. Configure SSH Authentication

Check your SSH keys:

```bash
ls -la ~/.ssh/
```

If you have a key file (like `git_ssh_key_Multiverse`), get the public key:

```bash
cat ~/.ssh/git_ssh_key_Multiverse.pub
```

Add this key to GitHub:
1. Go to GitHub.com → Settings → SSH and GPG keys
2. Click "New SSH key"
3. Paste your public key
4. Give it a title (e.g., "Big Mac")
5. Click "Add SSH key"

### 8. Connect Local Repository to GitHub

Remove the WorkAdventure remote and add your own:

```bash
git remote remove origin
git remote add origin git@github.com:tanahak/Multiverse-Quest-Campus-Map.git
```

Configure Git to use your SSH key:

```bash
git config core.sshCommand "ssh -i ~/.ssh/git_ssh_key_Multiverse"
```

### 9. Push to GitHub

Commit your changes and push:

```bash
git add .
git commit -m "Initial setup with cyberpunk tilesets"
git push -u origin master
```

### 10. Make it a Template Repository (Optional)

To allow students to use this as a starting point:

1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll down and check "Template repository"
4. Save

Now anyone can click "Use this template" to create their own version!

---

## Working with Tiled

### 11. Open Project in Tiled

1. Launch the Tiled application
2. File → Open → Navigate to your project folder
3. Open one of the .tmj files (e.g., `office.tmj` or create a new map)

### 12. Creating a New Map

For the Multiverse Quest Campus Map:

1. In Tiled: Map → New → New Map
2. Set dimensions:
   - Width: 48 tiles
   - Height: 24 tiles
   - Tile Width: 32 pixels
   - Tile Height: 32 pixels
3. Save as: `multiverse-quest.tmj`

### 13. Adding Tilesets to Your Map

1. In Tiled: Map → Add External Tileset
2. Navigate to `tilesets/` folder
3. Add the tilesets you need:
   - acyberpunk*.png files for cyberpunk aesthetics
   - WA_*.png files for WorkAdventure elements

### 14. Important Layer Structure

Your map MUST have these layers for WorkAdventure to function properly:

**Required Layers:**
- `start` - Tile layer where players spawn (add a tile where you want spawn point)
- `floorLayer` - Object layer for all interactive zones (triggers, meeting rooms, etc.)
- `collisions` - Tile layer defining where players cannot walk
- `floor` layers - Visual tile layers for the ground/floor
- `walls` - Visual tile layers for walls and barriers
- `furniture` - Visual tile layers for objects

**Layer Order (bottom to top):**
1. start
2. collisions
3. floor layers
4. walls
5. furniture
6. floorLayer (object layer - must be on top!)

### 15. Resizing an Existing Map

If you need to expand a map:

1. Map → Resize Map
2. Enter new dimensions (e.g., 48x24)
3. **Important:** Choose anchor point (usually top-left to preserve existing content)
4. After resizing, you'll need to manually reposition any objects that fell outside boundaries

---

## Configuring Triggers

### 16. LiveKit Proximity Audio (Coming Soon)

For proximity-based voice chat using LiveKit:

*Documentation in progress - will be added after testing*

### 17. BigBlueButton Meeting Rooms (Coming Soon)

For classroom/meeting spaces using BigBlueButton:

*Documentation in progress - will be added after testing*

### 18. Legacy Jitsi Configuration (Reference Only)

**Note:** The original datanexus map used Jitsi, but this didn't work properly. Keeping for reference only.

The issue was: jitsiRoom properties had full URLs instead of room names:
```json
❌ Wrong: "jitsiRoom": "https://vibe.multiversecampus.quest/DataNexus"
✅ Correct: "jitsiRoom": "DataNexus"
```

---

## Building and Uploading

### 19. Export from Tiled

Before building, you must export from Tiled:

1. File → Export As → Image (PNG)
   - Save as: `multiverse-quest.png` (for thumbnails)
2. File → Export As → JSON/TMJ
   - Ensure it saves as `.tmj` format

### 20. Build the Map

From your project directory, run:

```bash
npm run build
```

This process:
- Optimizes tilesets
- Converts .tmj to .wam format
- Prepares all assets for upload
- Creates the `dist/` folder with compiled assets

### 21. Upload to MAP_STORAGE

After building, upload:

```bash
npm run upload
```

This will:
- Package your map
- Upload to WorkAdventure's MAP_STORAGE
- Return a URL path for your map

### 22. Update START_ROOM_URL

After upload, edit `.env` to set your starting room:

```bash
nano .env
```

Find `START_ROOM_URL` and update it to your map's path. The path will be provided after upload completes.

Example:
```
START_ROOM_URL=/@/multiversecampus.quest/map-storage/multiverse-quest-maps/multiverse-quest.wam
```

---

## Troubleshooting

### Tileset Issues

**Problem:** "Tiles are not embedded" error

**Solution:** The tilesets must be present in the `tilesets/` folder BEFORE building. If you added tilesets after Docker images were created, you may need to reinstall:

```bash
npm install
npm run build
```

### Trigger Objects Outside Map Boundaries

**Problem:** After resizing map, trigger zones don't work

**Solution:** Triggers positioned outside the playable map area won't fire. In Tiled:
1. Click on the floorLayer (object layer)
2. Select all objects
3. Reposition them inside the visible map boundaries
4. Re-export and rebuild

### Authentication Issues with GitHub

**Problem:** "Permission denied" when pushing to GitHub

**Solutions:**
1. Ensure SSH key is added to GitHub (see step 7)
2. Verify SSH key path in git config:
   ```bash
   git config core.sshCommand "ssh -i ~/.ssh/YOUR_KEY_NAME"
   ```
3. Test SSH connection:
   ```bash
   ssh -T git@github.com
   ```

---

## Project Structure

```
Multiverse-Quest-Campus-Map/
├── .env                          # Configuration (MAP_STORAGE, etc.)
├── .git/                         # Git repository data
├── .github/                      # GitHub Actions (if any)
├── .gitignore                    # Git ignore rules
├── dist/                         # Built/compiled files (created by npm run build)
├── node_modules/                 # Node dependencies (created by npm install)
├── package.json                  # Node project configuration
├── package-lock.json            # Locked dependency versions
├── public/                       # Public assets
├── README.md                     # Project documentation
├── src/                          # Source scripts
├── tilesets/                     # All tileset images
│   ├── acyberpunk*.png          # Custom cyberpunk tilesets
│   └── WA_*.png                 # Default WorkAdventure tilesets
├── tsconfig.json                # TypeScript configuration
├── vite.config.ts               # Vite build configuration
├── conference.png               # Sample map thumbnail
├── conference.tmj               # Sample conference map
├── index.html                   # Web interface
├── office.png                   # Sample map thumbnail
├── office.tmj                   # Sample office map
└── multiverse-quest.tmj         # Your custom map
```

---

## Map Design Spaces (Planned)

The Multiverse Quest Campus Map will include:

### Offices
- Liz
- Spencer
- Drewby
- TK
- Andy

### Classrooms
- Prompt Engineering Fall
- Prompt Engineering Spring
- Python
- Job Search
- Research
- LTC

### Community Spaces
- WinterMute.node
- Ice.Breaker
- Body Doubling Workspace
- GTFO Room

### Special Areas
- TK's Toke'n Stream
- Main Lobby/Hub

---

## Credits

- **WorkAdventure:** v1.26.8 - https://workadventu.re
- **Cyberpunk Tileset:** Kokoro Reflections - https://kokororeflections.com/
- **Project Lead:** TK (tk@themultiverse.school)
- **Organization:** The Multiverse School / TATTOO Foundation

---

## License

See LICENSE files for details:
- `LICENSE.code` - Code license
- `LICENSE.assets` - Asset license
- `LICENSE.map` - Map license

---

## Getting Help

For questions or issues:
- Email: tk@themultiverse.school
- Visit: https://themultiverse.school

---

**Last Updated:** October 27, 2025
