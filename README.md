# Survey Says
## Full-Website Application | authored on December 29th, 2026 🐠

### Overview
This website ecosystem offers users' accounts in asking / answering survey questions for games, contributing to demographic APIs, & feeding fish.

Although the site has been manually deployed on an AWS EC2 Virtual Machine during the Fall 2026 semester, I (Jacob Groneman) converted it to a standalone application utilizing ChatGPT's Codex; converting PostGreSQL & API dependencies into internal services as a means of showcasing the website on a local machine without needing to visit a live instance.

This "Survey Says" website was proudly developed with both manual & AI-assisted programming workflows for education & skill-building. The project was developed with ASP.NET Core & features full website development workflows, including Model-View-Controller structuring, User Authentication & Authorization with per-page User Role restrictions, Controller & API endpoints, Database calling & Migrations-based version control, JavaScript functionality, & 3rd-party services (such as Groq) to name fish & categorize survey responses within the app.

The Aquarium portion of the website was fully implemented utilizing Artificial Intelligence. We purposely designed this feature to fully integrate with the site's other features such as survey questions, where answering a question rewards users with fish & food. Like other site data, the Aquarium's data is stored inside the website's database. Further details regarding the Aquarium are outlined below under the Aquarium section in this README.

The default website has pre-made user accounts & seeded data to demonstrate functionality. Please read the Logins & Accounts section of this README below to access them.

A user's Aquarium takes a little bit to load the first time it's visited. Please be patient while it initializes.

