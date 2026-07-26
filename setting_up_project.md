# CRM System - Project Brainstorming

> Goal: Understand the business before writing any code.

---

# 1. What is a CRM?

## Answer

A CRM (Customer Relationship Management) system is software that helps businesses manage potential customers, existing customers, sales activities, follow-ups, meetings, and business relationships from one centralized platform.

Instead of storing information in Excel sheets, notebooks, or WhatsApp chats, every customer interaction is recorded inside the CRM.

---

# 2. What problem does this CRM solve?

## Answer

Without a CRM:

- Customer information gets lost.
- Sales representatives forget follow-ups.
- Managers cannot track team performance.
- Leads are never contacted again.
- Sales pipeline becomes difficult to manage.
- Business loses revenue.

With a CRM:

- Everything stays organized.
- Every interaction is recorded.
- Managers know the status of every deal.
- Sales team works more efficiently.

---

# 3. Who will use this software?

## User Roles

### Sales Representative

Responsibilities

- Create new leads
- Contact customers
- Schedule follow-ups
- Update lead status
- Add meeting notes
- Create deals

Permissions

- View assigned leads
- Edit own leads
- Cannot delete company data
- Cannot manage users

---

### Sales Manager

Responsibilities

- Assign leads
- Monitor team performance
- View analytics
- Approve deals
- Track revenue
- Manage pipeline

Permissions

- View every lead
- Assign/Reassign leads
- View reports
- Manage users

---

# 4. What is the business workflow?

Writing the complete lifecycle of a customer.

Example(from chatgpt)

Unknown Person

↓

Lead Created

↓

Sales Representative Assigned

↓

Call / Email / Meeting

↓

Lead Qualified

↓

Deal Created

↓

Negotiation

↓

Deal Won

↓

Customer Created

↓

Customer Support

---

# 5. What should happen after login?

## Sales Representative Dashboard

Show

- Today's Tasks
- New Leads
- Upcoming Meetings
- Follow-ups
- Deals in Progress
- Personal Statistics

---

## Sales Manager Dashboard

Show

- Team Performance
- Revenue
- Pipeline Overview
- Employee Statistics
- Recently Created Leads
- Conversion Rate
- Notifications

---

# 6. What are the main entities?

List every important object.

- User
- Lead
- Customer
- Deal
- Task
- Activity
- Meeting
- Note
- Attachment
- Notification

(Add or remove later.)

---

# 7. Lead Lifecycle

Question:

What happens to a lead after it is created?

Possible Flow

New

↓

Contacted

↓

Qualified

↓

Proposal Sent

↓

Negotiation

↓

Won

↓

Converted into Customer

OR

Lost

---

# 8. What information should every Lead contain?

Example

- First Name
- Last Name
- Company
- Email
- Phone
- Lead Source
- Status
- Assigned Representative
- Created Date
- Updated Date

(Add more later.)

---

# 9. Customer Lifecycle

Question

How is a Customer different from a Lead?

What additional information should be stored?

Examples

- Purchase History
- Current Plan
- Renewal Date
- Total Revenue
- Customer Since
- Support Tickets

---

# 10. Activity Timeline

Every important action should be recorded.

Examples

- Lead Created

- Phone Call

- Email Sent

- Meeting Scheduled

- Note Added

- Status Changed

- Deal Won

Question:

Why is keeping activity history important?

---

# 11. Dashboard Analytics

What should the system calculate automatically?

Ideas

- Total Leads
- Total Customers
- Total Revenue
- Conversion Rate
- Monthly Sales
- Deals Won
- Deals Lost
- Average Deal Size
- Sales by Employee

---

# 12. Notifications

Examples

Reminder:

Call Rahul tomorrow at 11 AM

Meeting starts in 30 minutes

Lead hasn't been contacted in 5 days

Deal closing date is today

---

# 13. Search & Filters

Users should be able to search by

- Name
- Company
- Email
- Phone

Filters

- Status
- Assigned Employee
- Date
- Deal Stage
- Lead Source

---

# 14. Reports

Possible Reports

Sales Report

Lead Conversion Report

Employee Performance

Revenue Report

Monthly Growth

Pipeline Report

---

# 15. Business Rules

Examples

A Lead cannot become a Customer without a Won Deal.

Every Lead must have an Assigned Sales Representative.

Every Activity belongs to one Lead.

Managers can view all leads.

Sales Representatives can only edit their own leads.

Converted Leads are never deleted.

---

# 16. Questions to Research

- What is a Lead?
  ans: A potential customer who has shown interest but hasn't purchaset yet. Business want to convert leads into paying customers. A `lead` table/collection with contact details, status,assigned salesperson and timestamps.
- What is a Customer?
  ans: A person who has bought the service. It matters as customers generate the revenue of the business and they provide the information that how many active users of our software. A `customer` table/collection with customer details, status,assigned salesperson and timestamps.
- What is a Deal?
  ans: A potential sale that being track through CRM system, deals are basically contacting the leads to convice them to buy our product. A `deal` table/collection with deal details, status,assigned salesperson and timestamps.
- What is a Pipeline?
  ans: A visual representation of the sales process.
- What is a Follow-up?
  ans: A reminder to contact a lead or customer.
- What is a Conversion Rate?
  ans: The percentage of leads that become customers.
- What is Revenue?
  ans: The amount of money that is generated from sales.
- What is Opportunity?
  ans: A potential sale that is being tracked through the sales process.
- What is Lead Source?
  ans: The origin of a lead, such as a website form, phone call, or trade show.
- What is CRM Pipeline?
  ans: A visual representation of the sales process.
