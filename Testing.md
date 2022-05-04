# Overview
The scope of this test plan is to make sure that all the requirements are met and developed. Both scheduled and unscheduled test plan changes will be done mentioned in this document. These test plans should be able to show all the system functionality and features defined in the requirements. 

# Testing Plans
The test activities will be performed by using requirements and design specifications. 

The following testing type will be performed on the system:
- Feature Testing
- Unit Testing
- Performance Testing
- Regression Testing
- Usability Testing 

## Feature Testing

US01 Web application can be accessed on mobile or computer
> * Run the application to ensure the application is loading correctly. 
> * Check the pages load quickly when the application is used.

US02 Sign-Up and Sign-In Page 

Check that the new user is successfully able to enter the site by creating a new account.
> * User enters the application URL.
> * If new users, then they should be able to register a new account successfully.
> * Check if the verification code is received.
> * Check if the user can successfully sign in

US03 Manage product details manually (name and expiration date)

Check that user is able to enter and manage product details successfully.
> * Check if the product details are available in the USPC database
> * Fetch the details from the database if the product is available, the user enters the product details (expiration date, unit price, and quantity) manually
> * The user enters the product details (name, alias, description, brand, manufacturer, category, expiration date, unit price, and quantity) manually for products that are not available in the USPC database
> * Check if the user entered product is stored successfully

US04 Scan a product barcode

Check that the user is able to scan the barcode using a mobile or computer camera.
> * Run the application and give permission to access the device's camera
> * The camera will scan the barcode and detect the product article number
> * The application will find the details in the USPC database using the product article number that was scanned
> * If the product exists, the database will return the relevant information, else the user will manually enter the details

US07 Showing/Edit/Mark/Delete the shopping list items

Check that the user is able to edit, view, select, and delete the shopping list items
> * Once the product is expired, it will be automatically moved to the shopping list section
> * The user can manually add or move products to the shopping list
> * The user can delete products that are no longer required from the shopping list
> * The user can mark the products that they have shopped from the shopping list
> * Check if the products get updated as user commands successfully

US09 Estimation of the money spent on expired products 

Check that the user is able to view the amount of money spent on unused or expired products
> * Run the application and click on Reports
> * By default, the current week's spending report will be displayed
> * The user can manually select a particular date or range of dates that they want to see the report of estimated money spend on products
> * The report displays both estimates of money spent on used and expired products

US10 Reminder notification to donate unwanted food before they expire

Notify the user about products that are about to expire
> * Run the application and add the product
> * The user receives a notification X days before the product expiry date so that they can either donate or use the product

US12 Share the shopping list with a friend or a family member

Check that the user is able to share the shopping list
> * Run the application and select Shop
> * Click on the share button on the top right section of the page
> * Share the shopping list with friends or family or add it to notes


## Unit Testing
> * After development of each feature team wrote unit tests for each feature.

## Regression Testing
During each sprint, once the features were moved to the development branch. We run the regression test two ways:
> * By running all the API in Postman and performing both negative and positive testing.
> * Manually testing the application both in browser and Mobile.

## Performance Testing
> * Check if the page load time is within the acceptable range.
> * Check if the page loads on slow connections.
> * Check the response time for any action under light, normal, moderate, and heavy load conditions.
> * Check the performance of database stored procedures and triggers.
> * Check for load testing of the application.
> * Check for Stress testing of the application.
> * Check CPU and memory usage under peak load conditions.

https://github.com/GoodEnoughApp/GoodEnoughApp/tree/main/docs/testing

## Usability Testing

The purpose of the Usability test is to confirm that the system is operational and can be used. During this test, end-users (customers) will run the application and provide their feedback based on the experience they have while using the application.

Participants:
We took feedback from 15 end-users.

Methodology:
We created a Google form and provided a brief URL of the application. The Users started running the application and then took up Google Survey and shared their feedback.

You can find the report in the below-mentioned link:
https://github.com/GoodEnoughApp/GoodEnoughApp/tree/main/docs/testing


## Accessibility Test using Tota11y
Performed accessibility test using Tota11y and found issues with color contrast, screen reader wand, and login page headings.