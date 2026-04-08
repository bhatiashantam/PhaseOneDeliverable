# OTT App: Watchlist Feature

It should have 3 tabs: **All**, **Movies**, and **Series**.

## 1. Feature Breakdown

- **Task 1:** Setup Tab Navigation
- **Task 2:** Add/Remove from watchlist functionality and separate service logic in a custom hook.
- **Task 3:** Create a filter component – there should be 3 filters in a row/tab design (All, Movies, Series) which will filter watchlist data.
- **Task 4:** Create a reusable watchlist content item component which contains watchlist item image and below image watchlist item information. On click of card it should redirect to details page.
- **Task 5:** Create a `FlatList` which will display the watchlist items **2 in a row**.
- **Task 6:** Handle empty states on initial rendering and on tabs switch.

## 2. Two Full Prompts

### Prompt 1: Add/Remove Watchlist Feature

**Context:**  
Act as a React Native developer and create OTT app. Use TypeScript files, functional components, custom hooks, Axios for API call, and Zustand for global State Management. Add/Remove logic should be in a custom hook, not at the component level.

**Decomposition:**
- Define proper types
- Create proper Zustand store
- Persist data with AsyncStorage

**Instructions:**
1. Create proper necessary folder structure.
2. Filter type should be there: `ALL`, `MOVIES`, `SERIES`.
3. Use proper `async/await` and proper API error handling, and display a message to users if API fails (e.g., “Please try again later”).

### Prompt 2: Reusable Watchlist Item Component

**Context:**  
You need to build a watchlist screen in which items will be reusable across different components.

**Decomposition:**
- Use `FlatList` for display of items.
- The items should be reusable and in different components, and should not have any data logic; they should have only UI logic.

**Instructions:**
- Filter that `FlatList` based on the tabs used.
- Use functional components.
- There should be two items in a row, and UI should be proper.

## 3. Planning

**Questions agent should ask:**
- API endpoint URL for adding and removing watchlist?
- Empty list message and refresh functionality?
- Should it be a long list, or is pagination needed?

**Files to reference:**
- `src/components/WatchListItemCard.jsx`
- `src/components/FilterTabs.js`
- `src/routes/AppRoutes.jsx`

**Steps in Plan Mode:**
- Use Zustand for global state management (not Redux).
- Use `FlatList` for content rendering (not `ScrollView`).
- Handle empty state with a message like “No items found”.
- There should also be a “Back to Home” button if no content is there.

## 4. `.cursor/rules`

1. **Use TypeScript for all the files and avoid JS files.**  
   *Reason:* This rule will create all TypeScript files and avoid creating JavaScript files.

2. **All the logic like API calls and other logic should be in a custom hook, not in the same component file.**  
   *Reason:* This will separate the API logic and service layer logic from the main component, and it will not mix data logic layer code in the component.

3. **Create different files for styles and do not include styling code in component files; avoid inline styling.**  
   *Reason:* Component code will be small, and there will be a separate file for the styling logic, making the code look cleaner.

## 5. AI Failure Anticipation

### Failure 1
May not include proper loaders while rendering `FlatList` and while switching the tabs and applying filters.

- **How to catch it in review:** Review code to see if on switching tabs there is implementation of loaders or not.
- **Follow-up prompt:** Include loaders while switching the tabs and while rendering the initial list. If there is no data, show the empty text that “No data found”.

### Failure 2
It may not handle very fast taps on “Add to watchlist” or “Remove from watchlist” multiple times very fast.

- **How to catch it in review:** Apply changes and tap very quickly multiple times on “Add to watchlist”.
- **Follow-up prompt:** Until one operation is completed (adding or removing), disable the button.

## 6. One Thing I Learned

- Try to provide correct input as much as possible for the best output.
- Apply all the proper rules for best filtered results so that you don’t have to follow up much on basic things.
- For complex features, rather than directly building, plan first and edit the Cursor plan document based on your requirements.