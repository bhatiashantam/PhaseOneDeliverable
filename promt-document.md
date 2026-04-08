OTT App: "Watchlist Feature"

It should have 3 tabs- All,Movies and Series

1. Feature Breakdown

   Task 1- Setup Tab Navigation
   Task 2- Add/Remove from watchlist functionality and separate service logic in a custom hook.
   Task 3- Create a filter component- There should be 3 filters in a row/tab design-
   All, Movies, series which will filter watchlist data
   Task 4- Create a reusable watchlist content item component which contains watchlist item image
   and below image watchlist item information and on click of card it should redirect to details page
   Task 5- Create a flatlist which will display the watchlist items 2 in a row
   Task 6- Handle empty states on initial rendering and on tabs switch.

2. Two Full Prompts

Prompt 1: Add/Remove Watchlist Feature

Context: Act as a React Native developer and create OTT app.
Use TypeScript files, functional components, custom hooks, Axios for api call, and Zustand for global State Management. Add/Remove logic should be in a custom hook, not in the component level.

Decomposition:
Define proper types
Create proper zustand store 
Persist data with asyncstorage

Instructions

1 Create proper necessary folder structure
2 filter type should be there ALL,MOVIES, SERIES
3 Use proper async/await and proper api error handling and display message to users if api fails like please try again later and all.

Prompt 2: Reusable Watchlist Item Component

Context: you need to build a watch list screen in which items will be reusable and in different components.

Decomposition:
Use flatlist for display of items.
The items should be reusable and in different components, and should not have any data logic; it should have only UI logic.

Instructions:
Filter that flat list based on the tabs used.
Use functional components.
There should be two items in a row, and UI should be proper.

3. Planning

Questions agent should ask-

Api end point url for adding and removing watchlist?
Empty list message and refresh functionality?
It should be a long list or pagination is needed?

Files to reference:

src/components/WatchListItemCard.jsx
src/components/FilterTabs.js
src/routes/AppRoutes.jsx

Steps in Plan Mode:

Use Zustand for global state management not redux.
Use flatlist for content rendering not scrollview.
Handle empty state with a message like "No items Found".
There should also be back to home button if no content is there.

4. .cursor/rules

   1- Use typescript for all the files and avoid js files

   Reason- With this rule it will create all typescript files and avoid creating javascript files

   2- All the logic like API calls and other logic should be in a custom hook, not in the same component file.
   Reason- This will separate the API logic and service layer logic from the main component, and it will not mix data logic layer code in the component.

   3- Create different files for styles and do not include styling code in component files and avoid inline styling

   Reason- Compcomponent code will be small, and there will be a separate file for the styling logic, and it will make the code look cleaner.

5. AI Failure Anticipation

    Failure 1: may not include proper loaders while rendering flat list and on while switching the tabs and applying filters.

    How to catch it in review: Review code if on switching tabs there is implementation of loaders or not 

    Follow-up prompt: include loaders while switching the tabs and while rendering the initial list, and if there is no data, show the empty text that there is no data found.

    Failure 2: It it may not handle very fast taps on "Add to watchlist" or "Remove to watchlist" multiple times very fast.

    How to catch it in review: Apply Changes and tap fastly multiple times on add to watchlist

    Follow-up prompt: until and unless one operation is completed, like adding to watchlist or removing from watchlist, disable the button tab.

6. One Thing I Learned

Try to provide correct input as much as possible for best output. 

Apply all the proper rules for best filtered results so that you don't have to follow much for basic things.

For complex feature rather then directly building , plan first and edit cursor plan document based on your requirements.

