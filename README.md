# Stage-Zero

# 🌐 Accessible, Responsive Profile Card

This project is a simple, accessible, and responsive **Profile Card component** built using **semantic HTML**, **modern CSS**, and **vanilla JavaScript**.  
It demonstrates best practices in accessibility, responsiveness, and clean front-end structure — while including testable attributes (`data-testid`) for automated testing.

---

## 🧩 Project Overview

The goal of this project is to build a **Profile Card** that:
- Follows **semantic HTML** structure for accessibility.
- Uses **Flexbox/Grid** for a clean, responsive layout.
- Displays **current time in milliseconds** using JavaScript.
- Includes all required content elements with the specified `data-testid` attributes.
- Ensures keyboard navigation, focus visibility, and semantic meaning.

---

## 🧱 Core Structure

| Element | `data-testid` | Description |
|----------|---------------|-------------|
| Profile Card Root | `test-profile-card` | Wraps the entire card component |
| Name | `test-user-name` | Plain text user name |
| Bio | `test-user-bio` | Short biography paragraph |
| Current Time | `test-user-time` | Displays `Date.now()` in milliseconds |
| Avatar | `test-user-avatar` | User photo/image with `alt` text |
| Social Links List | `test-user-social-links` | List container for all social links |
| Individual Social Links | `test-user-social-<network>` | e.g. `test-user-social-twitter` |
| Hobbies List | `test-user-hobbies` | List of user hobbies |
| Dislikes List | `test-user-dislikes` | List of user dislikes |

---

## 🧠 Accessibility & Semantics

- **Semantic HTML**: Uses `<article>`, `<header>`, `<figure>`, `<nav>`, and `<section>` for clear structure.
- **Keyboard Accessible**: All links are focusable with visible outlines.
- **Responsive Design**: Layout adapts gracefully across mobile, tablet, and desktop.
- **Alt Text**: Avatar image includes an appropriate alt description.

---

## ⚙️ How It Works

- The **current time** is displayed in milliseconds and updates every second using `Date.now()`.
- The **avatar** is loaded from a URL and includes an `alt` attribute for accessibility.
- **Social links** open in a new tab (`target="_blank"`) with proper security attributes (`rel="noopener noreferrer"`).

---

## 💻 Technologies Used

- **HTML5** (semantic and accessible structure)
- **CSS3** (Flexbox + responsive layout)
- **Vanilla JavaScript** (dynamic time update)
- No frameworks, no dependencies — pure front-end fundamentals.

---

## 📦 Installation & Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/accessible-profile-card.git
