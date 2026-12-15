# ❄️ UTC OLP Snow

A festive animated snowflake website perfect for the holiday season! This project features a custom snowflake design that fills the background with beautiful falling snow.

## Quick Start Guide: Fork, Customize & Deploy 🚀

### Step 1: Fork the Repository
1. Click the **Fork** button in the top-right corner of this repository
2. Choose your account to fork it to
3. GitHub will create a copy under `your-username/utc-olp-snow`

### Step 2: Customize the Snowflake

#### Design Your Snowflake in `flake.svg`
1. Open [`flake.svg`](/workspaces/utc-olp-snow/flake.svg) in your forked repo
2. You'll find 8 different snowflake designs: `hex1`, `hex2`, `hex3`... `hex8`
3. Each one is a `<polyline>` element with a `points` attribute containing coordinates
4. **To edit a snowflake:**
   - Find the design you want (or create a new one by editing the points)
   - Look for the description above it (e.g., "Snowflake 1 - Wide with thin branches")
   - Change the `points` attribute - each number pair is an X,Y coordinate
   - The preview will update automatically to show your changes

#### Preview Different Snowflakes
1. At the bottom of `flake.svg`, find the line: `<use href="#flake" />`
2. To view different snowflakes while designing:
   - Edit the `single` group definition (around line 60)
   - Change `<use href="#hex1"` to `<use href="#hex3"` (or any hex# you want to preview)
   - Save and the preview will show that snowflake design

#### Sync Your Changes to `flakes.svg`
Once you're happy with your design:
1. Copy the entire `<polyline>` element from `flake.svg` (including the `<animate>` tags inside)
2. Open [`flakes.svg`](/workspaces/utc-olp-snow/flakes.svg)
3. Find the matching `HEX#` comment in the `<defs>` section
4. Replace the old `<polyline>` with your new one
5. **Important:** Keep the `id="hex#"` the same!
6. The falling snowflakes will update automatically ✨

**Example workflow:**
- Edit `hex2` in `flake.svg` → save
- Copy the new `hex2` polyline
- Find `<!-- HEX2: Copy from flake.svg hex2 definition -->` in `flakes.svg`
- Paste the new polyline there
- Push to GitHub and your site updates!

#### Customize Other Elements
- **Message**: Edit the `<h1>` text in [`index.html`](/workspaces/utc-olp-snow/index.html)
- **Colors**: Modify the CSS in [`style.css`](/workspaces/utc-olp-snow/style.css)
- **Interactivity**: Add JavaScript features in [`script.js`](/workspaces/utc-olp-snow/script.js)

### Step 3: Deploy with GitHub Pages
1. Go to your forked repository's **Settings** tab
2. Scroll down to **Pages** (or click the **Pages** menu on the left)
3. Under "Build and deployment":
   - Select **Source**: `Deploy from a branch`
   - Select **Branch**: `main` (or your default branch)
   - Select **Folder**: `/ (root)`
4. Click **Save**
5. GitHub will automatically deploy your site in a few minutes
6. Your site will be live at: `https://your-username.github.io/utc-olp-snow/`

## Project Files

- **`index.html`** - Main page with the snowflake display and custom message
- **`style.css`** - Styling and animation effects
- **`script.js`** - Interactive features
- **`flake.svg`** - **[Design file]** Individual snowflake definitions (hex1-hex8)
- **`flakes.svg`** - **[Background file]** Falling snowflakes that use hex definitions

## Customization Tips 💡

### SVG Editing
- Open `.svg` files in any text editor
- For visual editing, use online tools like [SVG-Edit](https://svgedit.netlify.app/)
- Each snowflake is defined by coordinates in the `points` attribute

### Understanding the Coordinates
- Format: `x1 y1, x2 y2, x3 y3, ...`
- Each pair represents a point on the snowflake
- Points are connected by lines to form the shape
- Example: `0 0, 25 15, 48 88` starts at origin, goes to (25,15), then (48,88)

### SVG Colors & Animations
Snowflakes use:
- `fill: #FFFFFF` - White color
- `stroke: white` - White outline
- `<animate>` tags for pulsing/fading effects

### Performance Tips
- Keep SVG files relatively simple for smooth animations
- Avoid too many points per snowflake
- The animation durations are set to vary (3-4.5 seconds fall time)

### Testing Locally
1. Open `index.html` in your browser to preview changes instantly
2. No build step needed - pure SVG and HTML
3. Changes save immediately

## Share Your Creation! ✨

Once deployed, share your unique snowflake site with friends and family! You can customize it for any occasion—just change the message and snowflake designs.
