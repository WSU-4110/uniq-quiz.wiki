# 1/16 SRS Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: January 16th, 2025
- Members produced functional requirements for the project.
- Members reinforced goal of the project.

# 1/21 SRS Meeting 2
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: January 21st, 2025
- Members produced non-functional requirements for the project.
- Members added issues to Github and assigned them to Sprint 1.

# 1/28 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: January 28th, 2025
- Members discussed progress for Sprint 1.
### Sprint 1 Progress and Todo
- Hayley: Setup back-end decks/cards, interact with front-end, ERD, SRS.
- Keegan: Setup back-end users/groups, ERD, SRS.
- Paul: Setup back-end authentication, interact with front-end, SRS.
- Trevor: Sitemap, front-end setup, SRS.
- Yiduo: Sitemap, front-end setup, SRS.
### Sprint 1 Blockers
- Familiarity with ReactJS framework
- Familiarity with Supabase interactions

# 2/4 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: February 4th, 2025
- Members discussed progress for Sprint 1
### Sprint 1 Progress
- Hayley: Created controller files, configured react router, started decks page. 
- Keegan: Routed files for backend end points, created controller files and exported them into routers to interact with app.js, consolidated to run on server.
- Paul: Created user authentication signup front and back end, configured virtual machine for development environment.
- Trevor: Created and styled home page.
- Yiduo: Created navbar, populated react router.

### Sprint 1 Todo
- Hayley: Finish decks page front-end, add functionality to communicate with back-end.
- Keegan: Add login back-end, user auth endpoints.
- Paul: Add login front-end, debug auth.
- Trevor: Make main page responsive, create pathway for users not logged in.
- Yiduo: Populate and style navbar, make navbar responsive. 

# 2/18 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: February 18th, 2025
- Members discussed progress for Sprint 2
### Sprint 2 Progress
- Hayley: Implemented site mockup redesigns, standardized CSS, started planning game flow
- Keegan: Fixed database to include auth, update signup to interact with user back-end
- Paul: Redesigned site mockups, started planning game flow
- Yiduo: Start progress on groups page
- Trevor: Start progress on profiles page

### Sprint 2 Todo
- Hayley: Complete CSS standardization, setup routing to address signup bug and check cookies, finish planning game flow, start game host functionality
- Keegan: Set up websocket connectivity, redesign database to account for live gameplay, start learning front-end
- Paul: Finish planning game flow, start game player functionality
- Yiduo: Continue progress on groups page
- Trevor: Continue progress on profiles page

# 2/25 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: February 25th, 2025
- Members discussed progress for Sprint 2
### Sprint 2 Progress
- Hayley: Debugged auth router, created auth provider, created React front-end lobby, and connected users to lobby with websockets
- Keegan: Create websocket back-end, created HTML front-end lobby template, connected users to lobby with websockets, updated routes, updated database to accommodate game information
- Paul: Created player client, created state machine for gameplay and debugged state swapping, created user interface for questions, created information bar to display join code and player information
- Trevor: Created profile page main layout, created section to display stats, formatted decks for smaller inset
- Yiduo: Create groups page template, started CRUD operations, implemented CSS stylings

### Sprint 2 Todo
- Hayley: Refine and debug React front-end lobby, restructure and globalize websocket architecture, pass websocket information to game lobby and configure data sharing in live game
- Keegan: Configure data sharing in live game, continue connecting websocket and game data to back-end, edit groups database to display new data
- Paul: Configure data sharing in live game, connect gameplay front-end to lobby and websocket front-end, continue creating pages for live gameplay
- Trevor: Add back-end requests to profile page, format inset for profile and groups
- Yiduo: Complete back-end requests to groups page, create interface for viewing groups page items


# 3/18 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: March 18th, 2025
- Members discussed progress for Sprint 3
### Sprint 3 Progress
- Hayley: Continued websocket connections to send data between host, join, and websocket manager. Debugged existing websocket connections. Integrated with new code. Handled auth bug with frequent signouts. Overhauled state machine. End game saves data.
- Keegan: Designed and created database relations to support liked decks and group decks. Updated routes and controllers to include these.
- Paul: Continued gameplay debugging and design. Handled bugs with game flow, visual bugs, and design. Debugged dev server deploy script. Implemented timer and shuffle toggle for host game customization. Added shuffle algorithm. Created objects for managing game state and accuracy.
- Trevor: Continued work on profile page main layout. Started redesign of settings to allow changes to profiles.
- Yiduo: 

