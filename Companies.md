# Companies Design

## Company Datum & Actions

- `/datum/job` - Defines the job that a person starts with along with which company that job reports to. Applies only at roundstart.
- Players can belong to multiple companies, or no companies.
- Some players may be the directors of a company.
- Companies have departments.
- Departments can have crew as their heads (They are non-managing directors).
- For all intensive purposes, departments and companies act the same way forming a tree structure. A sub-company refers to a department.
- Companies have a bank account.
- Companies may allocate funds to their sub-companies.
- Companies may specify how much of their income is automatically distributed to their sub-companies.
- Directors of companies may create new departments if there is at least one person in the company that can be allocated as its head.
- The director of a company has full permission to manage the sub-companies as if they were a director of the sub-company.
- The following companies are created at the start of the game and are fixed (cannot be renamed), representing the current departments:
  - Nanotrasen (**Captain**, Lawyer)
    - Science Department (**Research Director**, Scientist, Roboticist, Exploration Crew)
    - Management Department (**Head of Personnel**, Janitor, Curator, Chaplain, Clown, ~~Mime~~)
  - Watabe Shipping (**Quartermaster**, Cargo Technician, Shaft Miner)
  - Lager-Fein Electric (**Chief Engineer**, Station Engineer, Atmospheric Technician)
  - AuriHealth PLC (**Chief Medical Doctor**, Medical Doctor, Chemist, Surgeon, Geneticist, Paramedic)
  - Garrison Private Security (**Head of Security**, Warden, Security Officer, Deputy, Brig Physician)
- The following jobs automatically create a new department. One random member is made to be its director:
  - Bar
  - Kitchen
  - Botany
- Assistants spawn without being allocated to any company.
- Directors can appoint new directors if more than half of the existing directors approve.
- If there is no director to a company, one person will automatically be made the accountant.
- Accountants can view and manage payments, but cannot change company info.

## Companies House

- Players can request to create a company, which requires at least 500 credits.
- The HOP is required to approve/reject company creation.
- Change of name, Change of directors, Dissolution, Creation must be approved and stamped by the HOP before the form is filed into a computer which updates the records.

## Payments and Expenses

- The Captain can specify tax on the income made by crew as well as companies.
- A new payment management app is added which allows any managing companies to be managed.
- Individuals or companies can create bills which can be allocated to an individual or a company.
- Bills can be one-time which send a notification on payment.
- Bills can be recurring/automated.
- Bills have a name, a description, an amount, who they are paid by and who they are owed to.

## Default Bills

- Medical Insurance (Crew -> Medical)
- Power Bill (Companies -> Engineering)
  - Generated every 10 minutes, with 5 minutes to be paid
  - Starts as being set to auto-pay
  - Calculated based on the amount of power a department uses
  - New junctions are added which subdivide the power grid. This lets engineering see how much power each part of the station is using, as well as remotely toggle which areas are receiving power.
  - A departments junction is cut off if the bill is not paid in time.
- Station Tax (Companies -> Nanotrasen)
  - Generated every 10 minutes, with 5 minutes to be paid
  - Profits-Expenses multiplied by a fixed tax percentage
- Security Payment (Nanotrasen -> Security)
  - Automatically paid every 10 minutes.
  - Captain sets how much money the security department gets.
  - Should be noted that the captain can add a new automated payment to pay any department they want if they need funds.

## Tax Tracking

- Bank accounts keep a record of their transactions.
- Companies have a tax history, which records incomes and expenses.
- The HOP has a computer which compares the bank account over time with registered incomes and expenses.