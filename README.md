# Vehicle-Total-Cost-of-Ownership-TCO-Calculator
This Excel-based financial tool calculates and compares the comprehensive costs of owning different vehicle models over their projected lifespans. It is designed to help users understand the hidden costs of vehicle ownership such as fuel, insurance, and taxes to make more informed financial decisions.
How it Works
​The model utilizes a modular approach to calculate the Total Lifetime Cost of three distinct vehicle classes:
​Economy: Chevy Spark
​Performance: Ford Mustang
​Luxury/SUV: Cadillac Escalade
​Calculation Logic
​Initial Costs: Purchase Price + Sales Tax.
​Annual Operating Costs: A sum of Insurance, Licensing, and Gas.
​Fuel Logic: (Miles per year / MPG) * Price per Gallon.
​Asset Longevity: Maximum Mileage Goal / Miles per Year. This determines the number of years the car will stay in service.
​Lifetime Cost: Initial Costs + (Annual Operating Costs * Years of Life).
​Comparative User Profiles
​The project includes two distinct user scenarios (Susan and Tim) to demonstrate how variables like Initial Cost and Insurance (based on driving record or age) significantly shift the Average Cost per Year, even when the vehicle models remain the same.
​Visualizations
​Car Selection Bar Charts: Provides a clear visual comparison of the Average Cost / Year for each vehicle, highlighting the steep climb in expenses between the Spark ($7k-$8k/year) and the Escalade ($20k-$23k/year).
​Technical Implementation
​Conditional Modeling: Dynamic cell referencing to ensure that changing gas prices or mileage goals updates the entire model.
​Data Presentation: Used color-coded sections (Initial, Yearly, Gas, and Lifetime) to improve UI/UX for the end-user.
​Visual Analytics: Clustered charts for rapid decision-making.
