# 💪 FitTrack – Free Fitness Tracker by Sumit Sharma

A complete, production-ready fitness tracker website built with **100% FREE tools**.
Similar to MyFitnessPal — tracks calories, BMI, water intake, streaks, and generates
diet plan leads via WhatsApp.

---

## 🚀 TECH STACK (All Free)

| Layer       | Technology               | Cost  |
|-------------|--------------------------|-------|
| Frontend    | Next.js 14 + Tailwind CSS | FREE  |
| Charts      | Chart.js + react-chartjs-2| FREE  |
| Database    | Firebase Firestore Spark  | FREE  |
| Food API    | OpenFoodFacts             | FREE  |
| Hosting     | Vercel Free Plan          | FREE  |
| WhatsApp    | wa.me click-to-chat       | FREE  |

---

## ✅ FEATURES

- 📱 **Mobile Number Login** — No OTP, no password. Mobile = unique ID
- 🍽️ **Calorie Tracker** — OpenFoodFacts API + 15 built-in Indian foods
- 📊 **Charts** — Daily, weekly comparison, monthly trends
- ⚖️ **BMI Calculator** — History tracking with gauge visualization
- 💧 **Water Tracker** — Daily intake with glass animation
- 🔥 **Streak Tracker** — Consecutive day tracking with milestones
- 🥗 **WhatsApp Diet CTA** — Auto-generates message with user's BMI
- 📈 **Progress Page** — Charts for weight, BMI, calorie trends
- 👤 **Profile** — Age, gender, activity level, calorie goal calculator
- ⚙️ **Admin Panel** — Password-protected user management

---

## 🛠️ STEP-BY-STEP SETUP

### STEP 1: Clone & Install

```bash
# Download/clone the project
git clone https://github.com/YOUR_USERNAME/fittrack-sumit.git
cd fittrack-sumit

# Install dependencies
npm install
```

---

### STEP 2: Firebase Setup (FREE Spark Plan)

#### 2.1 — Create Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"**
3. Name it: `fittrack-sumit` (or any name)
4. Disable Google Analytics (not needed)
5. Click **Create Project**

#### 2.2 — Enable Firestore

1. In Firebase Console → left sidebar → **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in test mode"** (we'll update rules after)
4. Choose a location closest to India: `asia-south1` (Mumbai) ✅
5. Click **Enable**

#### 2.3 — Get Firebase Config

1. In Firebase Console → **Project Settings** (gear icon ⚙️)
2. Scroll down → **"Your apps"** → Click **"</>"** (Web app)
3. Register app name: `fittrack-web`
4. Copy the `firebaseConfig` object — you'll need these values

#### 2.4 — Update Firestore Rules

1. In Firebase Console → **Firestore Database** → **Rules** tab
2. Replace everything with the contents of `firestore.rules` file
3. Click **Publish**

---

### STEP 3: Configure Environment Variables

```bash
# Copy the example file
cp .env.example .env.local

# Edit .env.local with your actual values
nano .env.local
```

Fill in your `.env.local`:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSy...your_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=fittrack-sumit.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=fittrack-sumit
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=fittrack-sumit.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123:web:abc123

# Your WhatsApp number (international format, no + or spaces)
# India +91 98765 43210 → 919876543210
NEXT_PUBLIC_WHATSAPP_NUMBER=919876543210

# Admin panel password (change this!)
NEXT_PUBLIC_ADMIN_PASSWORD=sumit@admin2024
```

---

### STEP 4: Test Locally

```bash
npm run dev
# Open http://localhost:3000
```

Test these features:
- [ ] Login with a mobile number
- [ ] Search for food (try "banana" or "rice")
- [ ] Log food and see calories update
- [ ] Calculate BMI
- [ ] Add water intake
- [ ] View progress charts
- [ ] Click "Get Personalized Diet Chart" (WhatsApp button)
- [ ] Go to /admin and login with your admin password

---

### STEP 5: Deploy to GitHub

```bash
# Initialize git (if not already)
git init
git add .
git commit -m "Initial FitTrack commit"

# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/fittrack-sumit.git
git branch -M main
git push -u origin main
```

---

### STEP 6: Deploy to Vercel (FREE)

#### Option A: Via Vercel Dashboard (Easiest)

1. Go to [vercel.com](https://vercel.com) → Sign up with GitHub
2. Click **"New Project"**
3. Import your `fittrack-sumit` repository
4. In **"Environment Variables"** section, add ALL variables from `.env.local`
5. Click **Deploy** → Wait ~2 minutes
6. Your site is live at `fittrack-sumit.vercel.app` 🎉

#### Option B: Via Vercel CLI

```bash
npm install -g vercel
vercel login
vercel

