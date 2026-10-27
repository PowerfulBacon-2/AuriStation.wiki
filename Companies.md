# Companies Design

## Company Datum & Actions

- `/datum/job` - Defines the job that a person starts with along with which company that job reports to. Applies only at roundstart.
- Players can belong to multiple companies.
- Players can create companies.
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

## Companies House

- Players can request to create a company, which requires at least 500 credits.
- The HOP is required to approve/reject company creation.
- Change of name, Change of directors, Dissolution, Creation must be approved and stamped by the HOP before the form is filed into a computer which updates the records.