**Data Exploration**

Tasks:

**1.Handling Missing Value.**

**a)Check for missing values in the 'Price' column. How would you handle products with missing price information?**

**b) If there are products with missing categories, propose a strategy to impute or deal with these missing values effectively.**  

-First step remove duplicates using remove duplicate option

-Replace names and nulls in Category column 

-Go to the Add Column tab on the top ribbon.

-Click Conditional Column.

Set up rules like this:

I)If Product Name contains Backpack Then Fashion (or Outdoor)

II)If Product Name contains Sneakers Then Fashion

III)Else Select Select a column and choose the original Category column.

Click OK. This creates a new, complete category column. You can then delete the old one and rename this new one to "Category".

Then find out he average of each category in Power Query using the Statiscts option.

To do this:

-Click the Filter Arrow on the New Category column header.

-Uncheck everything except Electronics.

-Select the Price ($) column.

-Look at the Statstics Bar,select average it will display the Average of the currently filtered rows.

-Do this for each category to find what value to replace with.

Method: Use a Custom Conditional Column
-Instead of trying to replace the value in-place, we will create a new column that says: "If the category is Electronics and the price is null, give it a specific price. Otherwise, keep the original price."

-Go to the Add Column tab on the top ribbon and click Custom Column.

-Name your new column something like Final Price.

**2)Correcting Inconsistent Data:** 

**a)Identify any inconsistent text formats present in the "Product Name" column**

**b)Identify any typos present in the "Category" column.**

**c)Use the find and replace function to standardize the text formats in the "Product Name" column and fix any typos or misspellings in the "Category" column.**    

**1. Identified Inconsistencies & Typos**

**a) "Product Name" Column (Inconsistent Text Formats)**
If you look closely at the casing style, some words are lowercase while others have capital letters. To standardize them, you need to fix:

Lowercase names: laptop (rows 1, 11, 18, 33), smartphone (row 4), and headphones (rows 15, 28) should be capitalized to match items like "Sneakers", "Coffee Maker", and "Headphones" (row 6).

**b) "Category" Column (Original Typos)**
From your very first dataset screen, the original column had Electronicscs (which your formula bar shows you already addressed) and a spelling typo of Acessories (missing a second "c").

**Step 1: Standardize the "Product Name" Column Format**

-Instead of doing a find-and-replace for every single word like "laptop" or "smartphone", you can fix all capitalization inconsistencies in two clicks:

-Right-click the column header for Product Name.

-Navigate to Transform ➔ Capitalize Each Word.

-This will instantly turn laptop into Laptop, smartphone into Smartphone, and headphones into Headphones across your entire dataset.

**Step 2: Fix Typos in the "Category" Column**

-To clean up any leftover spelling issues like "Acessories":

-Right-click the New Category (or original Category) column header.

-Select Replace Values...

-In the dialog box, enter:

-Value To Find: Acessories

-Replace With: Accessories

-Click OK.

**Step 3: Clear any Hidden Spaces (Best Practice)**

-Inconsistent text often has invisible spaces at the beginning or end of words that mess up your data calculations.

-Select both the Product Name and New Category columns.

-Right-click either header, go to Transform ➔ Trim.

-Once you complete these steps, your text data will be completely uniform and standardized! You can then click Close & Load on the Home tab to send it back to Excel.

**3)Removing Duplicates:**

**Step 1: Identify the Duplicate Rows**

-When checking the dataset based on the entirety of each row (meaning every single column value matches perfectly), there is one clear duplicate pair:

Row 16: 21-AUG-CA | Laptop Bag | Samsonite | 50 | 35 | Accessories | 50

Row 24: 21-AUG-CA | Laptop Bag | Samsonite | 50 | 35 | Accessories | 50

-Both rows have the exact same Product ID, details, quantity, and pricing.

