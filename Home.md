# How does the Panda Express Web Application work?
The project was split up into a frontend and backend.

## Frontend
We created .tsx pages for each view we thought needed to have its own page. There were 5 sections, each with its own page:
* cashier-view:
> cashier_view.tsx
* customer-login:
> customer_login.tsx

> WeatherBox.tsx (weather feature that was exported just to customer_login
* customer-view:
> customer_view.tsx
* employee-login:
> employee_login.tsx
* manager-view:
> manager_view.tsx

The frontend dynamically generates UI components, like buttons and cards, based on the data it receives from state variables that contain data fetched from the database. We use state variables to track user selections (like which category or section is active) and use buttons that take user input (clicking options) to edit these variables. The database info is fetched using functions that interact with the backend (server.js), which will be explained later. Tailwind CSS is used for styling with its streamlined and organized className styling method.

## Backend
The backend utilizes endpoints that correspond to each frontend page (ex. app.post('/manager-login'). Each page interacts with the PSQL database to retrieve, insert, update, or delete values from its tables.

# Interactions
Here is a rough explanation of a feature in the manager-view.
1. The frontend is rendered using React, Next.js, and Tailwind CSS. The manager-view is split into 4 tabs. When you press on a tab to render it, it knows to change to the tab because a state variable is changed to contain the name of the tab.
2. If the Menu tab is rendered for example, there are buttons underneath corresponding to the Menu_Item table in the PSQL database. The function that renders the Menu goes through the menuItems state variable and creates buttons corresponding to each Menu_Item and displays the name, image associated with it, category. These Menu_Item values are initially taken from the database during the useEffect function, which automatically calls the fetchMenu function when the Menu tab is selected.
3. The fetchMenu function sends a request to the backendUrl/manager-view endpoint.
4. app.post('/manager-view', async (req, res) => {} inside of server.js receives that request and runs const menuRows = await client.query('SELECT * FROM "Menu_Item"');.
5. After menuRows receives the data from the database using the query listed above, the data is sent back as menuRows.rows.
6. fetchMenu receives the response in the data variable. It then uses the setMenuItems function which modifies the state variable menuItems and sets the array of menuItems equal to the data sent from the database.
7. We go back to the renderMenuContent function, which loops through the menuItems state variable and creates buttons corresponding to each original Menu_Item table value.
