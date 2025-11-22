# NextGen Visuals — Website README

This README provides documentation for the **NextGen Visuals** website hosted at **Nextgenvisuals.in**. It covers project structure, features, setup instructions, customization guidelines, and deployment options.

---

## 🚀 Project Overview

NextGen Visuals is a modern, responsive single-page website created for a creative studio specializing in:

* Branding & Identity Design
* Motion Graphics
* AI-Generated Visuals
* Digital Content & Campaign Assets

The website is designed to be:

* Fast & lightweight
* SEO-ready
* Mobile responsive
* Easy to edit and deploy

---

## 📁 Project Structure

```
root/
│ index.html       → Main website source file
│ assets/          → Logos, images, icons (optional)
│ css/             → External CSS (if separated later)
│ js/              → Scripts (optional)
```

Currently, the project uses **inline CSS and minimal JS** for ease of use.

---

## 🧩 Features

### ✔ Clean UI & responsive layout

### ✔ About, Services, Portfolio, and Contact sections

### ✔ Demo contact form

### ✔ Placeholder portfolio images

### ✔ Social media links

### ✔ SEO-friendly meta tags

---

## 🔧 How to Edit the Website

### 1. **Change Brand Name / Logo**

Inside `index.html`, edit:

```
<div class="mark">NV</div>
<div>NextGen Visuals</div>
```

Replace with your own logo or text.

### 2. **Update Colors**

Modify the CSS section:

```
:root{
  --accent:#4f46e5;
  --muted:#6b7280;
  --bg:#0f172a;
}
```

### 3. **Replace Portfolio Images**

Search for:

```
<img src="https://via.placeholder.com/...">
```

Replace with your own image URLs.

### 4. **Update Contact Details**

Inside Contact Card:

```
Email: hello@nextgenvisuals.in
Phone: +91 90000 00000
```

### 5. **Enable Real Contact Form**

Currently form is demo-only.
To enable:

* Ad