(Note: While rows 11, 28, and 33 also feature identical Laptop/HP specs, their unique dates or row details mean they don't form complete, line-wide duplicates like the Samsonite Laptop Bag does).

**Step 2: Remove the Duplicates in Power Query**

Since you are currently working in the Power Query Editor window, removing complete duplicate rows takes just a couple of clicks:

-Look at the very top-left corner of your data preview grid. There is a small table icon right at the intersection of the row numbers and column headers.

-Click that grid/table icon to open a dropdown menu.

-Select Remove Duplicates.

What Happens Next?
Power Query will automatically scan across the entire width of every single record, strip out Row 24 (the secondary copy of the Samsonite Laptop Bag), and keep the first occurrence. Your list will cleanly drop from 34 rows down to 33 rows, and a new step called "Removed Duplicates" will appear in your Applied Steps panel on the right side of the screen.

**4)Splitting and Merging Data:**

**a)Split the "Product ID" column into two separate columns for " Manufacturing Date" and "Country Code". Remove unnecessary characters, if any.**

**b)Merge the "Brand Name" and "Product Name" columns into one column named "Product Brand".** 

**Task 1: Split the "Product ID" Column**

-Looking at your Product ID column (e.g., 28-JAN-US), the identifier contains a date, followed by a hyphen, followed by a two-letter country code. We will use the final hyphen as our breaking point.

-Select the column: Click the header of the Product ID column.

-Open the Split tool: On the Home tab ribbon, click Split Column ➔ By Delimiter.

Configure the settings:

-Select or enter delimiter: Choose Custom and type a hyphen (-) into the text box.

-Split at: Select Right-most delimiter (this ensures it only splits off the country code at the end, leaving your date string completely intact).

-Click OK.

**Clean and Rename the split columns:**

-Power Query will create two columns: Product ID.1 (the date) and Product ID.2 (the country code).

-Rename them: Double-click the header of Product ID.1 and rename it to Manufacturing Date. Double-click Product ID.2 and rename it to Country Code.

**Task 2: Merge "Brand Name" and "Product Name"**

Now we want to combine columns like Dell and Laptop into a unified column named Product Brand.

**-Select the columns:** Click on the Brand Name column header, hold down the Ctrl key, and click on the Product Name column header. (Crucial: Select Brand Name first so it appears first in the merged text).

**-Open the Merge tool:** Right-click either of the highlighted headers and select Merge Columns (or find it under the Transform tab ribbon).

Configure the settings:

**-Separator:** Select Space (or choose Custom and type a space followed by a hyphen/slash if you want it formatted like Dell - Laptop).

**-New column name (optional):** Clear out the default text and type Product Brand.

-Click OK.

**5)Number Formatting:** 

**a)Format the data type of the "Price" column to a currency format.**

-Select the column(s): Click the header for Corrected Price (and Price ($) if you want).

-Change to Currency: On the Home tab ribbon, locate the Transform section.

-Click the Data Type dropdown menu (which currently shows 123 or 1.2) and select Currency.

 You will notice the data type icon next to the column name changes to a dollar sign ($), confirming the transformation.

 **b) Format the "Manufacturing Date" column to display dates in the "DD-MM-YYYY " format.**

-Select the column: Click on the Manufacturing Date header.

-Set the base format: Click the Data Type dropdown on the Home tab ribbon and change it from Text (ABC) to Date.

-Ensure exact DD-MM-YYYY display layout: * If your system's default format is already set up as Day-Month-Year, selecting Date will immediately snap it to DD-MM-YYYY.

**6)Conditional Formatting:** 

**a)Apply data bar or color scales conditional formatting in the "Price" column.**

-Select the Price column values

-Go to Home tab

-Click Conditional Formatting

Choose either:
Option A: Data Bar

Conditional Formatting → Data Bars → choose any style

OR

Option B: Color Scale

Conditional Formatting → Color Scales → choose any scale

Now high prices and low prices will be visually different.

**b)Create a custom rule for conditional formatting in the "Category" column to highlight cells where the category is "Electronics."** 

-Select the New Category column (your Category column)

-Go to:
Home → Conditional Formatting → Highlight Cells Rules → Text that Contains

-Type:
Electronics

-Choose a highlight color

-Click OK

Now all rows with Electronics will be highlighted.


