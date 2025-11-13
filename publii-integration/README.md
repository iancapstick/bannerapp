# Banner Planner - Publii Integration Guide

This guide provides multiple methods to integrate the Banner Planner tool into your Publii website.

## Integration Methods

Choose the method that best suits your needs:

1. **Method 1: Standalone Page** (Recommended) - Add as a custom static file
2. **Method 2: Embedded in Publii Page** - Embed using iframe in a Publii page
3. **Method 3: Custom Post Template** - Create a dedicated page template

---

## Method 1: Standalone Page (Recommended)

This method adds the Banner Planner as a standalone HTML file served alongside your Publii site.

### Steps:

1. **Copy the file**:
   - Copy `banner-tool.html` to your Publii site's output folder
   - Location: `Documents/Publii/sites/YOUR_SITE/output/banner-tool.html`

2. **Sync to server**:
   - In Publii, go to **Tools > Server**
   - Click **Sync your website** to upload the file

3. **Access the tool**:
   - Visit: `https://yoursite.com/banner-tool.html`

4. **Add to navigation** (Optional):
   - In Publii, go to **Theme > Menus**
   - Add a custom link: `/banner-tool.html`
   - Label it: "Banner Planner" or "Create a Banner"

### Pros:
- ✅ Fastest loading (no iframe overhead)
- ✅ Full functionality preserved
- ✅ Works offline if site is cached
- ✅ Easy to update

### Cons:
- ⚠️ Must manually copy file after each Publii sync
- ⚠️ Exists outside Publii's content management

---

## Method 2: Embedded in Publii Page

Embed the Banner Planner within a Publii page using an iframe.

### Steps:

1. **Create a new page** in Publii:
   - Go to **Pages > Add new page**
   - Title: "Banner Planner"
   - URL slug: `banner-planner`

2. **Switch to HTML view** (click `</>` icon)

3. **Paste the embed code**:
   Use one of these options:

   **Option A: Embed from GitHub Pages**
   ```html
   <div class="banner-tool-container">
       <iframe
           id="banner-tool-iframe"
           src="https://iancapstick.github.io/bannerapp/banner-tool.html"
           width="100%"
           height="800"
           frameborder="0"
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

   **Option B: Self-Hosted (if using Method 1)**
   ```html
   <div class="banner-tool-container">
       <iframe
           id="banner-tool-iframe"
           src="/banner-tool.html"
           width="100%"
           height="800"
           frameborder="0"
           style="border: none; min-height: 800px; display: block;">
       </iframe>
   </div>

   <script>
   window.addEventListener('message', function(e) {
       // Update origin to match your domain
       if (e.origin !== 'https://yoursite.com') return;
       if (e.data && e.data.type === 'bannerToolHeight') {
           const iframe = document.getElementById('banner-tool-iframe');
           if (iframe) {
               iframe.style.height = (e.data.height + 20) + 'px';
           }
       }
   });
   </script>
   ```

4. **Publish the page**

### Pros:
- ✅ Managed through Publii interface
- ✅ Inherits site navigation and styling
- ✅ Easy to maintain

### Cons:
- ⚠️ Slight performance overhead from iframe
- ⚠️ Requires external hosting (GitHub Pages) or Method 1

---

## Method 3: Custom Post Template

Create a custom Publii template that includes the Banner Planner inline.

### Steps:

1. **Locate your theme folder**:
   - Path: `Documents/Publii/sites/YOUR_SITE/input/themes/YOUR_THEME/`

2. **Create a new template**:
   - Copy an existing page template (e.g., `page.hbs`)
   - Rename it to `page-banner-tool.hbs`

3. **Edit the template**:
   - Find the content section (usually `{{{text}}}`)
   - Add the Banner Planner HTML inline (see `inline-version.html` in this folder)

4. **Update theme config**:
   - Edit `config.json` in your theme folder
   - Add the new template to the `postTemplates` array:
   ```json
   {
     "name": "page-banner-tool",
     "label": "Banner Tool Page"
   }
   ```

5. **Create a page in Publii**:
   - Create new page
   - Select "Banner Tool Page" template
   - Publish

### Pros:
- ✅ Fully integrated with Publii
- ✅ Consistent theming
- ✅ No iframe needed

### Cons:
- ⚠️ Requires theme modification
- ⚠️ More complex setup
- ⚠️ Template updates needed when tool is updated

---

## Method 4: Direct HTML Injection (Advanced)

For advanced users who want complete control.

### Steps:

1. **In Publii, go to**: Tools > Custom HTML

2. **Add to Footer**:
   - Paste the contents of `banner-tool.html` into a custom page
   - Or use JavaScript to load it dynamically

3. **Configure as needed**

### Pros:
- ✅ Maximum flexibility

### Cons:
- ⚠️ Complex setup
- ⚠️ May conflict with theme scripts
- ⚠️ Not recommended for beginners

---

## Files in This Integration Package

- **README.md** - This guide
- **banner-tool.html** - Standalone version (copy from parent directory)
- **embed-code.html** - Ready-to-paste iframe embed code
- **inline-version.html** - Full HTML for inline integration
- **custom-css.css** - Optional CSS overrides for Publii themes

---

## Updating the Tool

### For Method 1 (Standalone):
1. Replace `banner-tool.html` in the output folder
2. Re-sync your site

### For Method 2 (Embedded):
- If using GitHub Pages: No action needed (automatically updates)
- If self-hosted: Follow Method 1 update process

### For Method 3 (Custom Template):
1. Update the template file
2. Re-publish the page

---

## Troubleshooting

### Tool not displaying in iframe:
- Check browser console for errors
- Verify iframe `src` URL is correct
- Check CORS settings if self-hosting

### Styling conflicts:
- Add custom CSS to override Publii theme styles
- Use the provided `custom-css.css` file
- Add to **Theme > Custom CSS** in Publii

### Height not adjusting:
- Verify the postMessage script is included
- Check that origin URL matches your domain
- Ensure iframe has unique ID

### Navigation not visible:
- The tool is designed to be standalone
- Publii navigation won't show in Method 1
- Use Method 2 or 3 for integrated navigation

---

## Recommended Approach

**For most users**: Use **Method 1** (Standalone Page) combined with **Method 2** (create a Publii page with iframe embed pointing to the standalone file).

This gives you:
- Easy management through Publii
- Integrated navigation
- Fast loading times
- Simple updates

---

## Support

For issues with the Banner Planner tool itself, visit:
- GitHub: https://github.com/iancapstick/bannerapp

For Publii-specific questions:
- Publii Docs: https://getpublii.com/docs/
- Publii Forum: https://forum.getpublii.com/

---

## License

The Banner Planner is free to use and modify. Created to support activists and community organizers worldwide.
