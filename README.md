# Forbidden Words Website

This is the official website for Forbidden Words mobile app, hosted on GitHub Pages at `https://lkmcelik.github.io/forbiddenwords`

## 📁 Files

- `index.html` - Landing page with app information and features
- `privacy-policy.html` - Privacy policy page (required by App Store & Google Play)
- `style.css` - Styling with candy-themed design matching the app
- `README.md` - This file

## 🚀 Deployment to GitHub Pages

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top-right corner → "New repository"
3. Repository name: `forbiddenwords`
4. Set to **Public**
5. Do NOT initialize with README (we already have one)
6. Click "Create repository"

### Step 2: Initialize Git and Push

Open Terminal in the `forbiddenwords-website` folder and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial website commit"

# Add remote (replace with your GitHub username if different)
git remote add origin https://github.com/lkmcelik/forbiddenwords.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub: `https://github.com/lkmcelik/forbiddenwords`
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under "Source":
   - Select **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**

### Step 4: Wait for Deployment

- GitHub will build and deploy your site (takes 1-2 minutes)
- Once ready, you'll see: "Your site is live at `https://lkmcelik.github.io/forbiddenwords/`"
- Click the URL to verify

## 🔗 URLs

After deployment, these URLs will be available:

- **Homepage:** `https://lkmcelik.github.io/forbiddenwords/`
- **Privacy Policy:** `https://lkmcelik.github.io/forbiddenwords/privacy-policy.html`

## 📱 Update App Code

After your website is live, update the privacy policy URL in your app:

**File:** `src/screens/SettingsScreen.tsx`

**Line 53:** Change from:
```javascript
const privacyUrl = 'https://your-website.com/privacy-policy';
```

To:
```javascript
const privacyUrl = 'https://lkmcelik.github.io/forbiddenwords/privacy-policy.html';
```

## ✏️ Customization

### Update Contact Email

Before publishing, update the contact email in:
- `privacy-policy.html` - Line with `support@forbiddenwords.com`
- `index.html` - Footer link

### Add App Store Links

Once your app is published, update the download links in `index.html`:

```html
<!-- Replace "#" with actual App Store URLs -->
<a href="https://apps.apple.com/app/..." class="btn btn-primary">
    🍎 Download on App Store
</a>
<a href="https://play.google.com/store/apps/details?id=..." class="btn btn-primary">
    🤖 Get it on Google Play
</a>
```

### Update Privacy Policy Date

Update the "Last Updated" date in `privacy-policy.html` when making changes.

## 🔄 Making Updates

To update the website after initial deployment:

```bash
# Make your changes to HTML/CSS files

# Stage changes
git add .

# Commit changes
git commit -m "Update website content"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild and deploy your changes (1-2 minutes).

## 📋 Pre-Publishing Checklist

Before submitting your app to stores:

- [ ] Website is live at `https://lkmcelik.github.io/forbiddenwords/`
- [ ] Privacy policy is accessible
- [ ] Contact email is updated in privacy policy
- [ ] App code updated with correct privacy URL
- [ ] Last Updated date is current
- [ ] Test all links on the website
- [ ] App Store/Google Play links added (after app approval)

## 🛠 Technical Details

- **Framework:** Plain HTML/CSS/JavaScript (no build process needed)
- **Hosting:** GitHub Pages (free)
- **SSL:** Automatic HTTPS via GitHub
- **Custom Domain:** Optional - can add later in GitHub Pages settings

## 📞 Support

For questions or issues:
- Update `support@forbiddenwords.com` to your actual email
- Or add a contact form to the website

---

**Note:** Make sure to consult with a legal professional to review your privacy policy before publishing to app stores.
