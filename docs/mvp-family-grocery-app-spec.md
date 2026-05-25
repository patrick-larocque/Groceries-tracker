# MVP Spec: Family Grocery + Budget App

## Product Goal

Build a shared household app for managing grocery lists, budget tracking, item requests, and spending visibility across web and mobile.

## Confirmed Direction

- Platforms: web + mobile
- Households: shared family space
- Roles: admin, family member, and limited/kid users
- Requests: auto-add to the grocery list
- Budget cadence: weekly household budget
- Offline support: yes, with sync later

## MVP Scope

### Must Have

- Household account setup
- Admin and family member authentication
- Grocery list creation and editing
- Quick item add, complete, edit, and remove
- Item categories
- Family request submission
- Auto-added requests on the main grocery list
- Weekly budget setup
- Expense entry tracking
- Remaining balance view
- Basic household activity history
- Responsive web and mobile-first UI
- Offline creation/edit support with later sync

### Should Have

- Limited user role for children or request-only users
- Category filters and sorting
- Request history
- Budget alerts when nearing limit
- Simple admin controls for household members

### Could Have Later

- Receipt scanning
- Barcode scanning
- Push notifications
- Advanced reports and charts
- Recurring grocery templates
- Multiple households per user

## Primary User Stories

### Admin

- As an admin, I can create a household and invite family members.
- As an admin, I can set the weekly grocery budget.
- As an admin, I can see the current balance and recent spending.
- As an admin, I can manage categories and household members.

### Family Member

- As a family member, I can add grocery requests.
- As a family member, I can view the shared grocery list.
- As a family member, I can see what is already covered and what still needs attention.

### Limited User

- As a limited user, I can submit requests without full admin privileges.
- As a limited user, I can only access what the household allows.

## Core Workflows

### Grocery Request Flow

1. Family member submits a request.
2. Request is automatically added to the shared grocery list.
3. Admin and family members can see it immediately.
4. The request can later be marked complete, removed, or converted into a purchase record.

### Budget Flow

1. Admin sets a weekly budget for the household.
2. Expenses are recorded as items are purchased.
3. The app calculates the remaining balance.
4. The household can view budget status at a glance.

### Category Flow

1. Admin defines categories such as produce, dairy, pantry, cleaning, or household supplies.
2. Items are assigned to categories.
3. Users filter and review the list by category.

## Data Model Draft

### Household

- id
- name
- budgetAmount
- budgetPeriod
- createdAt
- updatedAt

### User

- id
- householdId
- name
- email or login identifier
- role
- status
- createdAt
- updatedAt

### GroceryItem

- id
- householdId
- categoryId
- requestedByUserId
- assignedToUserId optional
- name
- quantity
- status
- sourceType
- createdAt
- updatedAt

### Category

- id
- householdId
- name
- color or icon optional
- order

### Expense

- id
- householdId
- categoryId optional
- enteredByUserId
- itemName
- amount
- date
- notes optional

### Budget

- id
- householdId
- periodStart
- periodEnd
- budgetAmount
- spentAmount
- remainingAmount

### ActivityLog

- id
- householdId
- actorUserId
- actionType
- targetType
- targetId
- createdAt

## Suggested MVP Tech Stack

### Client

- Web app first with responsive design
- Shared UI code for later mobile expansion
- State management that supports offline caching and sync

### Backend

- API server with auth, household membership, and item sync
- Relational database for users, budgets, items, categories, and activity logs
- Background jobs for sync, notifications, and future budget reminders

### Why This Shape

- A shared household app needs strong consistency for budgets and balances.
- A relational model fits members, items, categories, and expenses well.
- Offline support requires a sync-aware client from the start.

## Non-Functional Requirements

- Fast item entry on mobile
- Accessible shared household UI
- Role-based authorization
- Data integrity for budget and expense records
- Conflict handling for concurrent edits
- Auditability for money-related changes

## Implementation Order

1. Household and authentication model
2. Grocery list and categories
3. Request flow and shared list updates
4. Budget and expense tracking
5. Balance view and activity history
6. Offline sync layer
7. Mobile app packaging

## Open Decisions Still Worth Confirming

- Should requests auto-add with no admin review, or still allow later moderation?
- Should kids be able to view only, or also create requests?
- Should the budget reset automatically every week on a fixed day?
- Should the balance be based on actual expenses only, or planned items too?

## Next Step

Turn this into a technical architecture plan with the exact stack, database schema, and API surfaces.
