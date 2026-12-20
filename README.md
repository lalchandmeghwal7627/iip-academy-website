<div align="center">

# 🎓 IIP Academy — Website Project

**A multi-page educational institute website built with HTML5 and CSS3**

[![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Responsive](https://img.shields.io/badge/Layout-Responsive-16A34A?style=for-the-badge)](#)

*A clean, beginner-friendly static website with separate pages, shared styling, and a dedicated image-assets folder.*

</div>

---

## ✨ Project Overview

IIP Academy is a static website concept for an IT training institute. It presents the academy, its courses, gallery, enquiry form, and contact information through six individually linked HTML pages.

### 📌 Website Pages

| Page | File | Purpose |
|---|---|---|
| 🏠 Home | `index.html` | Main landing page, course highlights, and workflow section |
| ℹ️ About Us | `about.html` | Academy introduction and reasons to choose the institute |
| 📚 Courses | `courses.html` | Training courses and course information |
| 🖼️ Gallery | `gallery.html` | Image gallery |
| 📝 Enquiry | `enquiry.html` | Enquiry form for visitors |
| 📞 Contact Us | `contact.html` | Contact details and map image |

## 🎨 UI & Features

- Separate HTML page for each main website section.
- Shared `style.css` file for a consistent visual design.
- Header navigation, sidebar navigation, and footer quick links.
- Navigation between pages using normal HTML `<a>` links.
- Course highlights and image gallery.
- Enquiry form with common HTML form controls.
- Reusable image assets stored in the `images/` directory.
- No JavaScript, framework, package installation, or build process required.

## 🧰 Technologies Used

| Technology | Usage |
|---|---|
| HTML5 | Page structure, navigation, content, and form |
| CSS3 | Layout, colors, spacing, and visual styling |
| Image assets | Logo, banners, course icons, gallery, and supporting graphics |

## 📁 Project Structure

```text
IIP-Academy/
│
├── index.html
├── about.html
├── courses.html
├── gallery.html
├── enquiry.html
├── contact.html
├── style.css
├── README.md
│
└── images/
    ├── logo.png
    ├── banners.png
    ├── banner.gif
    ├── php.png
    ├── python.png
    ├── graphic-design.png
    ├── digi-mkting.png
    ├── seo.png
    ├── abdroid.png
    ├── wordpress.png
    ├── java.png
    ├── web.png
    ├── INFO.png
    ├── map.png
    └── ...other image assets
```

## 🚀 How to Run

1. Download or extract the project ZIP.
2. Keep all HTML files, `style.css`, and the `images` folder together.
3. Open `index.html` in any modern web browser.
4. Use the navigation links to visit the other pages.

> **Important:** Do not rename or move the `images` folder unless you also update the image paths in the HTML files.

## 🔗 Page Navigation

The website uses standard anchor tags to connect pages:

```html
<a href="index.html">Home</a>
<a href="about.html">About Us</a>
<a href="courses.html">Courses</a>
<a href="gallery.html">Gallery</a>
<a href="enquiry.html">Enquiry</a>
<a href="contact.html">Contact Us</a>
```

All pages load the common stylesheet:

```html
<link rel="stylesheet" href="style.css">
```

## 🖼️ Image Assets

All images used by the website are kept inside the `images/` folder. Example:

```html
<img src="images/logo.png" alt="IIP Academy">
```

Keep the folder name and file names unchanged so that images continue to load correctly.

## 🛠️ Customization

- **Text/content:** Edit the relevant `.html` file.
- **Colors, spacing, and layout:** Edit `style.css`.
- **Images:** Replace files inside `images/` while keeping their names, or update the corresponding `src` paths.
- **Navigation:** Update the `href` values in the page navigation wherever needed.

## 📋 Notes

- This is a front-end static website project.
- The enquiry form is a visual HTML form; form submission is not connected to a backend service.
- The project can be opened locally without a web server.
- Contact details and content should be reviewed before using the website publicly.

---

<div align="center">

**Made with ❤️ using HTML & CSS**

*IIP Academy Website Project*

</div>
