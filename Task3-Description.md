# Preparation:
Checkout the repository from https://github.com/d3v1anX/task3

Base:
* Laravel 10.2.6
* Livewire 3.0.0-beta.9
* Laravel Jetstream
* Example records in the seeder (3 products with 2-5 URLs) 

# Task:
A user interface is needed where users can create products and associate various public shop pages with these products. These shop pages need to be "crawled" regularly (every 10 minutes), and the current price should be saved in the database.

The user interface should only be accessible to logged-in users.

Multiple URLs can be associated with a product.
For each URL, the price should be saved in the database and compared during the next retrieval (after 10 minutes). If the price has changed, the new price must be updated in the database.
A chart should be generated from this data, displaying the price development over time for individual URLs.

Please create tables and models in Laravel necessary for implementation. Observe the appropriate relationships (a product has multiple links, a link has multiple prices, etc.). In the repository, two models with corresponding tables (Products and URLs) are provided, as well as the relevant seeder.

Create a form for entering data (product + multiple URLs) using Laravel, Livewire, and TailwindCSS. Validate the entered data.
Create a tabular overview of the products and add a "View Details" button to each product. Clicking the button should display a chart for each URL with the corresponding price development.

Think about how to extract prices from various websites. Additionally, consider that prices might be in different currencies.

Write a command that retrieves the prices from the corresponding webpage.
Devise ways to accurately calculate and extract the price, and think about how to solve the problem of prices being located in different parts of the source code on different websites.
Also, consider that websites returning status codes like 404 or 403 do not need to be crawled regularly.

# Available Tools:
You should implement the entire project using Laravel, Livewire, and TailwindCSS. You're allowed to use any tools or install additional packages via Composer to help solve this problem. Aim to create a user-friendly interface based on TailwindCSS.

# Timeframe:
6 days, 8 hours each.
If you finish early, please contact me via email at [patrick.luehr@baaboo.com](mailto:patrick.luehr@baaboo.com).

# Completion of Work:
Commit the code to the GitHub repository and schedule a meeting to discuss the results.