### Sprint 3 Todo
- Hayley: Refactor use case for host game. Sync player and host game pages. Convert fetch requests to axios. Redesign CSS for both. Start on groups.
- Keegan: Continue back-end and database relations. Start implementing front-end liked decks if time permits.
- Paul: Standardize environmental variables to swap between localhost and dev server. Continue debugging gameflow.
- Trevor: Add profile page routing, so that you can view the profile of other users.
- Yiduo: Manage minor bug fixes.

# 3/25 Scrum Meeting
Attendees: Keegan, Paul, Trevor, Yiduo\
Date: March 25th, 2025
- Members discussed progress for Sprint 3
### Sprint 3 Progress
- Hayley: Out for health reasons.
- Keegan: Added functionality to buttons on Decks page, updated database and API calls
- Paul: Continued gameplay debugging and design. Handled bugs with game flow, visual bugs, and design. Debugged dev server deploy script. Further work on Host end of gameplay.
- Trevor: Redesigned buttons in UserSettings as well as fixed a bug relating to being unable to see stats.
- Yiduo: Managed minor bug fixes

### Sprint 3 Todo
- Hayley: Refactor use case for host game. Sync player and host game pages. Convert fetch requests to axios. Redesign CSS for both. Start on groups.
- Keegan: Continue back-end and database relations. Finish Decks front-end functionality, add ability to like other players' decks.
- Paul: Standardize environmental variables to swap between localhost and dev server. Continue debugging gameflow.
- Trevor: Add profile page routing, so that you can view the profile of other users.
- Yiduo: Manage minor bug fixes.

# 4/1 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: April 1st, 2025
- Members discussed progress for Sprint 3
### Sprint 3 Progress
- Hayley: Created group viewer page that can browse and manage group membership and display other groups. Created individual group viewer that displays information about the group, like leaderboard, roster, and group decks. Configured env variables for api calls.
- Keegan: Added functionality to decks page to filter by user, liked, and all decks. 
- Paul: Overhauled and debugged gameplay mechanics. Game initialization changed to call back-end and send relevant information to front-end. Scoring debugged to mostly work. Leaderboard now reliably saves data and accurately displays after all rounds. Refactored websocket functionality to support these changes. Standardized back-end requests to use axios.
- Trevor: Created profile customizer that can toggle profile as public or private. 
- Yiduo: 

### Sprint 3 Todo
- Hayley: Finish group pages: display group information, check for group membership when browsing groups. Add ability to view other profiles and link to profiles when users appear. Customize CSS for host and join pages.
- Keegan: Implement filtering in decks, add like button to decks, fix back button glitch on decks.
- Paul: Fix visual bug on leaderboard. Finish fixing up host game and implement those changes to player game.
- Trevor: Add ability to change username. Add profile pictures. Add ability to view other profiles.
- Yiduo: Manage minor bug fixes.

# 4/8 Scrum Meeting
Attendees: Hayley, Keegan, Paul, Trevor, Yiduo\
Date: April 8st, 2025
- Members discussed progress for Sprint 3
### Sprint 3 Progress
- Hayley: Finished group pages. Started test configuration and research
- Keegan: Added filter button to decks and back-end routes to match
- Paul: Game is mostly functional now. Extensive debugging: leaderboard, player and host sync
- Trevor: Started debugging ability to change usernames
- Yiduo: QOL

### Sprint 3 Todo
- Hayley: Setup unit tests, create profile viewer, fix host and join css, bonus bug fixes
- Keegan: Fix signup glitch, add like button to decks
- Paul: Finalize bug fixes on gameplay: scoring, visual, stress test, fix host and join css, error page for game, proper loading screen with timeout for users who can't connect
- Trevor: Finish adding ability to change usernames
- Yiduo: Fix click button instead of text, fix signup debug messages