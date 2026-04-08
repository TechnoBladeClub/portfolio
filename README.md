# 🌐 Open Portfolio — Community Contributions

A collaborative showcase where developers, designers, and builders add their own portfolio pages. Each contributor creates a personal page inside their own folder — simple, clean, and fully yours.

---

## 📁 Project Structure

```
/
├── README.md          ← You are here
├── index.html         ← Main landing page (lists all contributors)
├── your-name/
│   └── index.html     ← your-name's portfolio (example)
├── your-name/
│   └── index.html     ← Your portfolio goes here
└── ...
```

---

## 🤝 How to Contribute — GitHub Flow

Follow these steps to add **your own portfolio page** to this project.

### Step 1 — Fork the Repository

Click the **Fork** button at the top right of this repository to create your own copy.

### Step 2 — Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/open-portfolio.git
cd open-portfolio
```

### Step 3 — Create a New Branch

Always work on a new branch — **never commit directly to `main`**.

```bash
git checkout -b add-portfolio-your-name
```

> 💡 Branch naming convention: `add-portfolio-[your-name]`  
> Example: `add-portfolio-john-doe`

### Step 4 — Create Your Portfolio Folder

Create a folder using your name (lowercase, no spaces):

```bash
mkdir your-name
```

Inside it, create your `index.html` — this is your personal portfolio page. You can include CSS and JS either inline or in separate files within your folder.

```
your-name/
├── index.html      ← required
├── style.css       ← optional
└── script.js       ← optional
```

### Step 5 — Stage and Commit

```bash
git add your-name/
git commit -m "feat: add portfolio for Your Name"
```

> 💡 Commit message convention: `feat: add portfolio for [Your Name]`

### Step 6 — Push to Your Fork

```bash
git push origin add-portfolio-your-name
```

### Step 7 — Open a Pull Request

1. Go to the original repository on GitHub
2. Click **"Compare & pull request"**
3. Fill in the PR title: `Add portfolio — Your Name`
4. Describe yourself briefly in the PR description
5. Submit the PR 🚀

---

## ✅ Contribution Checklist

Before submitting your PR, make sure:

- [ ] Your folder is named in lowercase with no spaces (e.g., `john-doe/`)
- [ ] Your folder contains at least an `index.html`
- [ ] Your page is **self-contained** (no broken external dependencies)
- [ ] Your branch is named `add-portfolio-your-name`
- [ ] You are **not modifying** any other contributor's folder
- [ ] You are **not modifying** `README.md` or the root `index.html`

---

## 📐 Portfolio Page Guidelines

Your portfolio page is entirely yours — express yourself freely. That said, keep it:

- **Self-contained** — all assets in your folder
- **Respectful** — no offensive or harmful content
- **Performant** — avoid loading huge unoptimized assets

There's no template to follow. Look at the `your-name/` folder for inspiration.

---

## 🌟 Contributors

| Name | Folder | Preview |
|------|--------|---------|
| *Your Name* | *`/your-name`* | *Your tagline here* |

---

## 📜 License

This project is open source under the [MIT License](LICENSE).  
Each contributor retains full ownership of the content in their personal folder.

---

<div align="center">
  Made with ❤️ — one portfolio at a time
</div>
