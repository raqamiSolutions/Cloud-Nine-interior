# Cloud Nine Interiors - Editable Company Profile

## 📄 Overview
This is a fully editable HTML version of your Cloud Nine Interiors company profile. All text is editable, images can be replaced, and the document is formatted for A4 size (210mm × 297mm) in portrait orientation.

## ✅ What You Get
- **18 pages** of fully editable content
- **A4 portrait format** - print-ready
- **Editable text** - all content can be modified
- **Image placeholders** - easy to replace with your images
- **Professional design** - navy blue (#1a2847) and gold (#d4af37) color scheme
- **Export to PDF** - can be saved as PDF with editable layers

## 🎨 Design Features
- **Classic luxury aesthetic** with navy and gold colors
- **Elegant typography** using Playfair Display (serif) and Inter (sans-serif)
- **Consistent layout** across all pages
- **Professional spacing** and alignment
- **Print-optimized** for high-quality output

## 📝 How to Edit Text

### Option 1: Edit in Browser (Simple)
1. Open `cloud-nine-profile.html` in any web browser
2. Right-click → "Inspect" or press F12
3. Find the text you want to change in the HTML
4. Double-click and edit directly
5. Copy the modified HTML and save it

### Option 2: Edit in Text Editor (Recommended)
1. Open `cloud-nine-profile.html` in any text editor (VS Code, Sublime, Notepad++)
2. Search for the text you want to change (Ctrl+F)
3. Edit the text between HTML tags
4. Save the file
5. Refresh your browser to see changes

**Example:**
```html
<!-- Change this: -->
<h1 class="serif">Cloud Nine Interiors</h1>

<!-- To this: -->
<h1 class="serif">Your Company Name</h1>
```

## 🖼️ How to Replace Images

### Current Image Placeholders:
1. **Page 3**: Office space image (800x400px)
2. **Page 5**: Architectural image (800x300px)
3. **Page 7**: Blueprint/architectural drawing (800x300px)

### To Replace Images:
1. Find this code in the HTML:
```html
<div class="image-placeholder">
    [Replace with office space image - 800x400px]
</div>
```

2. Replace it with:
```html
<img src="your-image.jpg" alt="Description" style="width: 100%; height: auto; border-radius: 8px; margin: 20px 0;">
```

### Image Best Practices:
- **Recommended dimensions** as noted in placeholders
- **File formats**: JPG, PNG, or WebP
- **Optimize images** for web (compress to reduce file size)
- **Use high-quality images** for professional appearance

## 🎯 How to Add Real Project Images

For each project page (Pages 8-14), you can add project images:

```html
<!-- Add this after the project-header div -->
<div style="margin: 30px 0;">
    <img src="project-image.jpg" alt="Project Name" style="width: 100%; height: auto; border-radius: 8px;">
</div>
```

## 🎨 How to Customize Colors

### Primary Colors:
- **Navy Blue**: `#1a2847`
- **Gold**: `#d4af37`
- **White**: `#ffffff`

To change colors, search and replace in the CSS section (between `<style>` tags):

```css
/* Change navy blue */
background: #1a2847;  /* Replace with your color */

/* Change gold */
color: #d4af37;  /* Replace with your color */
```

## 📊 How to Export to PDF

### Method 1: Browser Print (Best Quality)
1. Open `cloud-nine-profile.html` in Google Chrome or Edge
2. Press `Ctrl+P` (Windows) or `Cmd+P` (Mac)
3. **Destination**: "Save as PDF"
4. **Layout**: Portrait
5. **Paper size**: A4
6. **Margins**: None or Default
7. **Scale**: 100%
8. ✅ Check "Background graphics"
9. Click "Save"

### Method 2: Use a PDF Converter
1. Upload the HTML file to:
   - https://www.html2pdf.com/
   - https://pdfcrowd.com/
   - https://www.sejda.com/html-to-pdf
2. Download the generated PDF

### Method 3: Use Canva (For Canva Editing)
1. Open the HTML file in browser
2. Take high-quality screenshots of each page (use browser extensions like "Full Page Screenshot")
3. Import screenshots into Canva as separate pages
4. Now you can edit text overlays and images in Canva

## 🔧 Advanced Customization

### Change Fonts:
Fonts are loaded from Google Fonts. To change:
```html
<!-- In the <head> section, change this line: -->
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;600;700&display=swap" rel="stylesheet">

<!-- Then update in CSS: -->
font-family: 'YourFont', sans-serif;
```

### Adjust Spacing:
```css
/* Page padding */
.content-page {
    padding: 25mm 20mm;  /* Top/bottom, Left/right */
}
```

### Add New Pages:
```html
<!-- Copy any existing page div and modify content -->
<div class="page content-page">
    <div class="page-header">YOUR HEADER</div>
    <h2 class="section-title serif">Your Title</h2>
    <!-- Your content here -->
</div>
```

## 📱 Responsive Behavior
- **Designed for**: Desktop and print (A4 size)
- **Not optimized for**: Mobile viewing (as it's a document format)
- **Best viewed in**: Modern browsers (Chrome, Edge, Firefox, Safari)

## 🎓 Editing Tips

### 1. Team Member Photos
Replace the circular initials with real photos:
```html
<!-- Replace this: -->
<div class="team-avatar">JR</div>

<!-- With this: -->
<div class="team-avatar">
    <img src="team-member.jpg" alt="Name" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
</div>
```

### 2. Client Logos
Replace text with actual logos:
```html
<!-- Replace this: -->
<div class="client-item">Ramco</div>

<!-- With this: -->
<div class="client-item">
    <img src="ramco-logo.png" alt="Ramco" style="max-width: 100%; height: auto;">
</div>
```

### 3. Add More Projects
Copy pages 8-14 structure and modify the content for additional projects.

## 🔍 Quality Checklist

Before exporting to PDF:
- ✅ All text is updated
- ✅ All images are replaced
- ✅ Colors match your brand
- ✅ Contact information is current
- ✅ Preview in browser looks correct
- ✅ Check spelling and grammar
- ✅ Test print/export to verify A4 size

## 📂 File Structure
```
/app/
└── cloud-nine-profile.html (Main file - open this in browser)
```

## 🆘 Troubleshooting

**Q: Images don't show up**
- Make sure image files are in the same folder as the HTML file
- Or use full URLs: `src="https://yourwebsite.com/image.jpg"`

**Q: PDF export cuts off content**
- Check print settings: margins should be "None" or "Default"
- Ensure scale is 100%
- Try different browsers (Chrome recommended)

**Q: Colors look different when printed**
- Enable "Background graphics" in print settings
- Use "Save as PDF" instead of physical printing first

**Q: Fonts don't appear**
- Ensure you have internet connection (fonts load from Google Fonts)
- Or download fonts and embed them locally

**Q: Want to edit in Canva?**
- Export each page as PNG (use screenshot tool)
- Import PNGs to Canva as separate pages
- Edit overlays and images in Canva

## 💡 Pro Tips

1. **Keep a backup**: Always save the original HTML before making major changes
2. **Test frequently**: Preview in browser after each major edit
3. **Use version control**: Save different versions (v1, v2, etc.)
4. **Optimize images**: Compress images to reduce file size without losing quality
5. **Print test**: Do a test export to PDF early to catch any formatting issues

## 📞 Support

If you need to modify specific elements or add features:
1. Identify the section you want to change
2. Search for that text in the HTML file
3. Make changes carefully
4. Test in browser immediately

## 🎉 Ready to Use!

Your editable company profile is ready! Open `cloud-nine-profile.html` in your browser to view it.

**Next Steps:**
1. Open the HTML file in a text editor
2. Replace placeholder text with your specific content
3. Add your real images
4. Export to PDF when done
5. Use the PDF for presentations or Canva editing

---

**File**: `cloud-nine-profile.html`  
**Format**: HTML5 with embedded CSS  
**Size**: A4 Portrait (210mm × 297mm)  
**Pages**: 18 pages + structure  
**Editable**: ✅ All text  
**Images**: ✅ Replaceable placeholders  
**Print Ready**: ✅ Optimized for PDF export