# Follow prompts. When asked about environment variables, 
# set them one by one or use Vercel dashboard.
```

#### Setting Environment Variables on Vercel:

1. Vercel Dashboard → Your Project → **Settings** → **Environment Variables**
2. Add each key-value pair from your `.env.local`
3. Set scope to **Production, Preview, Development**
4. Redeploy after adding variables

---

### STEP 7: Custom Domain (Optional, Free on Vercel)

1. Vercel Project → Settings → Domains
2. Add your domain (if you have one)
3. Or use the free `*.vercel.app` subdomain

---

## 📱 HOW USERS USE THE APP

1. **Visit your site** → Enter 10-digit mobile number
2. **Enter name** → Profile is created in Firestore
3. **Log meals** → Search food, enter grams, add to log
4. **Check BMI** → Enter height/weight, see category
5. **Track water** → Tap +250ml, +500ml buttons
6. **Get diet plan** → WhatsApp button sends their BMI to you

---

## 💰 FREE TIER LIMITS

### Firebase Firestore (Spark Free Plan):
- **50,000 reads/day** — Supports ~500 active users/day
- **20,000 writes/day** — Supports ~200 food logs/day
- **1 GB storage** — Years of data for small user base
- **10 GB bandwidth/month**

### Vercel Free Plan:
- **100 GB bandwidth/month**
- **Unlimited deployments**
- Custom domain support

### OpenFoodFacts API:
- **Completely unlimited** — No API key, no rate limits
- 3+ million foods in database

**For Sumit's use case (fitness influencer, lead generation), the free tier is more than sufficient.**

---

## 🏗️ FOLDER STRUCTURE

```
fittrack-sumit/
├── pages/
│   ├── _app.js         — App wrapper, global providers
│   ├── index.js        — Home / Dashboard
│   ├── tracker.js      — Food logging page
│   ├── progress.js     — Charts & progress
│   ├── bmi.js          — BMI calculator
│   ├── water.js        — Water tracker
│   ├── profile.js      — User settings
│   ├── admin.js        — Admin panel
│   └── 404.js          — Not found page
├── components/
│   ├── Layout.js                    — Navbar + bottom nav
│   ├── features/
│   │   ├── FoodSearch.js            — OpenFoodFacts search
│   │   ├── FoodLog.js               — Daily food log list
│   │   ├── BMICalculator.js         — BMI calc with gauge
│   │   ├── WaterTracker.js          — Water intake tracker
│   │   └── StreakAndWhatsApp.js     — Streak + WhatsApp CTA
│   └── charts/
│       └── Charts.js                — All Chart.js charts
├── lib/
│   ├── firebase.js      — Firestore CRUD operations
│   ├── openfoodfacts.js — Food search API
│   ├── utils.js         — Helpers (BMI calc, dates, etc.)
│   └── context.js       — React global state
├── styles/
│   └── globals.css      — Tailwind + custom styles
├── .env.example         — Environment variables template
├── firestore.rules      — Firestore security rules
├── next.config.js       — Next.js config
├── tailwind.config.js   — Tailwind config
└── package.json         — Dependencies
```

---

## 🗄️ FIRESTORE DATA STRUCTURE

```
users/
  {mobileNumber}/              ← e.g. "9876543210"
    profile/
      info                     ← name, age, gender, height, weight, BMI, goal
    logs/
      {YYYY-MM-DD}/            ← e.g. "2024-01-15"
        total                  ← total calories for the day
        entries/
          {entryId}/           ← individual food entry
            foodName, calories, protein, carbs, fat, quantity, mealType
    bmi/
      {bmiId}/                 ← BMI history entries
        height, weight, bmi, category, date
    water/
      {YYYY-MM-DD}/            ← daily water intake
        total                  ← total ml for the day
    streak/
      current                  ← count, lastDate, longestStreak
```

---

## 🔒 SECURITY NOTES

- Mobile numbers are stored as plain text in Firestore
- There's no authentication — any mobile number can access any data if guessed
- For a larger audience, consider adding Firebase Anonymous Auth
- Admin password is stored in environment variables (not 100% secure but sufficient)
- Never commit `.env.local` to GitHub

---

## 🆘 TROUBLESHOOTING

### "Firebase not configured" error:
→ Check that all `NEXT_PUBLIC_FIREBASE_*` variables are set in `.env.local`

### Food search returns no results:
→ OpenFoodFacts is a public API, sometimes slow. Try a different search term.
→ Use Quick Picks (built-in Indian foods) as fallback.

### Charts not showing:
→ Log food for at least 2-3 days first. Charts need data.

### WhatsApp button doesn't open correctly:
→ Verify `NEXT_PUBLIC_WHATSAPP_NUMBER` is in format `91XXXXXXXXXX`

### Firestore permission denied:
→ Check your Firestore Rules in Firebase Console
→ Rules should allow `read, write: if true;`

---

## 📞 SUPPORT

Built for **Sumit Sharma Fitness** — Free forever.
For issues, open a GitHub issue or WhatsApp the developer.
