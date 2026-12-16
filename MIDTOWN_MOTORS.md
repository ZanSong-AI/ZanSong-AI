# Midtown Motors

**Inventory, sales, and reporting system** · MySQL, Flask, React

When a vehicle appears in a search, can the person viewing it also sell it? The answer depends on both the user's role and the vehicle's inventory status. A sales workflow has to check both before recording a transaction.

## From search to sale

I mapped an extended entity–relationship model to a normalized MySQL schema and built a React interface backed by Flask. The backend applies pricing and sale eligibility rules across the application. It also controls what each role can see and which changes to inventory status are valid.

| Step | Question the system answers |
| --- | --- |
| Search | Which vehicles can this user see? |
| Sale | Is the vehicle eligible for sale, and which pricing rules apply? |
| Reporting | How do individual transactions roll up into management reports? |

## Checking the workflow

I tested edge cases where role permissions and inventory rules interact, checking transactions against database constraints. I also wrote SQL queries that organize transaction records into hierarchical reports. This connects the rules used to record a sale with the figures a manager reviews.
