# Fetch User Data from Public API

This is a simple web application that demonstrates fetching user data from a public API using JavaScript's Fetch API and displaying it on a webpage.

# Features

Fetches user data (name, email, address) from JSONPlaceholder API.
Displays the data in a styled, user-friendly format.
Includes error handling for network issues or API failures.
Reload button to refetch data without refreshing the page.
Responsive design with basic CSS styling.

# Technologies Used

HTML: For structuring the webpage.
CSS: For styling the user interface.
JavaScript (Fetch API): For making asynchronous HTTP requests to the API.

# How to Use

Download or copy the index.html file (the complete code provided).
Open the file in a web browser (e.g., Chrome).
The page will automatically fetch and display user data on load.
Click the "Reload Data" button to fetch the data again.
To test error handling, disable your internet connection and click reload – an error message will appear.
API Details
Endpoint: https://jsonplaceholder.typicode.com/users
Response: JSON array of user objects, each containing name, email, address (with street, city, zipcode), etc.
This is a free, public API for testing purposes.

# Error Handling
If the API request fails (e.g., network error), an error message is displayed.
The app handles HTTP errors by checking the response status.

# Project Structure

index.html: Contains all HTML, CSS, and JavaScript code in one file for simplicity.

# Requirements

A modern web browser that supports the Fetch API (e.g., Chrome, Firefox, Edge).
Internet connection to fetch data from the API.

# Screenshots (Optional)

You can add images here if you take screenshots of the app in action.

#License
This project is for educational purposes. Feel free to modify and use it as needed.