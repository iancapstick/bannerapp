# Banner Planner - Publii Quick Start Guide

Get the Banner Planner running on your Publii site in under 5 minutes!

## 🚀 Fastest Method: Embed in a Publii Page

### Step 1: Open Publii

Launch the Publii desktop application

### Step 2: Create a New Page

1. Click **Pages** in the left sidebar
2. Click **Add new page** button
3. Enter title: **Banner Planner**
4. Set URL slug: **banner-planner** (or your preference)

### Step 3: Add the Embed Code

1. In the page editor, click the **</>** (HTML) icon in the toolbar to switch to HTML mode
2. Delete any default content
3. Copy and paste this code:

```html
<div class="banner-tool-container">
    <iframe
        id="banner-tool-iframe"
        src="https://iancapstick.github.io/bannerapp/banner-tool.html"
        width="100%"
        height="800"
        frameborder="0"
        title="Banner Planner Tool"
        style="border: none; min-height: 800px; display: block;">
    </iframe>
</div>

<script>
window.addEventListener('message', function(e) {
    if (e.origin !== 'https://iancapstick.github.io') return;
    if (e.data && e.data.type === 'bannerToolHeight') {
        const iframe = document.getElementById('banner-tool-iframe');
        if (iframe) {
            iframe.style.height = (e.data.height + 20) + 'px';
        }
    }
});
</script>
```

### Step 4: Configure Page Settings (Optional)

In the right sidebar:
- **Status**: Published
- **Featured**: Yes (if you want it prominently displayed)
- **Template**: Default Page (or your preferred page template)

### Step 5: Publish

1. Click **Save** (or **Update**)
2. Click **Sync your website** in the top toolbar
3. Wait for Publii to generate and upload your site

### Step 6: View Your New Page

Visit your site at: `https://yoursite.com/banner-planner.html`

---

## 📋 Add to Navigation Menu

Make it easy for visitors to find the tool:

1. In Publii, go to **Theme** → **Menus**
2. Find your main menu (usually "Main Menu")
3. Click **Add item**
4. Select the "Banner Planner" page you just created
5. Click **Save**
6. **Sync your website** again

---

## 🎨 Optional: Improve Styling

### Add Custom CSS

1. In Publii, go to **Theme** → **Custom CSS**
2. Paste the contents of `custom-css.css` (included in this folder)
3. **Save** and **Sync your website**

This will:
- Make the tool full-width
- Add subtle shadows and borders
- Improve mobile responsiveness
- Handle loading states

---

## ✅ You're Done!

The Banner Planner is now live on your Publii site!

### What You Get:

✅ Fully functional banner planning tool
✅ Responsive design (works on mobile, tablet, desktop)
✅ Auto-updating (always uses the latest version from GitHub)
✅ Integrated with your site's navigation
✅ Professional appearance

---

## 🔧 Troubleshooting

### The iframe is empty or not loading

**Check #1**: Browser console errors
- Press F12 in your browser
- Look for errors in the Console tab
- Common issue: CORS/mixed content (http vs https)

**Check #2**: Verify the source URL
- Make sure this URL loads: https://iancapstick.github.io/bannerapp/banner-tool.html
- If it doesn't work in your browser directly, the iframe won't work either

**Check #3**: Check your site's Content Security Policy
- Some Publii themes have strict security settings
- You may need to whitelist `https://iancapstick.github.io`

### The tool is too small or too large

**Adjust height**: In the embed code, change `height="800"` to a different value

**Or** use the auto-resize feature (already included in the quick start code above)

### The tool doesn't match my site's design

**Add custom CSS**: Follow the "Improve Styling" section above

**Or** create a custom page template that better integrates with your theme

---

## 🆘 Need More Help?

- **Full documentation**: See `README.md` in this folder for all integration methods
- **Custom CSS**: See `custom-css.css` for styling options
- **Embed code**: See `embed-code.html` for alternative configurations

---

## 🎯 Next Steps

### Want to self-host the tool?

Instead of loading from GitHub, you can host the tool on your own server:

1. Copy `banner-tool.html` to: `Documents/Publii/sites/YOUR_SITE/output/`
2. After syncing, it will be at: `https://yoursite.com/banner-tool.html`
3. Update the iframe `src` to: `src="/banner-tool.html"`
4. Update the script origin check to your domain

### Want deeper integration?

See the main **README.md** for:
- Custom Publii theme templates
- Inline integration (no iframe)
- Advanced customization options

---

## 📝 Summary

**What you did:**
1. Created a new Publii page
2. Pasted embed code with iframe
3. Published the site

**What you got:**
- Working Banner Planner tool on your site
- Auto-updating from GitHub
- Mobile-responsive
- Integrated with your navigation

**Time invested:** ~5 minutes
**Result:** Professional activist tool on your site! 🎉

---

Need help? Open an issue at: https://github.com/iancapstick/bannerapp
