# ✈️ WanderWorld - AI-Powered Travel Planning

> Let AI discover your perfect destinations based on your unique travel style

## ✨ Overview

**WanderWorld** is an intelligent travel planning application powered by OpenAI. Unlike traditional travel apps, WanderWorld uses AI to analyze your personal preferences and generate truly personalized destination recommendations across all continents, countries, and cities—all from a single AI analysis.

---

## 🤖 How It Works: Smart AI-Powered Journey

### 🎯 **Welcome Page - Tell Us About You**
Complete a quick 5-question questionnaire:
1. **Who are you traveling with?** (Solo/Couple/Family/Friends)
2. **Where are you from?** (Searchable list of 195 countries)
3. **What's your travel mood?** (Relaxation/Adventure/Culture/Nightlife/Nature/Food)
4. **Preferred atmospheres?** (Select up to 3: Beach/Urban/Mountains/Lakes/Forests/Islands/Countryside/Tourist Spots/Hidden Gems)
5. **Preferred currency?** (USD/EUR/GBP/THB/JPY/AUD)

### 🧠 **ONE AI Call - Comprehensive Analysis**
After clicking "Let's Wander", AI performs **one comprehensive analysis** that:
- Analyzes your travel profile
- Evaluates all 7 continents
- Recommends 2 personalized countries per continent
- Suggests **1 carefully curated city per country** (optimized for speed)
- Explains WHY each destination suits YOU specifically
- Respects your atmosphere preference (Hidden Gems vs Tourist Spots)
- Generates budget estimates in your selected currency

**Fast & Cost-Efficient**: Using GPT-4o-mini for 2-5 second response time, single API call saves tokens and money!

### 🌍 **Step 1: Select Continent**
View all 7 continents with **AI-powered dynamic content**:
- Number of matching countries (personalized for you)
- Why this continent suits your profile
- Static structure, dynamic recommendations

### 🗺️ **Step 2: Select Country**
Browse AI-recommended countries with:
- Personalized descriptions
- "Why for you" explanations
- Beautiful imagery
- Number of cities available

**No additional API calls** - data already loaded!

### 🏙️ **Step 3: Select City**
Explore AI-curated cities featuring:
- **Carefully selected city** (1 per country, optimized for complete global coverage)
- Personalized recommendations based on your preferences
- Atmosphere tags matching your selections
- Top attractions list (3 per city)
- "Why for you" reasoning
- **Hidden Gems awareness**: AI respects your preference for off-the-beaten-path vs popular destinations

**No additional API calls** - instant navigation!

### 💰 **Step 4: Budget & Duration**
- Choose your budget level (Budget/Moderate/Premium/Luxury)
- **AI-estimated costs** dynamically generated for each city
- See realistic budget breakdown based on local prices
- Select trip duration (1-30 days)

### 🎉 **Results: AI-Generated Trip Plan**
Comprehensive itinerary with:
- **Budget Breakdown**: Daily and total costs in your currency (AI-estimated)
  - Separate in-destination costs and round-trip flight calculations
  - Flight costs based on your home country to destination
  - Grand total includes all expenses
- **Day-by-Day Itinerary**: Activities, meals, estimated costs
- **Best Value Periods**: When to visit for best prices and weather
- **Personalized Tips**: Insider insights based on your profile
- **Local Recommendations**: Tailored to your travel mood and companion
- **Real Pricing**: AI-analyzed costs specific to your destination
- **💾 Save Trip**: Save your trip plan for later reference
- **📄 Export PDF**: Download your trip as a beautifully formatted PDF

---

## 🎨 Key Features

### 🤖 **AI-Powered Personalization**
- One-time comprehensive AI analysis
- Truly personalized recommendations (not generic lists)
- Every suggestion explains WHY it's perfect for you
- Considers your travel companion, mood, and preferences

### 💰 **Cost-Optimized & Lightning Fast**
- Single AI call for all destination data
- Uses GPT-4o-mini (~$0.0015 per request)
- Faster and smarter than GPT-3.5-turbo
- **2-5 second response time** (optimized prompt)
- Supports up to 16,384 tokens for complete responses
- Pre-loaded data for instant navigation
- No timeout errors - waits for complete response

### ✨ **Beautiful Modern Design**
- Animated paper plane logo 🛫
- Clean Arial fonts with responsive sizing (20px desktop, 18px mobile)
- Fluid typography using CSS clamp() for all screen sizes
- Loading animations with plane orbiting globe
- Gradient effects and smooth transitions
- Professional header with sticky navigation
- Dark theme with vibrant orange/gold accents
- Scroll-to-top navigation for seamless step transitions

