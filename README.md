# Pokémon Pokédex - Learning Project

Hey! You're going to build a Pokémon browsing app to learn React.

## 🎯 What You'll Build

A web app that displays Pokémon with:
- Grid of Pokémon cards (image, name, number)
- Search by name and filter by type
- Detailed view modal with stats
- Favorites system that saves your picks

**Live API:** https://pokeapi.co/ (free, no signup needed)

---

## 🛠️ Tech Stack

- **React** (Create React App)
- **CSS** (vanilla CSS, no frameworks)
- **Git & GitHub** (version control)
- **Deployment** (Netlify or Vercel)

---

## 📚 Learning Resources

**Check these out:**

### React:
- Official Tutorial: https://react.dev/learn
- Interactive Course: https://react.dev/learn/tutorial-tic-tac-toe

### JavaScript Essentials:
- Async/Await: https://javascript.info/async-await
- Fetch API: https://javascript.info/fetch
- Array Methods: https://javascript.info/array-methods

### CSS:
- Grid Layout: https://css-tricks.com/snippets/css/complete-guide-grid/
- Flexbox: https://css-tricks.com/snippets/css/a-guide-to-flexbox/

### API:
- PokéAPI Docs: https://pokeapi.co/docs/v2

### Git:
- Git Basics: https://www.atlassian.com/git/tutorials/what-is-version-control
- GitHub Flow: https://docs.github.com/en/get-started/quickstart/github-flow

---

## ⚙️ Setup

### 1. Install Tools

- **Node.js**: https://nodejs.org/ (LTS version)
- **Git**: https://git-scm.com/
- **VS Code**: https://code.visualstudio.com/

**VS Code Extensions (install these):**
- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint

### 2. Create Project
```bash
npx create-react-app pokemon-app
cd pokemon-app
npm start
```

### 3. Setup Git
```bash
# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Create GitHub repository
# Then connect it:
git remote add origin [your-repo-url]
git branch -M main
git push -u origin main
```

---

## 📁 Project Structure
```
src/
├── components/
│   ├── pokemon/
│   │   ├── pokemon-card.jsx
│   │   ├── pokemon-card.css
│   │   ├── pokemon-list.jsx
│   │   └── pokemon-list.css
│   └── ui/
│       ├── loading-spinner.jsx
│       └── loading-spinner.css
├── services/
│   └── pokemon-api.js
├── hooks/
│   └── use-favorites.js
├── utils/
│   └── constants.js
├── App.jsx
├── App.css
└── index.js
```

---

## 🎓 Phases

Work through these in order. Each phase builds on the previous one.

### Phase 1: Display Pokémon Grid
**Branch:** `feature/phase-1-pokemon-list`

**What to build:**

1. **API Service** (`pokemon-api.js`)
   - Fetch 20 Pokémon from: `https://pokeapi.co/api/v2/pokemon?limit=20`
   - Fetch each Pokémon's details from their URLs

2. **Pokemon Card** (`pokemon-card.jsx`)
   - Display image, name, number
   - Style as a card with hover effect

3. **Pokemon List** (`pokemon-list.jsx`)
   - Use `useState` for Pokémon array
   - Use `useEffect` to fetch on mount
   - Show loading state while fetching
   - Display cards in CSS Grid (responsive: 1 col mobile, 3-4 cols desktop)

**What you'll learn:** `useState`, `useEffect`, `fetch`, CSS Grid, `array.map()`

**Done when:** ✅ Shows 20 Pokémon in responsive grid with loading state

---

### Phase 2: Search & Filter
**Branch:** `feature/phase-2-search-filter`

**What to build:**

1. **Search Component** (`pokemon-search.jsx`)
   - Text input for name search
   - Type filter buttons (fire, water, grass, electric, etc.)
   - Pass filter callbacks to parent

2. **Update Pokemon List**
   - Add `searchTerm` and `selectedType` state
   - Filter Pokémon array based on both
   - Show "No results found" when empty

**What you'll learn:** Controlled inputs, event handlers, `array.filter()`, lifting state

**Done when:** ✅ Search and type filter work independently and together

---

### Phase 3: Detail Modal
**Branch:** `feature/phase-3-detail-modal`

**What to build:**

1. **Pokemon Detail** (`pokemon-detail.jsx`)
   - Modal overlay (dark background)
   - Show: large image, types (colored badges), stats with progress bars, abilities, height, weight
   - Close with: X button, clicking outside, or Escape key

2. **Update Pokemon Cards**
   - Add `onClick` to open modal
   - Pass selected Pokémon to parent component

**What you'll learn:** Modal patterns, event listeners, CSS fixed positioning, z-index

**Done when:** ✅ Click card opens modal with all details, can close multiple ways

---

### Phase 4: Favorites
**Branch:** `feature/phase-4-favorites`

**What to build:**

1. **Custom Hook** (`use-favorites.js`)
   - Manage favorites array in state
   - `toggleFavorite()` and `isFavorite()` functions
   - Save to and load from localStorage

2. **Favorite Button** (`favorite-button.jsx`)
   - Heart icon (filled when favorited, outline when not)
   - Click to toggle favorite status