### Install and launch
IMPORTANT: If you want to inspect the development source code, download the [Source Code](https://github.com/JacobGroneman/Survey_Says/releases/download/v1.0/SurveySaysSourceProject.zip) under "Releases" on Github.com and extract the .zip. Building the source code (i.e. with an IDE) will not work, as an external Database & API Credentials are required for functionality. Please download the build editions under "Releases" on Github.com to see the working application.

#### Built Editions
1. Locate & download the .zip for your computer under "Releases" on Github.com and extract the whole .zip:
   - [Apple Silicon Mac](https://github.com/JacobGroneman/Survey_Says/releases/download/v1.0/SurveySays-macos-arm64.zip)
   - [Intel Mac](https://github.com/JacobGroneman/Survey_Says/releases/download/v1.0/SurveySays-macos-x64.zip)
   - [Windows x64](https://github.com/JacobGroneman/Survey_Says/releases/download/v1.0/SurveySays-windows-x64.zip)
2. In the extracted folder, double-click the `SurveySays` Unix Executable File on Mac or `SurveySays.exe` on Windows.

3. Wait for the browser to open `http://localhost:5001`. Leave the launcher window open while you use the site; closing it stops the app.

If you are having issues running it on Mac, please allow the executable to run in Privacy & Security inside the Settings app. There is no naughty code inside this application!

For the Windows version, please wait patiently after clicking the .exe! It's downloading the PostgreSQL database dependencies in the application's folder; the local server will boot & the app's window will appear shortly after.

Important Information:

You do not need to install .NET, PostgreSQL, or Docker, and you do not need to configure Groq. The first launch needs internet to download the app-managed PostgreSQL runtime. Groq features also need internet. The database stays on this computer in the user's local application data folder, so app updates do not remove it.

The package contains the Groq API key and Google OAuth credentials. Keep the ZIP private. Google sign-in also requires `http://localhost:5001/signin-google` to be registered as an authorized callback; email and password sign-in work without that callback. Please don't abuse my API keys.

#### Logins & Accounts

The seeded administrator account is `admin@surveysays.org` with password `xyzzy123`.

The seeded User accounts are 1 - 50 & all have this format: uxxxxxxx@gcloud.utah.edu.
ex: (u0000001@gcloud.utah.edu for user 1). All passwords are `xyzzy123`.

Accounts can be created & deleted as needed.

### Development Note
2 developers programmed this application in 1 fall semester using modern website development workflows.

Thank you for checking out the application.

## Project documentation

## Authors

* Siesia Makaafi; Github username: (siesiam); Website Domain: siesiaam.org
* Jacob Thomas Groneman, A.S.; Github username: (u1065079); Website Domain: JacobGroneman.software

## Project Description

Survey Says is a web application that provides users with survey-related functionality and educational content about web development. The application includes a navigation bar, images, formatted page content, user authentication, a demographic form, privacy information, multiple encyclopedia-style pages covering topics related to web development and the application, and an Aquarium game that rewards users with collectible fish for answering survey questions.

The application includes several pages with different content and system features, as well as different levels of access for administrators and users.

## Building & Running (from source; won't work without keys)

1. Run a terminal or bash inside the directory containing `SurveySays.sln`.

2. Build the project with:

```bash
   dotnet build SurveySays
```

3. Run the project with:

```bash
   dotnet run --project SurveySays
```

4. When database models have changed, apply any pending migrations using:

```bash
   dotnet ef database update --project SurveySays
```

   Alternatively, the application applies pending migrations during startup using `Database.MigrateAsync()`.

## System Features

* **Home Page:** A page that describes Survey Says, its intended users, and capabilities of the application.
* **About Page:** A page that describes the team, team members, and purpose of the application.
* **Browser Request and HTML Response - Encyclopedia:** An encyclopedia page that demonstrates the HTML request and response cycle with a diagram and descriptions of each step.
* **Development to Deployment - Encyclopedia:** An encyclopedia-style page explaining the process of developing an application and deploying it to a production environment.
* **Form Process - Encyclopedia:** An encyclopedia-style page explaining how forms work, including the process of collecting and submitting user information.
* **Web Request - Encyclopedia:** An encyclopedia-style page explaining how web requests work between a client and a server.
* **Authentication and Authorization - Encyclopedia:** An encyclopedia-style page explaining authentication, authorization, and how ASP.NET Core Identity is used in the application.
* **Spin and Spell Style Only - Encyclopedia:** An encyclopedia-style page that shows the Spin and Spell word-game markup with visual styling only. Colors, cards, and letter feedback follow the site theme, and the page does not apply a custom Flexbox or Grid layout.
* **Spin and Spell Style - Encyclopedia:** An encyclopedia-style page that uses the same Spin and Spell markup with a responsive layout built from Flexbox, CSS Grid, and breakpoints. The layout adjusts as the screen size changes, and the styling follows the site's light and dark theme.
* **CSS/Layout - Encyclopedia:** An encyclopedia-style page explaining CSS, responsive layout, `id` and `class` attributes, light and dark mode, Bootstrap and custom CSS, and accessibility considerations such as keyboard use and not relying on color alone.
* **Database Migrations - Encyclopedia:** An encyclopedia-style page explaining Entity Framework Core database migrations, why migrations are necessary, how they keep database schemas synchronized with application models, and commonly used migration commands. The page also discusses generated migration files, the model snapshot, applying and reverting migrations, and safe database migration practices. Examples demonstrate how migrations are used in the Survey Says project.
* **DOM and JavaScript - Encyclopedia:** An encyclopedia-style page explaining the Document Object Model (DOM) and how JavaScript interacts with HTML elements. Topics include selecting elements with `querySelector` and `querySelectorAll`, responding to events with event listeners, modifying elements using `textContent`, `hidden`, and `classList`, creating and removing elements, and sorting and filtering page content.
* **Creating an API Server - Encyclopedia:** An encyclopedia-style page explaining how to create API endpoints in ASP.NET Core. Topics include API controllers, routing, HTTP GET requests, JSON responses, asynchronous database operations, authorization, and returning structured data instead of HTML. Examples demonstrate how an ASP.NET Core API provides aggregate data to client-side applications.
* **JavaScript and Chart.js - Encyclopedia:** An encyclopedia-style page explaining how JavaScript can dynamically update a webpage without requiring the server to resend the HTML. Topics include the Fetch API, asynchronous JavaScript using `async` and `await`, requesting JSON data from an API, and using Chart.js to create and update interactive charts. Examples demonstrate how client-side JavaScript retrieves server data and updates page content without a full page reload.
* **Light and Dark Mode:** The site follows the operating system's color scheme. A script in the shared layout sets Bootstrap's `data-bs-theme` to light or dark from `prefers-color-scheme` and updates it when that preference changes. The Demographics edit page and the Spin and Spell pages include styles that remain readable in both modes.
* **Demographic Form:** A form that allows authorized users to provide and manage their demographic information. The edit page uses custom CSS in `Views/Demographics/Edit.cshtml.css` to style the form, including the following changes:
    * a. Add a fixed, low-contrast gradient background behind the editor, with a darker treatment in dark mode.
    * b. Give the header a primary-color left accent and a translucent, blurred themed surface.
    * c. Style each section legend as a small, uppercase, letter-spaced label.
    * d. Make section cards translucent, rounded, and theme-aware, with a primary-color left accent and a light glass blur.
    * e. Add a small lift and a deeper shadow when a card is hovered.
    * f. Make inputs and selects taller for easier scanning and clicking.
    * g. Use translucent light and dark input surfaces that match the page theme.
    * h. Add consistent spacing beneath form labels.
    * i. Add a primary-color focus ring on inputs and selects.
    * j. Keep radio choices in a wrapping row and tint them with the primary color.
    * k. Style the submit button with a translucent primary fill and a small lift on hover.
* **Question Functionality:** A feature that allows users to ask questions and view their questions, including their status and created and updated times.
* **Response Functionality:** Authenticated users can submit free-form responses to approved survey questions. Users are shown questions they have not yet answered and can submit one response per question. Submitted responses are associated with the corresponding question and user.
* **Response and Category Database Structure:** The application uses three related database tables to store survey responses and their categorization:
    * `Response`: Stores the original user-submitted answers, the associated question and user, and the creation date.
    * `CanonicalCategory`: Stores standardized category names associated with individual questions.
    * `ResponseCategoryAssignment`: Connects individual responses to their approved canonical categories.
* **AI Response Categorization:** The application integrates with the Groq AI API to analyze submitted survey responses, identify similar answers, and organize them into standardized categories. Existing categories and uncategorized responses are provided to the AI to help generate consistent categorization recommendations.
* **AI Categorization Approval:** Administrators can review AI-generated categorization recommendations before they are saved to the database. The approval process displays proposed categories and the responses assigned to them, distinguishes existing categories from newly proposed categories, and allows administrators to approve or reject the recommendations.
* **AI Categorization Caching:** AI-generated categorization recommendations are temporarily stored in server-side memory using `IMemoryCache`. This allows administrators to review proposed changes before they are saved to the database.

### Ordering Game Functionality

* **Ordering Game:** The application includes an interactive game that asks users to rank five categories associated with an approved survey question. Categories are determined using the number of responses assigned to each canonical category for the selected question.
* **Ordering Game Database Structure:** The application uses an `OrderingGameAttempt` table to store completed game attempts. Each record includes:
    * `Id`: The unique identifier for the attempt.
    * `PlayerId`: The ID of the user who completed the game.
    * `QuestionId`: The ID of the survey question associated with the game.
    * `OrderedCategoryIds`: An integer array containing the five category IDs in the order submitted by the user.
    * `CorrectCategoryIds`: An integer array containing the correct category ranking when the game was completed. This preserves the correct answer as a historical snapshot.
    * `Score`: The number of category positions the user ranked correctly.
    * `CompletedAtUtc`: The UTC date and time when the attempt was completed.

    The attempt table references the existing Identity users, survey questions, and canonical categories rather than duplicating their names or descriptions. A unique database index on `PlayerId` and `QuestionId` prevents a user from completing the same question's game more than once.

* **Student Ordering Game - Index:** Authenticated users can access the active Ordering Game. If a user has not completed the game for the active question, the game board is displayed. If the user has already completed it, their completed result is displayed instead. If there is no active game, an unavailable message is shown.
* **Ordering Game Submission:** Users submit their selected category order through the Submit endpoint. The server validates the submitted category IDs, calculates the score against the correct category ranking, and saves the completed attempt to the database. Users cannot submit multiple attempts for the same question.
* **Ordering Game Results:** After completing the game, users can view their submitted ordering and results.
* **Ordering Game Leaderboard:** A leaderboard displays users ranked by their cumulative Ordering Game scores. This allows users to compare their performance with other participants.
* **Ordering Game Admin Dashboard:** Administrators have access to an Ordering Game management panel. The panel displays available approved questions that have not already been used for a game and allows administrators to select a question for review.
* **Ordering Game Question Filtering:** The administrator panel includes a filter textbox that dynamically filters the available question options as the administrator types. Questions that do not match the filter are removed from the displayed options. If no questions match, JavaScript creates and appends a disabled option stating "No approved questions match your filter." When matching questions become available again, the dummy option is removed.
* **Ordering Game Question Review:** Administrators can select a question and use the review functionality to display information about the question before making it active. The question review section allows the administrator to confirm the selected question and activate it for the next game round.
* **Ordering Game Activation and Management:** Administrators can make a reviewed question active. The active game panel displays the current question and game statistics, including the number of users who have played and their scores. Administrators can also inactivate the current question.
* **Admin User Table Sorting:** The administrator dashboard includes JavaScript sorting functionality for the table displaying users. The implementation uses `querySelectorAll`, `Array.from`, click event listeners, `sort`, `Number`, and `append` to retrieve, compare, sort, and reorder table rows.

### Demographic Insights

* **Demographic Insights Page:** An administrator-only page that allows administrators to explore anonymous aggregate survey results across demographic groups. The page provides demographic information and categorized survey-answer distributions through interactive charts.
* **Demographic API Controller:** The application uses a separate ASP.NET Core API controller to provide aggregate JSON data to the Demographic Insights page. The controller uses the versioned route `/api/v1/demographic-explorer` and requires administrator authorization.
* **Protected Aggregate Data:** The API returns chart-ready aggregate information, including demographic group names, user counts, percentages, and categorized survey-answer counts. Individual student records, names, user identifiers, and individual survey answers are not returned.
* **Demographic Grouping:** Demographic information is grouped by demographic values to calculate the number of distinct users in each group. Missing demographic values can be represented as "Not specified."
* **Privacy Protection:** The API uses a minimum group size of five users to protect student privacy. Demographic groups that do not meet the minimum group size are suppressed rather than exposed through the aggregate results.
* **Survey Answer Aggregation:** Administrators can explore categorized responses associated with approved survey questions. The API groups responses by their canonical categories and calculates aggregate counts and percentages for the chart visualizations.
* **Uncategorized Responses:** Responses that do not have an approved canonical category can be represented as "Other answers" so that uncategorized responses can also be included in the aggregate results.
* **API Authorization:** The Demographic Insights API requires administrator authorization, preventing unauthorized users from accessing the aggregate demographic and survey data.
* **Chart.js Visualizations:** The Demographic Insights page uses Chart.js to display demographic distributions and categorized survey-answer results. Charts provide labels, counts, percentages, legends, and tooltips to help administrators interpret the results.
* **Client-Side Data Fetching:** JavaScript retrieves aggregate JSON data from the API using the Fetch API, `async`, and `await`. Data can be requested as the administrator changes selections, allowing the charts and page content to update without reloading the entire webpage.
* **Client-Side Chart Updates:** JavaScript manages chart instances and updates their displayed information when new API data is received. This allows the browser to handle chart rendering and updates rather than requiring the server to resend the entire HTML page.
* **Demographic Insights Privacy:** The feature is designed to provide information about survey trends and demographic distributions without exposing individual student information.

### Aquarium

* **Aquarium Page:** A page for logged-in users in the User role where every approved survey question they answer becomes a collectible fish in their own tank. The tank is created automatically the first time a user opens the page. Administrators do not have a tank and cannot open the user aquarium page.
* **Earning Fish:** When a user submits a response, `ResponsesController` immediately creates a fish for it. Questions the user answered before the aquarium existed are backfilled with fish the next time they open the aquarium. Each response can produce only one fish, and each user can earn only one fish per question.
* **AI-Generated Names and Bios:** Each fish receives a name and a short fictional backstory generated by the Groq API, using the question and answer as light inspiration. Usernames, emails, and user IDs are never sent to Groq. The server removes HTML, enforces a 40-character name limit and a 280-character bio limit, and uses a template-based fallback name and bio if Groq is unavailable. A fish's name and bio are set once when it is created and can never be changed.
* **Fish Families and Appearance:** Fish earned from the same question share a family with the same body shape, fin style, and color palette, so related fish look related. Special fish granted by administrators use their own distinct style. Fish are drawn from a catalog of 100 aquarium creatures.
* **Fish Detail Card:** Selecting a fish opens a card showing its name, bio, family, answer category ("Not categorized yet" until an administrator categorizes the response), evolution stage, progress toward the next stage, and the survey question it came from. The card includes Feed and Offer as gift actions.
* **Food:** All food is calculated on the server and is never accepted from the browser. Users earn food from three sources:
    * **Daily food:** 3 food once per UTC day when the user opens the aquarium.
    * **Ordering Game food:** For each completed Ordering Game attempt, 3 base food, plus an accuracy bonus of up to 7 food based on the Spearman footrule distance between the user's order and the correct order, plus the attempt's score (0–5).
    * **Top-category food:** 2 food when the user's response belongs to the question's current top category.

    Every reward is recorded in a `FoodAward` ledger with a unique key, so the same reward can never be paid twice and food is never taken back. Rewards are synced when the user opens the aquarium, after an Ordering Game submission, and after an administrator approves a categorization.
* **Feeding and Evolution:** Each feeding uses 1 food. Fish evolve through four stages at 0, 10, 30, and 60 total food eaten. Feeding is sent with `fetch()`, and the page updates the food balance, stage, and animations without reloading. Database row locks (`SELECT ... FOR UPDATE`) prevent repeated clicks from spending more food than the user has.
* **Gifting Fish:** Users can offer a fish as a gift to another user, who can accept or reject the offer. The giver can cancel the offer while it is pending. A fish can have only one pending offer at a time, users cannot gift to themselves or to administrators, and a gifted fish keeps its name, bio, stage, and history.
* **Animation and Sound:** Fish swim with smooth, eased movement and bubbles rise through the tank. Optional underwater sound is generated with the Web Audio API, and each user's sound toggle and volume setting is saved.
* **Aquarium Accessibility:** Each fish is a keyboard-focusable button with a descriptive label. The fish detail card is a dialog that receives focus when opened and closes with Escape. Feeding results are announced through `aria-live` status regions, decorative elements are hidden from screen readers, animation stops when the user prefers reduced motion, and the page follows the site's light and dark theme and adjusts to small screens.
* **Aquarium Administration:** An administrator-only page, linked from the admin navigation as Aquarium Administration, where administrators can view any user's tank, fish, food balance, and pending gift offers; grant a special fish with a Groq-generated name and bio; and remove a fish. Removal is a soft delete: the fish disappears from every tank, any pending gift offer is cancelled, and the fish can never be earned again.
* **Aquarium Authorization and Validation:** `AquariumController` requires the User role and `AdminAquariumController` requires the Admin role. Every form submission uses `[ValidateAntiForgeryToken]`, and forms send only IDs, never names, scores, food amounts, or stages.
* **Aquarium Database Structure:** The `AddAquariumTables` migration adds the following tables without changing any existing table:
    * `Tanks`: One tank per user.
    * `Fish`: Each fish, including its owner, original owner, source response and question, family, name, bio, stage, total food eaten, and removal details. A check constraint ensures earned fish reference a question and response, while admin-granted fish do not.
    * `FishCategories`: One fish family per question, storing its visual traits.
    * `FeedEvents`: A record of each feeding and any resulting stage change.
    * `AquariumTrades`: Gift offers and their status (Pending, Accepted, Rejected, or Cancelled).
    * `FishOwnershipHistory`: A record of every time a fish is earned, granted, gifted, or removed.
    * `FoodAwards`: The food reward ledger.
    * `FoodBalances`: Each user's current food balance.
    * `DailyFoodClaims`: One row per user per UTC day, enforced with a unique index.
    * `UserAquariumSettings`: Each user's sound settings.

    The new tables reference existing users, questions, responses, and Ordering Game attempts by foreign key with restricted deletes. No navigation properties were added to existing entities.
* **Aquarium Services:** The aquarium's business logic lives in the new `Services` directory: `AquariumService` handles tanks, fish creation, feeding, gifting, and removal; `AquariumRewardService` calculates and pays food rewards; and `AquariumFishNamingService` generates fish names and bios with Groq.

### Database Migrations

The application uses Entity Framework Core database migrations to manage database schema changes.

Previously, the application used `EnsureCreatedAsync()` to create the database schema. The project now uses `MigrateAsync()` to apply pending migrations while preserving existing database data.

The migration workflow includes:

* Creating an initial migration to represent the existing database schema.
* Registering the existing database schema in the EF Core migrations history table during the one-time migration adoption process.
* Creating additional migrations when database models or relationships change.
* Reviewing generated migration files before applying changes.
* Applying migrations using `dotnet ef database update` or application startup.
* Committing migration files and corresponding model changes together.

This allows the database schema to evolve as the application gains new functionality without repeatedly destroying and recreating the database. For example, the `AddAquariumTables` migration added the aquarium's ten tables and indexes without altering any existing table.

* **Privacy Page:** A page that provides information about privacy and how user information is handled by the application.
* **Login and Registration:** User authentication functionality that allows users to register an account and log in to the application.
* **Admin Dashboard:** An administrative dashboard that allows administrators to view demographics, view questions, approve or unapprove questions, reseed the database, review survey response and category information, initiate AI-based response categorization, manage Ordering Game questions and statistics, and manage users' aquariums.
* **Admin Access:** Admin users have access to all pages except the user Aquarium page, and can edit the demographic form and its available demographic values. Administrators can also manage survey responses and categories through the AI categorization dashboard, approve or reject AI-generated categorization recommendations, manage Ordering Game rounds, access Demographic Insights, and view users' tanks, grant special fish, and remove fish through Aquarium Administration.
* **User Access:** User accounts have access to demographic functionality, question functionality, response submission functionality, the Ordering Game, the leaderboard, the Aquarium, and the encyclopedia pages.

### User Access

The application provides different access levels based on the user's role:

| User Role | Access |
| --------- | ------ |
| **Admin** | Access to all pages except the user Aquarium page, the Admin Dashboard, Demographic Insights, viewing demographics and questions, approving or unapproving questions, reseeding the database, editing demographic values, managing AI-based response categorization and approval, managing Ordering Game rounds and statistics, and Aquarium Administration (viewing users' tanks, granting special fish, and removing fish). |
| **User** | Access to demographic functionality, questions, submitting responses to approved survey questions, playing the Ordering Game, viewing the leaderboard, the Aquarium (collecting, feeding, and gifting fish), and accessing encyclopedia pages. |

## Site Inspection

To inspect the site, navigate to the URL and examine the HTML structure and elements by doing the following steps:

1. Run the application and open one of its pages in Chrome or another browser.
2. Open Developer Tools by pressing **F12** or **Ctrl+Shift+I**.
3. Select the **Network** panel and reload the page. Developer Tools records requests only while it is open.
4. Select the request whose type is **document**. This is normally the request for the page itself, rather than a request for an image, stylesheet, or script.
5. In **Headers**, locate and examine:
    * Request URL
    * Request Method
    * Status Code
    * Remote Address
    * Referrer Policy
6. Select **Response** to inspect the HTML returned by the server.
7. Select the **Elements** panel to inspect the browser's current DOM.

## Development Roles

Both authors contributed to the project equally.

## AI Development Usage

Artificial Intelligence was used to assist in generating some code for this project.

### ChatGPT

OpenAI's large language model generated the HTTPS Request Response Diagram on the RequestResponseProcess page.

ChatGPT was also used to assist with developing portions of the Ordering Game functionality, JavaScript filtering and sorting, and educational content for the encyclopedia pages.

ChatGPT was additionally used to assist with developing the Demographic Insights functionality, including ASP.NET Core API implementation, aggregate database queries, demographic grouping, survey-answer categorization, privacy considerations, and client-side JavaScript interactions with Chart.js.

ChatGPT also assisted with educational content explaining ASP.NET Core JSON APIs, asynchronous JavaScript, the Fetch API, and client-side chart rendering.

### AI Coding Assistant (Aquarium)

The Aquarium feature (Assignment 10) was built by prompting an AI coding assistant. Before any code was written, we wrote a design brief, `SurveySays/AquariumOutline.txt`, that described how the existing application works, the rules for fish, food, gifting, and administration, and hard constraints such as not altering existing database tables. We asked the AI to propose the data model and endpoints first, then generate the entities, migration, services, controllers, views, CSS, and JavaScript within the project's existing MVC structure. We reviewed the generated code and migration, tested the feature, and refined it through follow-up prompts, including fixing fish names that flipped when a fish turned, adding more variety to fish appearances, improving theme accessibility, improving the Groq name and bio generation, and fixing the admin aquarium dashboard.

### Groq

In addition to response categorization, the application uses the Groq API at runtime to generate each fish's name and backstory in the Aquarium.

### VS Code's GitHub Copilot & IntelliCode

Autocomplete and code suggestions were used to assist in writing some of the code for this project, such as quick list generation formatting for HTML or paragraph descriptions.

## File Purposes

* **Program.cs:** This is the startup. In other words, it defines the startup information for the application, including registering services such as the aquarium services.
* **The Controllers directory:** It controls the request and attempts to match it to the specified view from the user. If such a view does not exist, it will produce an error. Controllers also handle application functionality, including processing submitted forms and retrieving database information.
* **The Views directory:** It holds the details of different views. It only shows if the user requests it and has a matching `IActionResult` method in the specified controller.
* **Views/Shared content:** It holds metadata, such as styling, and other shared aspects among all the views.
* **The Models directory:** It holds the shared logic or data among the pages in the application. This includes database models and view models used by features such as the Ordering Game and the Aquarium.
* **The Services directory:** It holds business logic shared by controllers, such as the aquarium services for fish creation, feeding, gifting, food rewards, and Groq-generated fish names.
* **The Data directory:** It contains database-related functionality, including the Entity Framework Core database context and database initialization or seeding logic.
* **The Migrations directory:** It contains generated Entity Framework Core migration files and the model snapshot used to track database schema changes.
* **wwwroot:** It holds the static assets. In other words, it may contain CSS, images, different libraries, JavaScript files, and anything else that pages may need access to.
* **AquariumOutline.txt:** The design brief used to plan and prompt the AI-assisted development of the Aquarium feature.
