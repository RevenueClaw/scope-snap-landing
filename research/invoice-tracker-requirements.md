# Invoice & Payment Tracker for Freelancers
## Product Requirements Document (PRD)

**Target Price Point:** $10-50 one-time purchase  
**Target Users:** Freelancers, independent contractors, solo consultants  
**Product Type:** Lightweight web application (single-page app)

---

## 1. Executive Summary

### The Problem
Freelancers struggle with:
- **Tracking unpaid invoices** across multiple clients
- **Chasing late payments** without damaging client relationships  
- **Manual follow-ups** that get forgotten
- **Complex, expensive software** that requires monthly subscriptions
- **Over-featured tools** that require accounting knowledge

### The Solution
A lightweight, one-time-purchase invoice tracker with:
- Simple client and invoice management
- Automated payment follow-ups via email
- Visual payment status dashboard
- Configurable late fee calculations
- No monthly costs, no learning curve

---

## 2. Competitive Analysis

### Existing Solutions Comparison

| Feature | FreshBooks | Harvest | Wave | **This Product** |
|---------|------------|---------|------|------------------|
| **Starting Price** | $12.90/mo | ~$12/mo | Free (limited) | **$10-50 one-time** |
| **Invoice Follow-ups** | Premium only | Paid plans | Pro only | **Included** |
| **Late Fee Calculator** | Yes (setup complex) | No | No | **Simple & Built-in** |
| **Payment Dashboard** | Yes | Yes | Yes | **Yes (Simplified)** |
| **Transaction Fees** | 2.9% + $0.60 | Via Stripe | 2.9% + $0.60 | **None** |
| **Learning Curve** | Medium-High | Medium | Medium | **Low** |
| **Setup Time** | 30+ min | 20+ min | 15+ min | **5 min** |

### Key Weaknesses of Existing Solutions

1. **FreshBooks**
   - Monthly subscription ($12.90-$50+/mo)
   - Transaction fees on payments
   - Complex interface with features freelancers don't need
   - Late payment reminders require Premium plan

2. **Harvest**
   - Focused on time tracking, invoicing is secondary
   - No late fee calculation
   - Per-seat pricing gets expensive quickly
   - Limited client management

3. **Wave**
   - Free tier is very limited (no automated reminders)
   - Pro plan is $19/mo
   - Payment processing approval required
   - Feature bloat for simple needs

### Market Gap
No affordable, simple, one-time-purchase solution exists for freelancers who just need:
- To track invoices and payments
- Automated gentle reminders
- Visual status at a glance
- Late fee calculations

---

## 3. User Workflows

### Workflow 1: First-Time Setup
1. User creates account (email/password)
2. Add business name and logo (optional)
3. Set default payment terms (Net 15/30/60)
4. Set default late fee (% or fixed)
5. Add first client
6. Create first invoice
7. **Total setup time: ~5 minutes**

### Workflow 2: Creating an Invoice
1. Select client (or create new)
2. Enter invoice number (auto-generated or custom)
3. Add line items (description, qty, rate)
4. Set due date
5. Add notes (optional)
6. Save → Status: "Sent"

### Workflow 3: Payment Follow-up
1. Dashboard shows overdue invoices
2. User clicks "Send Reminder"
3. System sends polite email to client
4. Invoice marked "Reminder Sent"
5. User can customize reminder schedule (7 days, 14 days, 30 days after due)

### Workflow 4: Recording Payment
1. User clicks "Mark Paid" on invoice
2. Optionally enters payment date (defaults to today)
3. Adds payment method (optional)
4. Invoice status changes to "Paid"

---

## 4. Feature Requirements

### 4.1 Core Features

#### Client Management
- Add/Edit/Delete clients
- Fields: Name, Email, Company, Phone, Address, Notes
- Client invoice history view
- Search and filter clients

#### Invoice Management
- Create/Edit/Delete invoices
- Auto-increment invoice numbers
- Line items: Description, Quantity, Rate, Total
- Tax calculation (optional %)
- Notes/Terms fields
- Status tracking: Draft → Sent → Viewed → Paid / Overdue

#### Payment Status Dashboard
- **Summary Cards:**
  - Total Outstanding (amount owed)
  - Overdue (past due date)
  - Due This Week
  - Paid This Month
- **Visual Timeline:**
  - List of all invoices sorted by due date
  - Color-coded status (Green=Paid, Yellow=Pending, Red=Overdue)
- **Quick Actions:**
  - Send invoice
  - Mark as paid
  - Send reminder
  - View details

#### Automated Follow-ups
- **Configurable reminder schedule:**
  - 1 day before due (optional)
  - 1 day after due
  - 7 days after due
  - 14 days after due
  - 30 days after due
- **Email templates (customizable):**
  - Friendly reminder
  - Payment due notice
  - Urgent/ final notice
