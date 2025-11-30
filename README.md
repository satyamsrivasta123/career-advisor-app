# 🎓 Career Advisor - AI-Powered Career Planning App

A comprehensive career planning application with AI-powered roadmaps, skill gap analysis, resume evaluation, and more.

---

## 🚀 How to Run This App (Step-by-Step)

### **Prerequisites** 
Make sure you have these installed on your computer:
- **Node.js** (version 16 or higher) - [Download from nodejs.org](https://nodejs.org/)
- **npm** (comes with Node.js)

### **Step 1: Open the Project**
1. Open **File Explorer**
2. Navigate to: `C:\Users\HP\Desktop\career-advisor-app\career-advisor`
3. Right-click in the folder and select **"Open with Code"** (if you have VS Code)
   
   OR
   
   Open Command Prompt/PowerShell and type:
   ```cmd
   cd C:\Users\HP\Desktop\career-advisor-app\career-advisor
   ```

### **Step 2: Install Dependencies** (First Time Only)
If this is your first time running the app OR if you see errors, run:
```cmd
npm install
```
This will install all required packages. **Wait for it to complete** (may take 2-3 minutes).

### **Step 3: Run the Development Server**
```cmd
npm run dev
```

### **Step 4: Open in Browser**
- Look for a message like: `Local: http://localhost:5173/`
- Open your browser and go to: **http://localhost:5173/**
- The app should now be running! 🎉

### **To Stop the Server**
Press `Ctrl + C` in the terminal/command prompt

---

## 📦 Quick Commands Reference

```cmd
# Install dependencies (first time only or after updates)
npm install

# Run the app in development mode
npm run dev

# Build the app for production
npm run build

# Preview the production build
npm run preview
```

---

## 📁 Project Structure

```
career-advisor/
├── src/
│   ├── components/          # React components
│   │   ├── SkillDemand/    # Skill demand heatmap components
│   │   ├── ResumeAnalyzer/ # Resume analyzer components
│   │   ├── ModernHomePage.jsx
│   │   ├── RoadmapView.jsx
│   │   ├── Layout.jsx
│   │   └── ... (other components)
│   │
│   ├── data/               # Data files
│   │   ├── careerData.js   # Career roadmap data
│   │   └── skillDemandData.js # Skill demand dataset
│   │
│   ├── utils/              # Utility functions
│   │   ├── roadmapGenerator.js
│   │   ├── demandAnalyzer.js
│   │   └── ... (other utils)
│   │
│   ├── App.jsx            # Main app component
│   ├── LandingPage.jsx    # Landing page
│   ├── index.css          # Global styles
│   └── main.jsx           # Entry point
│
├── public/                # Static assets
├── package.json           # Dependencies and scripts
├── vite.config.js        # Vite configuration
└── tailwind.config.js    # Tailwind CSS config
```

---

## ✨ Main Features

### 1. **AI Roadmap Builder** 🗺️
- Personalized learning roadmaps
- Week-by-week breakdown
- Progress tracking
- **Access**: Sidebar → "Roadmap"

### 2. **Skill Demand Heatmap** 🔥
- Real-time skill demand analysis
- 6-month future predictions
- Color-coded heatmap
- Gap score calculation
- **Access**: Sidebar → "Skill Demand Heatmap"

### 3. **Skill Gap Finder** 📊
- Compare your skills with industry standards
- Identify missing skills
- Priority-based learning path
- **Access**: Sidebar → "Skill Gap"

### 4. **Resume Analyzer** 🔍
- Upload PDF resume
- ATS compatibility score
- Skill extraction
- Job fit analysis
- **Access**: Sidebar → "Resume Analyzer"

### 5. **Interview Simulator** 🎙️
- AI-powered mock interviews
- Practice questions
- Feedback system
- **Access**: Sidebar → "Mock Interview"

### 6. **Project Builder** 🛠️
- Project ideas
- Tech stack suggestions
- Implementation guidance
- **Access**: Sidebar → "Project Builder"

### 7. **Resume Builder** 📝
- Build professional resumes
- Multiple templates
- Auto-fill from profile
- **Access**: Sidebar → "Resume Builder"

---

## 🎨 Technologies Used

- **React** - UI framework
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **Recharts** - Data visualization
- **Lucide React** - Icons
- **PDF.js** - PDF parsing (Resume Analyzer)

---

## 🐛 Troubleshooting

### Problem: `npm: command not found`
**Solution**: Install Node.js from [nodejs.org](https://nodejs.org/)

### Problem: Port 5173 already in use
**Solution**: 
1. Close any other apps using that port
2. Or run: `npm run dev -- --port 3000` (uses port 3000 instead)

### Problem: Module not found errors
**Solution**: 
```cmd
# Delete node_modules and reinstall
rm -rf node_modules
npm install
```

### Problem: Build fails
**Solution**:
```cmd
# Clear cache and rebuild
npm run build
```

### Problem: White screen or errors in browser
**Solution**:
1. Check browser console (F12) for errors
2. Hard refresh: `Ctrl + Shift + R`
3. Clear browser cache

---

## 🔄 Updating the App

If you make changes to the code:
1. The dev server will **auto-reload** (no need to restart)
2. If you add new dependencies, run `npm install` again
3. If you change config files, restart the dev server

---

## 📦 Building for Production

To create a production build:
```cmd
npm run build
```

The built files will be in the `dist/` folder.

To preview the production build:
```cmd
npm run preview
```

---

## 🎯 Common Tasks

### Add a New Feature
1. Create component in `src/components/`
2. Add route in `src/App.jsx`
3. Add to sidebar in `src/components/Layout.jsx`
4. Test with `npm run dev`

### Update Skill Data
1. Edit `src/data/skillDemandData.js`
2. Add new skills with demand data
3. Save and reload

### Update Career Roadmaps
1. Edit `src/data/careerData.js`
2. Add/modify career paths
3. Save and reload

---

## 📝 Important Files

| File | Purpose |
|------|---------|
| `package.json` | Dependencies and scripts |
| `src/App.jsx` | Main app routing |
| `src/LandingPage.jsx` | Home page |
| `src/components/Layout.jsx` | Sidebar navigation |
| `src/data/careerData.js` | Career roadmap data |
| `src/data/skillDemandData.js` | Skill demand dataset |

---

## 💾 Backup Your Work

**Important**: Always keep backups!

To backup:
1. Copy the entire `career-advisor` folder to a safe location
2. Or use Git:
   ```cmd
   git init
   git add .
   git commit -m "Backup"
   ```

---

## 🆘 Need Help?

If you encounter issues:
1. Check the terminal/console for error messages
2. Make sure all dependencies are installed (`npm install`)
3. Try deleting `node_modules` and reinstalling
4. Check that Node.js is installed: `node --version`
5. Check that npm is installed: `npm --version`

---

## 📱 Browser Compatibility

Works best on:
- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Edge
- ✅ Safari

---

## 🎉 You're All Set!

Your Career Advisor app is ready to use. Simply run `npm run dev` and start planning your career! 🚀

---

## 📊 Quick Start Checklist

- [ ] Node.js installed
- [ ] Opened project folder
- [ ] Ran `npm install`
- [ ] Ran `npm run dev`
- [ ] Opened http://localhost:5173
- [ ] App is running! 🎉

---

**Last Updated**: November 26, 2025
**Version**: 1.0.0