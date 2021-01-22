# Historical Note
This repository was originally intended to provide a full Arts People-to-QuickBooks data transfer solution.  However, it was discovered that QuickBooks' APIs are intended to be used via web applications, and their authentication system is designed as such.  There are ways to get around this limitation (such as by generating and capturing tokens for manual use), but such actions would prove too complicated to expect non-programmers to perform.

While this repository has been consigned to a mere CSV parser, the original intent may one day be revived.  This document is left intact in case that time comes someday.

# Summary
The Arts People Reconciler will leverage the Arts People Line Item Reconciliation (LIR) report to export data, and the QuickBooks API for importing it.  Users will download the LIR report for a given date range from Arts People, then execute the tool from the command line like so:

```bash
# Given an LIR report at ./lirReport.csv
./apRecon lirReport.csv
```

# Line Item Reconciliation Report
The Line Item Reconciliation report is downloaded from the Arts People application.  Users select a date range for which the report will be generated.  The resultant CSV has the following format:

```bash
# head -n 1 lirReport.csv
"Order ID","Date/time","Item name","Customer","Price","Fees","Purchase total","Payment method","GC used","Username"

# grep 12345678 lirReport.csv
"12345678","2020-08-12 10:41 PM","Donation","John Doe","20.00","","","Visa","","Online"
"12345678","2020-02-12 09:27 PM","A Daughter's A Daughter","John Doe","0.00","","","Pass","","Online"
"12345678","2020-02-12 09:27 PM","A Daughter's A Daughter","John Doe","23.00","","","Visa","","Online"
"12345678","2020-02-12 09:27 PM","Item Fee - FEE per Ticket","John Doe","","2.00","","Visa","","Online"
"12345678","2020-02-12 09:27 PM","Payment","John Doe","","","45.00","Visa","","Online"
```

From this output, we can make a few observations.
1. All fields are strings.
2. A single order will have multiple lines associated with it.  They are related by the `Order ID` field.  Together, these line items represent the entire transaction.
3. Depending on the nature of the line item, the `Price`, `Fees`, or `Purchase total` fields will be populated.
4. The `Purchase total` field should equal the sum of the `Price` and `Fees` fields.
5. Using a `Pass` (that is, a pre-purchased subscription to all shows within a given season) results in a `Price` of `0.00`
6. The `Username` field seems to reflect the user who is submitting the request.  This example uses `Online`, but other orders in the report appear to reference the usernames of individuals who are logged in.  These likely represent either orders made in person at the box office, or via mail with a check.  In both cases, members of the theater company submit these via Arts People directly, rather than through the customer-facing checkout flow.

# QuickBooks Online API
The QuickBooks Online API is actually very well documented, but some lingering questions remain.  These can be tested before delving too deeply into implementation.

## Data Structures
In order to perform reconciliation, there are three objects that we'll have to interact with.

### Customers
A customer is the individual placing the order.  Customers have `ID`s, as well as a `DisplayName` (or one of several component fields like `GivenName` and `FamilyName`).  Many customers already exist - if they are found via a query operation, we can use the existing ID.  If not, we must create a new customer and note the returned ID.

### Items
An item is a thing being purchased - a ticket, for example.  Depending on whether we track items as "NonInventory" or "Services", we'll require a few account fields.  Otherwise these just seem to require a name.

### Sales Receipts
Finally, sales receipts are what we're trying to import - records of individual orders and the items contained within.  It looks like the API allows for creating sales receipts with their list of items, but they must be updated in a separate API call to associate a customer with it.  This has yet to be tested.

# Program Flow
To tie all of these concepts together, we can write some pseudocode to illustrate the program's high-level flow.

```
lirLines = readLIR(lirReportFilepath)
orders = map[orderID]item[]

for l in lirLines {
    item = createItemFromLine(l)
    append(orders[item.orderID], item)
}

for o in orders {
    items = item[]
    c = getOrCreateCustomerInQuickBooks(o)

    for i in o.items {
        append(items, getOrCreateItemInQuickBooks(i)
    }

    sr = createSalesReceiptInQuickBooksAndLinkCustomer(c, items)
}
```