- **Manual trigger:** One-click "Send Reminder" button
- **Tracking:** Log of all sent reminders per invoice

#### Late Fee Calculator
- **Configuration:**
  - Percentage-based (% of invoice total)
  - Fixed amount per day/week
  - One-time flat fee
- **Grace period:** Days after due date before late fees apply
- **Auto-calculation:** Late fees displayed on invoice
- **Toggle:** Enable/disable per invoice

### 4.2 Secondary Features

#### Reporting
- Monthly income summary
- Outstanding invoices report
- Client payment history
- Export to CSV

#### Settings
- Business profile (Name, Logo, Address)
- Default payment terms
- Default late fee rules
- Currency selection
- Email signature

#### Data Management
- Import/Export (JSON/CSV)
- Local storage (browser) + optional cloud sync
- PDF invoice generation

---

## 5. Technical Requirements

### Architecture
- **Type:** Single-page web application (SPA)
- **Storage:** LocalStorage + optional cloud backup
- **No server required** (runs entirely in browser)
- **Progressive Web App (PWA):** Works offline

### Technology Stack (Recommendation)
- **Frontend:** React or Vue.js
- **Styling:** Tailwind CSS
- **PDF Generation:** jsPDF or pdfmake
- **Email:** Integration with SMTP or third-party (SendGrid, Mailgun)
- **Hosting:** Static hosting (GitHub Pages, Netlify, Vercel)

### Data Model

```
Client {
  id: string
  name: string
  email: string
  company: string
  phone: string
  address: string
  notes: string
  createdAt: timestamp
}

Invoice {
  id: string
  number: string
  clientId: string
  status: 'draft' | 'sent' | 'viewed' | 'paid' | 'overdue'
  lineItems: Array<{description, quantity, rate, total}>
  subtotal: number
  tax: number
  taxRate: number
  total: number
  lateFee: number
  dueDate: date
  notes: string
  createdAt: timestamp
  paidAt: timestamp
}

Payment {
  id: string
  invoiceId: string
  amount: number
  date: date
  method: string
}

Reminder {
  id: string
  invoiceId: string
  sentAt: timestamp
  type: 'friendly' | 'due' | 'urgent'
}

Settings {
  businessName: string
  businessLogo: string
  businessAddress: string
  defaultTerms: string
  defaultTaxRate: number
  defaultLateFeePercent: number
  defaultGracePeriod: number
  currency: string
  emailTemplates: object
}
```

---

## 6. Pricing Strategy

### One-Time Purchase Tiers

| Tier | Price | Features |
|------|-------|----------|
| **Basic** | $19 | Clients, Invoices, Dashboard, Manual Reminders |
| **Pro** | $39 | + Automated Reminders, Late Fees, PDF Export, Reports |
| **Ultimate** | $49 | + Multi-business, Export/Import, Priority Support |

### Value Proposition
- **Pay once, own forever** (no monthly fees)
- **ROI:** Pays for itself in 2-3 months vs. FreshBooks/Harvest
- **No transaction fees** (saves 2.9%+ per payment)
- **Simple** - no accounting knowledge needed

---

## 7. Implementation Priority

### Phase 1: MVP (Basic - $19)
- [ ] Client CRUD
- [ ] Invoice CRUD with line items
- [ ] Dashboard with summary cards
- [ ] Status tracking (Draft/Sent/Paid)
- [ ] Manual "Send Reminder" button
- [ ] Local storage persistence

### Phase 2: Pro Features ($39)
- [ ] Automated email reminders (scheduled)
- [ ] Late fee calculator
- [ ] PDF invoice generation
- [ ] CSV export
- [ ] Basic reports (monthly summary)

### Phase 3: Ultimate ($49)
- [ ] Multi-business support
- [ ] Import/Export (JSON)
- [ ] Custom email templates
- [ ] Cloud backup (optional subscription)
- [ ] Client portal view

---

## 8. Success Metrics

- **Time to first invoice:** < 5 minutes
- **Reduce follow-up time:** 80% reduction in manual chasing
- **Payment speed:** 30% faster with automated reminders
- **Cost savings:** $200+/year vs. subscription alternatives

---

## 9. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Email deliverability | Use reputable SMTP service with tracking |
| Data loss | LocalStorage + Export feature |
| Competition | Focus on simplicity, not feature parity |
| Payment processing | Don't include (too complex), focus on tracking |

---

## 10. Future Enhancements (Post-Launch)

- Mobile app (iOS/Android)
- Recurring invoices
- Time tracking integration
- Estimate/quote management
- Client portal for invoice viewing
- Payment links (Stripe integration)

---

*Document Version: 1.0*  
*Created: 2026-03-22*  
*Target Market: Freelancers seeking simple, affordable invoice management*
