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