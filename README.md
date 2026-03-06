# US Population Data Web Page

## Overview
This project is a simple web page that retrieves and displays United States population data using the DataUSA API. When the page loads, JavaScript fetches the population data from the API, parses the JSON response, sorts the results by year, and displays them in a formatted HTML table.

This assignment demonstrates how to retrieve external data from an API and dynamically render it in a web page using JavaScript.

---

## API Endpoint
The data used in this project comes from the DataUSA API:

https://api.datausa.io/tesseract/data.jsonrecords?cube=acs_yg_total_population_5&measures=Population&drilldowns=Year

This API returns population data by year in JSON format.

---

## Technologies Used
- HTML
- CSS
- JavaScript
- Fetch API
- IIFE (Immediately Invoked Function Expression)

---

## Features
- Retrieves US population data from an external API
- Uses the Fetch API to request JSON data
- Implements the IIFE pattern for JavaScript execution
- Sorts population data by year
- Displays results in a styled HTML table
- Formats population numbers with commas for readability

---

## File Structure
