# Data Schema – SCH-01 Parent Helpdesk Agent (Day 3)

All data is synthetic. No real people or personal information is included.

## 1. Tables

### Table 1: schools

Stores basic school information.

| Field | Type | Example | Notes |
|---|---|---|---|
| school_id | text | SCH001 | Primary key |
| school_name | text | Sunrise Public School | Fake school name |
| city | text | Hyderabad | School city |
| contact_email | text | info@example.com | Demo email |
| contact_phone | text | 9000000001 | Fake phone number |

### Table 2: school_circulars

Stores school announcements, holidays, timings and rules.

| Field | Type | Example | Notes |
|---|---|---|---|
| circular_id | text | CIR001 | Primary key |
| school_id | text | SCH001 | References schools |
| title | text | Summer Holidays | Circular title |
| category | text | holiday | holiday, timing, announcement, rule |
| content | text | School will remain closed for summer holidays. | Circular information |
| language | text | English | English, Telugu or Hindi |
| published_date | date | 2026-12-01 | Publication date |

### Table 3: fee_information

Stores general school fee details.

| Field | Type | Example | Notes |
|---|---|---|---|
| fee_id | text | FEE001 | Primary key |
| school_id | text | SCH001 | References schools |
| fee_type | text | Tuition Fee | Type of fee |
| amount_inr | integer | 12500 | Amount in rupees |
| due_date | date | 2027-01-10 | Payment due date |
| academic_year | text | 2026-2027 | Academic year |

### Table 4: frequently_asked_questions

Stores common questions and answers in multiple languages.

| Field | Type | Example | Notes |
|---|---|---|---|
| faq_id | text | FAQ001 | Primary key |
| school_id | text | SCH001 | References schools |
| question | text | What are the school timings? | Sample question |
| answer | text | School timings are 9 AM to 4 PM. | Approved answer |
| language | text | English | English, Telugu or Hindi |
| category | text | timings | Question category |

## 2. Sample Rows

### schools

| school_id | school_name | city |
|---|---|---|
| SCH001 | Sunrise Public School | Hyderabad |
| SCH002 | Green Valley School | Vijayawada |
| SCH003 | Bright Future Academy | Warangal |

### school_circulars

| circular_id | school_id | title | category |
|---|---|---|---|
| CIR001 | SCH001 | Summer Holidays | holiday |
| CIR002 | SCH001 | School Timings Update | timing |
| CIR003 | SCH002 | Annual Day Announcement | announcement |

### fee_information

| fee_id | school_id | fee_type | amount_inr |
|---|---|---|---|
| FEE001 | SCH001 | Tuition Fee | 12500 |
| FEE002 | SCH001 | Transport Fee | 5000 |
| FEE003 | SCH002 | Tuition Fee | 15000 |

### frequently_asked_questions

| faq_id | school_id | question | language |
|---|---|---|---|
| FAQ001 | SCH001 | What are the school timings? | English |
| FAQ002 | SCH001 | When are summer holidays? | Telugu |
| FAQ003 | SCH002 | What is the fee due date? | Hindi |

## 3. How Tables Connect

- `school_circulars.school_id` → `schools.school_id`
- `fee_information.school_id` → `schools.school_id`
- `frequently_asked_questions.school_id` → `schools.school_id`

Each school can have multiple circulars, fee records and FAQs.

## 4. Data Safety

- All records are synthetic examples.
- No real student or parent information is stored.
- School information is used only for demonstrating the helpdesk agent.
- The agent should answer only from approved school information.
- If information is unavailable, the agent should not invent an answer.