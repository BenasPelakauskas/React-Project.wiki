# Welcome to the React-Project User Guide!

This project was made using ReactJS on Visual Studio Code, with the database being hosted on MongoDB.

The app contains 7 components:
1. about.js
2. addStock.js
3. home.js
4. stock.js
5. stockItem.js
6. update.js
7. view.js

The app is a stock manager for a shop.
New stock can be added in the "addStock" component.
There are 3 input boxes:
1. Item name: (String) e.g "Freddo".
2. Bar code: (number) e.g "12345".
3. Price: (number) e.g "0.40"

Stock can be viewed in the "view" component.
There is basic information about the app in the "about" component.
The "home" component is the basic introduction.

### _Error_
However, I have experienced difficulty in the "stock" component.
Error reading: "TypeError: Cannot read property 'map' of undefined".
Through troubleshooting, I learned it only occurs when the server is running.

This has impacted several components.

### However, I can confirm that the database connects successfully to the app.
In the "addStock" component, data can be successfully sent to the database
which can be viewed in the array under "collections".

I used the in-class MERN application as a reference and for code snippets.

I have also edited the "App.css" file for visual changes, making the app more appealing.