3. **Update App**
   - Add "All Pokémon" / "Favorites" view toggle
   - Filter displayed list based on current view
   - Show count of favorites

**What you'll learn:** Custom hooks, localStorage, `useEffect` cleanup

**Done when:** ✅ Can favorite Pokémon, favorites persist after page refresh, can view only favorites

---

### Phase 5: Polish & Final Touches
**Branch:** `feature/phase-5-polish`

**What to add:**
- Loading spinner component (animated CSS)
- Error handling and error messages
- "Load More" button to fetch next 20 Pokémon
- Dark mode toggle (using CSS variables + localStorage)
- Accessibility improvements (ARIA labels, keyboard navigation)

**What you'll learn:** Performance optimization, accessibility, CSS variables, user preferences

**Done when:** ✅ Feels professional, handles errors gracefully, accessible, dark mode works

---

## 🔄 Git Workflow

**For Every Phase:**
```bash
# 1. Create feature branch
git checkout -b feature/phase-X-description

# 2. Work on the feature, commit often
git add .
git commit -m "Add pokemon card component"

# 3. Push to GitHub
git push origin feature/phase-X-description

# 4. Create Pull Request on GitHub
# Title format: "Phase X: Description"
# Include: screenshots, what you learned, any questions

# 5. Wait for my review, make any requested changes

# 6. After I approve, merge and start next phase
git checkout main
git pull origin main
```

**Commit Message Examples:**
- ✅ `Add pokemon card component with hover effect`
- ✅ `Implement search functionality`
- ✅ `Fix loading spinner positioning`
- ❌ `updates`
- ❌ `stuff`

**Important Rules:**
- ❌ **Never commit directly to `main` branch**
- ✅ Each phase = one Pull Request for me to review
- ✅ Commit early and often (small changes)
- ✅ Test before pushing

---

## 📝 Naming Conventions

**Files:**
- Components: `pokemon-card.jsx`
- Styles: `pokemon-card.css`
- Utilities: `pokemon-api.js`

**In Code:**
- Components: `PokemonCard`
- Functions: `fetchPokemonList`
- Constants: `API_BASE_URL`
- Variables: `pokemonData`
- CSS classes: `.pokemon-card`

**Example:**
- File: `pokemon-card.jsx` → Component: `const PokemonCard = () => {}`

---

## ✅ Checklist Before Each Pull Request

- [ ] Feature works as described
- [ ] No console errors
- [ ] Works on mobile, tablet, and desktop (test in Chrome DevTools)
- [ ] Code is formatted (Prettier auto-formats on save)
- [ ] Follows naming conventions
- [ ] Each component has its own CSS file
- [ ] Tested in Chrome browser

---

## 🐛 When Things Break

**Common issues and fixes:**

| Problem | Solution |
|---------|----------|
| API not working | Check Network tab in DevTools, verify URL is correct |
| Component not updating | Check state is being set correctly, use React DevTools |
| Styles not showing | Make sure CSS file is imported, check class names match |
| Git push rejected | Run `git pull origin main` first, then try again |
| App won't start | Delete `node_modules` and `package-lock.json`, run `npm install` |

**Debugging steps:**
1. Read the error message carefully
2. Check browser console (F12)
3. Use `console.log()` to see what values you're getting
4. Use React DevTools to check component state
5. Google the exact error message
6. Ask me with the specific error

---

## 🚀 Deployment

**After you finish all phases:**
```bash
# Build production version
npm run build

# Deploy to Netlify
# 1. Go to netlify.com/drop
# 2. Drag your 'build' folder
# OR
# 1. Go to netlify.com
# 2. Connect your GitHub repo
```

**Vercel is also easy:**
- Go to vercel.com
- Connect your GitHub repo
- It auto-deploys when you push to main

---

## 📖 When You Need Help

**Look these up based on what you're working on:**

- **React Hooks:** https://react.dev/reference/react
- **CSS Layouts:** https://web.dev/learn/css/
- **JavaScript:** https://javascript.info/
- **Git Commands:** https://education.github.com/git-cheat-sheet-education.pdf
- **Debugging React:** https://react.dev/learn/react-developer-tools

**Practice games (actually fun):**
- Flexbox Froggy: https://flexboxfroggy.com/
- Grid Garden: https://cssgridgarden.com/

---

## 💡 Tips

- Don't skip reading the documentation when you're stuck
- Google your error messages - someone else had the same problem
- Use React DevTools browser extension to see component state
- Make small commits - easier to find bugs
- Test on mobile view using Chrome DevTools
- Take breaks when frustrated - fresh eyes help
- Focus on understanding why something works, not just making it work

---

## 🎯 After You're Done

**Make it portfolio-ready:**
1. Write a good README with:
   - What the project does
   - Technologies used
   - Screenshots or GIF demo
   - Link to live site
2. Deploy it live
3. Clean up any leftover console.logs
4. Add it to your portfolio

**What's next:**
- Add TypeScript to this project
- Learn Next.js (React framework)
- Build a backend with Node.js
- Try building something with a different API

---

## ❓ Questions?

- Read the docs first (links above)
- Google the specific error/problem
- Check React DevTools
- Create a GitHub issue on your repo
- Message me with specifics (error message, what you tried)
