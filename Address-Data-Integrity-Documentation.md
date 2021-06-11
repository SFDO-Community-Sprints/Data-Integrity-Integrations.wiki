

### What makes for a complete address?  

Generally, the following information is required for a complete address:

* Street address (which may have multiple lines as described below)
* City 
* State
* Postal Code/ZIP Code
* County
* Country (enter default value)

TIP: 
To avoid incomplete or inconsistent addresses, consider drop-down options where address information is entered and validations to ensure all fields are entered.  And where appropriate, use default values such as “USA”, rather than a mixture of “USA, US, and United States”, for an organization that received nearly all domestic gifts.

Tip: 
For multiline Addresses in Excel use the Char(10) as the line feed value:

With the import wizard in salesforce: you can import into Mailing Street 1, Mailing street 2 and Mailing street 3. These all make up one field within salesforce accounts and contacts but are broken down into multiple lines in that field. 

If you use Data Loader, you do not have the option to import into the 3 lines [Confirm what object this refers to - contact?]: Therefore, you will need to prepare your excel .csv file so that the 3 mailing streets cells that you exported out of salesforce are concatenated into one cell in excel with carriage returns.

Data Loader will allow you to import addresses into three lines on the address object. With any data load you will need the address record id and then populate each street number field 1, 2 or 3 in the same row field on the address object. 

To accomplish this use: CHAR(10) to insert carriage returns into the concatenate function.

For example, if you have 3 mailing street columns a1, b1 and c1 use: Concatenate(a1, CHAR(10), b1, CHAR(10), c1). This will merge all the mailing street cells into one with carriage returns. Next you will need to highlight that column with the Concatenate results in it and right click, chose: format cells, chose the "Alignment Tab" and then check the "Wrap text" box.

Tip:  
Validation rules to check whether address is complete.  Here is an example:

It checks if the Country, State, Street, City and Zip code is blank. If it is blank a message should be displayed address fields cannot be empty.

       AND ( OR ( ISBLANK( Billing_Street_c ),

      ISBLANK( Billing_City_c ), 

     ISBLANK( Billing_State_c ), 

     ISBLANK( Billing_Country_c ), 

     ISBLANK( Billing_Zip_Code_c ) ),

    NOT( AND ( ISBLANK( Billing_Street_c ),

    ISBLANK( Billing_City_c ), 

   ISBLANK( Billing_State_c ), 

   ISBLANK( Billing_Country_c ), 

   ISBLANK( Billing_Zip_Code_c ) ) ) )

2. Address exists but street number is not within the specified address range
            Create a custom picklist field called StreetNumber to store the valid street numbers    
           for that address so that whenever the address is entered it checks whether that street 
           number is within that range .If the street number is not within the range then it will    
           display an error message saying the street number doesn’t exist for the specified 
           Address.

    3.  Checking the address contains required format which include
          No punctuation.
         One space between city and state.
         Two spaces between state and Zip code.
