# Organization

---

## Overview

The **Organization** table represents a single tenant (client) using the Business Networking SaaS platform.

Every business record within the system belongs to an Organization, making it the foundation of the multi-tenant architecture.

---

## Purpose

- Represents a customer using the SaaS
- Provides tenant isolation
- Stores organization branding and configuration
- Acts as the parent entity for all business modules

---

## Fields

| Field | Type | Required | Description |
|--------|------|----------|-------------|
| id | UUID | ✅ | Primary key |
| name | String | ✅ | Organization name |
| slug | String | ✅ | Unique URL identifier |
| description | Text | ❌ | Organization description |
| logoUrl | String | ❌ | Logo URL |
| primaryColor | String | ❌ | Primary branding color |
| secondaryColor | String | ❌ | Secondary branding color |
| email | String | ✅ | Official email address |
| phone | String | ❌ | Contact number |
| website | String | ❌ | Website URL |
| address | String | ❌ | Street address |
| city | String | ❌ | City |
| state | String | ❌ | State / Province |
| country | String | ❌ | Country |
| postalCode | String | ❌ | Postal Code |
| timezone | String | ✅ | Default timezone |
| currency | String | ✅ | Default currency |
| status | Enum | ✅ | Active, Suspended, Archived |
| subscriptionPlan | Enum | ✅ | Subscription plan |
| createdAt | DateTime | ✅ | Creation timestamp |
| updatedAt | DateTime | ✅ | Last update timestamp |

---

## Relationships

| Relationship | Type |
|--------------|------|
| Organization → OrganizationUser | One-to-Many |
| Organization → Chapter | One-to-Many |
| Organization → Meeting | One-to-Many |
| Organization → Visitor | One-to-Many |
| Organization → Attendance | One-to-Many |
| Organization → Referral | One-to-Many |
| Organization → Finance | One-to-Many |
| Organization → Notification | One-to-Many |

---

## Business Rules

- Every business record must belong to an Organization.
- Organizations cannot access each other's data.
- Slug must be unique.
- Email must be unique.
- Status determines whether the organization can access the system.

---

## Example Record

| Field | Value |
|--------|-------|
| id | org_001 |
| name | Iyibh Business Network |
| slug | iyibh-business-network |
| email | info@iyibh.com |
| status | Active |
| subscriptionPlan | Enterprise |

---

## Future Modules

This table will be referenced by:

- Chapters
- Members
- Meetings
- Attendance
- Visitors
- Referrals
- Finance
- Reports
- Notifications
- Settings