# Overview
The scope of this test plan is to make sure that all the requirements are met and developed. Both scheduled and unscheduled test plan changes will be done mentioned in this document. These test plans should be able to show all the system functionality and features defined in the requirements. 

# Testing Plans
The test activities will be performed by using requirements and design specification. 

Following testing type which will be performed on the system:
- Feature Testing
- Unit Testing
- Performance Testing
- Regression Testing
- Usability Testing 

## Feature Testing

US01 Web application can be accessed in laptop or mobile
> * Run the application to ensure application is loading correctly. 
> * Check the pages load quickly when the application is used.

US02 Sign-Up and Sign-In Page 

Check that new user is successfully able to enter the site by creating new account.
> * User enters the application URL.
> * If new user, then they should be able to register new account successfully.
> * Check if the verification code is received.
> * Check if the user can successfully signin

US03 Manage product details manually (name and expiration date)

Check that user is able to enter and manage product details successfully.
> * Check if the product details are available in the USPC database
> * Fetch the details from the database if the product is available, the user enters the product details (expiration date, unit price, and quantity) manually
> * The user enters the product details (name, alias, description, brand, manufacturer, category, expiration date, unit price, and quantity) manually for products that are not available in the USPC database
> * Check if the user entered product is stored successfully

US04 Scan a product barcode


US05 Estimate the expiration date based on the product category type

US06 Organize product into categories

US07 Showing/Edit/Mark/Delete the shopping list items

## Performance Testing
> * Check if the page load time is within the acceptable range.
> * Check if the page loads on slow connections.
> * Check the response time for any action under light, normal, moderate, and heavy load conditions.
> * Check the performance of database stored procedures and triggers.
> * Check for load testing of the application.
> * Check for Stress testing of the application.
> * Check CPU and memory usage under peak load conditions.


# Testing results
N/A