AI Tool: ChatGPT (OpenAI)
Date: 27 October 2026
Purpose: Brainstorming brand names for an online store selling products across multiple categories.
Outcome: ChatGPT suggested several names, and I selected OMNI because it reflects the store's diverse product range.

Tool used: Claude
Date: 30 October 2026
Purpose: Asked Claude about different ways to structure a project, to understand how it should be done in Next.js.
Outcome: Claude explained the difference between a type-based and a feature-based folder structure, and how the app folder works in Next.js, where the folders become the URLs. I connected it to the best practice lesson in the module and chose a feature-based structure with features/products, features/cart, features/toast and features/contact. I learned what belongs in the app folder and what belongs in the features and components folders.

Tool used: Claude
Date: 2 November 2026
Purpose: Asked Claude to explain "use client", Server Components and why some components must be Client Components.
Outcome: I learned that components run on the server by default, and that only components with clicks, typing or state need "use client". I used this to keep the product page a server component and make the Add to cart button a small client component.

Tool used: Claude
Date: 3 November 2026
Purpose: Used Claude to help me understand how to write comments in JSX.
Outcome: I learned that comments inside the returned JSX must be wrapped in curly braces, like {/_ comment _/}. Without the braces, the comment is treated as text and shows up on the page. Comments outside the JSX, such as above a function, use normal // or /\*\* \*/ syntax.

Tool used: Claude
Date: 3 November 2026
Purpose: Asked Claude where I could find an overview of ARIA roles and attributes (like aria-label and role="status") used in my project.
Outcome: Claude found several sources, including a WAI-ARIA cheatsheet on GitHub that lists roles and attributes in one place (https://www.github.com/filipelinhares/WAI-ARIA-cheatsheet). I used it to look up what the attributes do.

Tool used: Claude
Date: 8 November 2026
Purpose: Used Claude to explain and help me learn, mainly why the "Try again" button on my error page did nothing.
Outcome: Claude explained that reset() only re-renders on the client, while the error came from the server. I then added the imports useRouter and startTransition so the button also refreshes server data. I tested it myself by breaking and fixing the API URL. I learned that an error in a Server Component happens on the server, so the browser has to ask Next.js for fresh server data with router.refresh(), and that Next.js error pages must be Client Components with "use client" because they use click handlers.

AI Tool: ChatGPT (OpenAI)
Date: 9 November 2026
Purpose: Exploring color palettes that would create a modern, minimalist, and cohesive visual identity for OMNI.
Outcome: ChatGPT suggested several color palettes with HEX codes, helping me select a neutral color scheme suitable for the online store.

AI Tool: ChatGPT (OpenAI)
Date: 12 November 2026
Purpose: Creating a favicon that matches OMNI's logo and visual identity.
Outcome: ChatGPT helped design a minimalist favicon featuring a bold "O" and a black dot, using the brand's color palette.

Tool used: Claude
Date: 21 November 2026
Purpose: The module showed how to persist state with Zustand's persist middleware and redux-persist, including PersistGate. Since I used React Context for the cart, I asked Claude how to do the same thing.
Outcome: Claude explained that the idea is the same: save the state to localStorage when it changes, and read it back when the app starts. I wrote this with two useEffect hooks in CartContext, and an isLoaded flag that works like PersistGate, so the cart page waits until the saved cart has been read. I learned why this is needed in Next.js, where localStorage does not exist on the server, and to wrap the reading in try/catch so the cart still works if the storage fails.

Tool used: Claude
Date: 25-28 November 2026
Purpose: I had used TypeScript before, but when I needed more advanced types, for example for the contact form errors and the sort options, I asked Claude to explain what was possible to do.
Outcome: Claude showed me Partial<Record<keyof ContactFormData, string>> for the form errors, so each field can have its own error message and new fields are included automatically. For sorting, I learned to use a union type, SortOption, so only valid sort values are allowed, and why as SortOption is needed when the value comes from the select menu. I tested the form and the sort menu in the browser, and TypeScript caught my mistakes when I wrote wrong values.

Tool used: Claude
Date: 26 November 2026
Purpose: Asked Claude why Next.js would not upgrade from 16.4.3 to 16.4.6.
Outcome: I learned that I had to run npm install next@16.4.6 myself, and update eslint-config-next to the same version. I restarted the server, checked that the site worked, and committed the change on its own.

Tool used: Claude
Date: 27 November 2026
Purpose: Asked Claude if it was possible to give all the contact form fields the same styling without repeating the same classes.
Outcome: Claude suggested a constant, FIELD_CLASS, that holds the shared Tailwind classes and is used as the className on every field. This means the fields always look the same, and I only have to change the styling in one place. I tested it by checking that all four fields looked equal and that invalid fields got the red ring.

Tool used: Claude
Date: 28 November 2026
Purpose: When I prepared to deploy the site, npm run lint gave an error in CartContext about calling setState inside an effect. I asked Claude for help to understand it and ways to resolve it.
Outcome: Claude explained that the rule warns about extra renders when state is set directly in an effect, but that it is needed here, because localStorage only exists in the browser and the saved cart has to be read after the page has loaded. Claude suggested turning off the rule only for this effect, with eslint-disable and eslint-enable comments and a short explanation, instead of removing the useEffect. Claude also mentioned useSyncExternalStore as the cleaner way to read from an external source like localStorage, but it needs more code and is harder to understand, so I kept the simpler solution for this small app. I learned that a lint rule is a recommendation and that you can turn it off for one place when you have a good reason, as long as you explain why. I ran lint again to check that the error was gone, and that the cart still worked.

Tool used: Claude
Date: Several times during the project
Purpose: I was already familiar with Tailwind and looked up most of the classes myself in the Tailwind documentation. When I got stuck, I asked Claude how to get specific layouts and effects, for example how to center the navigation links in the header while the logo is on the left and the cart icon is on the right, and how to highlight invalid form fields.
Outcome: Claude showed me Tailwind's arbitrary values and the aria-\* variant. In the header I used grid-cols-[1fr_auto_1fr], where the two outer columns take equal space and the middle column fits the links, so the links stay centered. In the contact form I used aria-[invalid=true]:ring-2, so a field gets a red ring when aria-invalid is set, without extra logic in the component. I learned how these work and tested them by resizing the window and submitting the form with errors.

Tool used: Claude
Date: Several times during the project
Purpose: When I found it hard to write a simple title for a commit, I used Claude to give me examples of good titles.
Outcome: I learned how to sum up a change that contains several things in one short, clear title. I picked and adjusted the titles myself before committing.

Tool used: Claude
Date: Several times during the project
Purpose: Asked Claude for help to find logical and descriptive names in my code, for example for constants and functions.
Outcome: I got suggestions for names like SORT_OPTIONS, FIELD_CLASS and EMPTY_FORM, and I learned the convention of writing constants in capital letters and giving them names that say what they hold. I picked the names I understood and used them in my code.

Tool used: Claude
Date: Several times during the project
Purpose: I was familiar with ARIA labels from before and used a cheatsheet to look up the attributes. When I wanted to make the site easier to use with a screen reader, I sometimes asked Claude which attributes that could be useful, for example in the hamburger menu, the form and the toast messages.
Outcome: I learned that aria-expanded and aria-controls tell a screen reader if the hamburger menu is open and what it controls. In the form, aria-invalid and aria-describedby connect an error message to its field, so it is read out. aria-live on the toast makes the message announced when it appears, and sr-only hides a label visually while screen readers can still read it. I checked what the attributes do in the documentation and tested the result in the browser.