### 💾 **Save & Export Your Trips**
- **Save Trips**: Store your favorite trip plans locally
- **My Trips Page**: Access all saved trips from header navigation
- **Export to PDF**: Download beautifully formatted trip plans
- **Grid Layout**: Visual trip cards with images and details
- **Quick Actions**: Delete or view saved trips instantly
- **Local Storage**: All data saved on your device for privacy

### 🔒 **Privacy & Security**
- API key stored locally only
- Never sent to our servers
- Backend proxy handles CORS
- Complete data privacy

### 🌍 **Comprehensive Coverage**
- All 7 continents
- 195 countries
- Thousands of cities
- Personalized for every destination
- **9 unique atmosphere options**: Beach, Urban, Mountains, Lakes, Forests, Islands, Countryside, Tourist Spots, Hidden Gems
- No duplicate preferences between mood and atmosphere questions
- Dynamic budget estimates per city

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 16+
- **OpenAI API Key** ([Get one free](https://platform.openai.com/api-keys))
- Modern web browser

### Installation

```bash
# Clone the repository
git clone https://github.com/bell912/wanderworld.git
cd wanderworld

# Install dependencies
npm install
```

### Running the App

**Two servers needed:**

```bash
# Terminal 1: Start backend proxy (Port 3003)
node server.js

# Terminal 2: Start frontend (Port 3000)
npm run dev
```

**Or use the combined command:**
```bash
npm run start
```

Then open: **http://localhost:3000**

### First Time Setup
1. Enter your OpenAI API key on the welcome page
2. Complete the 5-question questionnaire
3. Click "Let's Wander" and wait for AI analysis
4. Explore personalized recommendations!

---

## 🌐 Deploy & Share with Friends (100% Free)

### 🚀 Easiest Option: Vercel + Render (Free Forever)

**Step 1: Deploy Backend to Render (Free)**
```bash
# 1. Push your code to GitHub first
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/wanderworld.git
git push -u origin main

# 2. Go to https://render.com and sign up
# 3. Click "New +" → "Web Service"
# 4. Connect your GitHub repository
# 5. Configure:
#    - Name: wanderworld-backend
#    - Build Command: npm install
#    - Start Command: node server.js
#    - Environment: Node
# 6. Click "Create Web Service"
# 7. Wait 2-3 minutes, copy your backend URL
#    Example: https://wanderworld-backend.onrender.com
```

**Step 2: Update Frontend to Use Your Backend**
```typescript
// Edit: src/services/aiService.ts
// Find this line (around line 6):
const PROXY_URL = 'http://localhost:3003/api/openai';

// Replace with:
const PROXY_URL = import.meta.env.PROD 
  ? 'https://wanderworld-backend.onrender.com/api/openai'  // Your Render URL
  : 'http://localhost:3003/api/openai';
```

**Step 3: Deploy Frontend to Vercel (Free)**
```bash
# Install Vercel CLI
npm i -g vercel

# Build your app
npm run build

# Deploy (follow prompts)
vercel --prod

# You'll get a URL like: https://wanderworld-abc.vercel.app
```

**🎉 Done! Share your Vercel URL with friends!**

---

### ⚡ Quick Test (Temporary URL - ngrok Free)

If you just want to test with friends quickly (URL lasts while your computer is on):

```bash
# Install ngrok (one-time)
brew install ngrok  # macOS
# or download from https://ngrok.com/download

# Start your app
node server.js &  # Backend in background
npm run dev  # Frontend

# In another terminal, expose frontend
ngrok http 3000

# Share the URL it gives you!
# Example: https://abc123.ngrok-free.app
```

⚠️ **ngrok free tier**: URL changes every restart, 40 requests/minute limit

---

### 💡 Why These Are Free:

- **Vercel**: Unlimited hobby projects, auto-SSL, fast CDN
- **Render**: 750 free hours/month (enough for demos), auto-sleep after inactivity
- **ngrok**: Free tier for personal use, no credit card needed

---

## 🎨 Design Theme

### Color Palette
| Color | Hex | Usage |
|-------|-----|-------|
| **Deep Navy** | `#1A1F3A` | Background |
| **Dark Gray** | `#2A2A2A` / `#3D3D3D` | Cards, containers |
| **Vibrant Orange** | `#FF9F1C` | Primary actions, highlights |
| **Bright Gold** | `#FFB81C` | Accents, selected states |
| **Teal** | `#17A2B8` | Secondary elements |
| **White** | `#FFFFFF` | Text, cards |
| **Soft Gray** | `#F5F5F5` | Secondary text |

### Typography
- **All Text**: Arial, Helvetica, sans-serif (clean, readable)
- **Responsive Sizing**: CSS clamp() for fluid typography
  - h1: `clamp(2rem, 5vw, 3.5rem)`
  - h2: `clamp(1.5rem, 4vw, 2.5rem)`
  - Body: 16px desktop, 14px mobile
- **Theme**: Clean, professional, mobile-optimized
- **Accessibility**: High contrast, readable on all devices

### Visual Elements
- ✈️ Animated paper plane logo
- 🌍 Plane orbiting globe loading animation
- ✨ Gradient text effects
- 🎨 Clean, modern design
- 🎭 Hover animations and transitions
- 📱 Mobile-responsive design with fluid typography
- 🚀 Fast loading and smooth transitions

---

## 🛠️ Tech Stack

### Frontend
- **React** 18 + **TypeScript** 5.3
- **Vite** 5.0 (⚡ Lightning-fast)
- **TailwindCSS** 3.4 (Custom theme)
- **Zustand** 4.4 (State management with localStorage persistence)
- **React Router** 6.20 (Navigation)
- **html2canvas** 1.4.1 (PDF content capture)
- **jsPDF** 2.5.2 (PDF generation)

### Backend
- **Express** 4.22 (Proxy server)
- **Node.js** (Backend runtime)
- **CORS** 2.8 (Cross-origin handling)

### AI Integration
- **OpenAI API** (GPT-4o-mini for speed and quality)
- **Backend Proxy** (Handles CORS and API calls)
- **Cost Optimization** (Single comprehensive call)
- **Speed Optimization** (2-5 second response time)
- **Smart Prompting** (Ultra-concise for faster, complete responses)
- **Large Context Window** (16,384 tokens for all 7 continents)
- **Currency-Aware** (Budget estimates in user's selected currency)
- **Flight Cost Calculation** (Origin-based realistic pricing)

---

## 📱 User Experience Flow

```
Home Screen
    ↓
Welcome Page (5 Questions)
    ↓
[AI Analysis] - ONE COMPREHENSIVE CALL (2-5 seconds)
  ├─ Analyze travel profile
  ├─ Evaluate all 7 continents
  ├─ Recommend 2 countries per continent
  ├─ Suggest 1 curated city per country
  └─ Respect Hidden Gems vs Tourist Spot preference
    ↓
Step 1: Select Continent (Dynamic AI content)
    ↓
Step 2: Select Country (Pre-loaded AI data)
    ↓
Step 3: Select City (Pre-loaded AI data)
    ↓
Step 4: Budget & Duration
    ↓
Results Page:
  ├─ 💰 Budget Breakdown (with Flight Costs)
  ├─ 🗓️ Day-by-Day Itinerary
  ├─ 🏆 Best Value Periods
  ├─ 💡 Personalized Tips
  ├─ 🌟 Local Insights
  ├─ 💾 Save Trip Button
  └─ 📄 Export PDF Button
    ↓
My Trips Page:
  ├─ View All Saved Trips
  ├─ Grid Layout with Trip Cards
  ├─ Delete or View Trip Details
  └─ Quick Access from Header Navigation
```

---

## 🌟 Key Benefits

✅ **Truly Personalized** - AI analyzes YOUR preferences  
✅ **Lightning Fast** - 2-5 second AI generation with GPT-4o-mini  
✅ **Cost-Efficient** - One AI call instead of multiple (~$0.0015 per trip)  
✅ **Global Coverage** - 1 carefully curated city per country across all continents  
✅ **Hidden Gems Aware** - Respects off-the-beaten-path preferences  
✅ **Fast Navigation** - Pre-loaded data, instant browsing  
✅ **Why Explanations** - Understand why destinations suit you  
✅ **Save & Export** - Save trips and download as PDF  
✅ **My Trips** - Manage all saved trips in one place  
✅ **Flight Costs** - Realistic pricing from your home country  
✅ **Currency Support** - Budget estimates in your preferred currency  
✅ **Beautiful UI** - Modern, clean, responsive design  
✅ **Privacy-First** - API key and data never leave your device  
✅ **Mobile Friendly** - Fluid typography, perfect on any device  

---

## 🗺️ AI-Powered Coverage

### How AI Personalizes Your Journey:
- **Profile Analysis**: Understands your travel companion, home country, mood, and atmosphere preferences
- **Intelligent Matching**: Recommends destinations that truly fit YOUR profile
- **Explanation-Driven**: Every recommendation includes "Why for you" reasoning
- **Comprehensive Scope**: All 7 continents analyzed in one go

### Global Coverage:
- 🌏 **Asia** - Personalized country recommendations
- 🌍 **Europe** - Tailored to your travel style
- 🌎 **North America** - Based on your mood
- 🌎 **South America** - Matched to your preferences
- 🌍 **Africa** - Customized for your group
- 🌏 **Oceania** - AI-curated experiences
- ❄️ **Antarctica** - Unique adventure options

*AI generates recommendations for 2 countries per continent, 1 carefully curated city per country - all personalized for you! Hidden Gems preference is strictly respected.*

---

## 🏗️ Architecture

### Frontend (Port 3000)
- React SPA with TypeScript
- Vite for fast development
- TailwindCSS for styling
- Zustand for state management

### Backend Proxy (Port 3003)
- Express server
- Handles OpenAI API calls
- Solves CORS issues
- Keeps API keys secure

### AI Integration
- One comprehensive AI call after questionnaire
- **GPT-4o-mini model** (speed & cost optimized)
- **2-5 second response time** (vs 30-60s with GPT-4)
- Generates all destinations data in single request
- Pre-loads for instant navigation
- No timeout limits - waits for complete response

---

## 💡 Why WanderWorld?

### Traditional Travel Apps:
❌ Generic "Top 10" lists  
❌ Not personalized to YOU  
❌ Multiple slow API calls  
❌ No explanation why destinations are recommended  
❌ Static, boring content  

### WanderWorld:
✅ **AI analyzes YOUR unique profile**  
✅ **Explains WHY each destination suits you**  
✅ **One fast AI call, instant browsing**  
✅ **Save trips and export to PDF**  
✅ **Flight costs calculated from your location**  
✅ **Truly personalized recommendations**  
✅ **Beautiful, engaging interface**  
✅ **Cost-efficient and privacy-first**  

---

## 📈 Roadmap

### Phase 1 (Current) ✅
- [x] AI-powered personalization with GPT-4o-mini
- [x] Comprehensive one-call generation (2-5 seconds)
- [x] Beautiful modern UI with clean responsive design
- [x] Speed optimization (GPT-4o-mini, 16K token support)
- [x] Cost optimization (~$0.0015 per request)
- [x] Optimized city selection (1 per country for global coverage)
- [x] Hidden Gems vs Tourist Spots awareness
- [x] Dynamic budget estimates in selected currency
- [x] Enhanced atmosphere options (9 unique categories)
- [x] Improved error handling and validation
- [x] Mobile-responsive typography
- [x] Proper flow reset when starting new journey
- [x] **Save Trip functionality** (localStorage persistence)
- [x] **Export to PDF** (html2canvas + jsPDF)
- [x] **My Trips page** (manage saved trips)
- [x] **Flight cost calculation** (origin-based realistic pricing)
- [x] **Scroll-to-top navigation** (smooth UX)

### Phase 2 (Coming Soon)
- [ ] Real-time flight & hotel integration
- [ ] Multi-language support (Thai, Japanese, Chinese)
- [ ] Share trip plans (social sharing)
- [ ] Social features (travel buddy matching)
- [ ] Offline mode

### Phase 3 (Future)
- [ ] Mobile app (iOS/Android)
- [ ] AI chatbot for questions
- [ ] Community reviews and photos
- [ ] Carbon footprint calculator
- [ ] Virtual tours with AI narration

---

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support & Community

### Get Help
- 🐛 Issues: [GitHub Issues](https://github.com/bell912/wanderworld/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/bell912/wanderworld/discussions)

### Share Your Adventures
- Tag us in your travel photos!
- Share your AI-generated trip plans

---

## 🎉 Let AI Plan Your Perfect Adventure!

Ready to discover destinations perfectly matched to YOU? Get your OpenAI API key and start exploring!

**Happy Wandering! ✈️🌍✨**

---

<div align="center">

**Made with ❤️ by AI-Powered Travel Enthusiasts**

[Get Started](https://github.com/bell912/wanderworld) • [Report Bug](https://github.com/bell912/wanderworld/issues) • [Request Feature](https://github.com/bell912/wanderworld/issues)

**Powered by OpenAI GPT-4o-mini** 🤖⚡💨

</div>
