# Learning Practice 9: Enhancing Testing with Large Language Models

**Application:** North Vacation Booking  
**Scope:** Test-design exercise based on the requirements in the supplied `Readmd.md`.  
**Status:** Draft for student review. These are designed test cases, **not evidence of executed tests**.

> **Academic honesty note:** The initial "own ideas" below are suggested starting points prepared with AI assistance, not a record of ideas the student independently wrote before using an LLM. The student should replace/adapt this section with their genuinely independent ideas, review every decision and reflection, and keep the AI disclosure accurate.

## Requirements used

1. A reservation must be between **1 and 31 nights**, inclusive.
2. A reservation must include **1 to 12 guests**, inclusive.
3. Base cost is **$200 per night**.
4. Every valid booking has a **one-time $50 cleaning fee**.
5. **Each guest above five** costs **$25 for each night**.
6. Check-in must be **before** checkout.
7. Checkout date is **not** a booked night.
8. Every requested night must be **available**.
9. Invalid booking details cause an **error**.
10. Unavailable booked dates cause an **unavailable error**.

**Expected total for valid booking:** `nights × ($200 + max(guests − 5, 0) × $25) + $50`.

All sample dates below are hypothetical and assume availability only when explicitly stated. The requirements do not specify exact error wording, tax, payment, authentication, or how the UI displays confirmation.

## Step 1 — Suggested initial test ideas (student must personalize)

| Requirement | Input or action | Expected result |
|---|---|---|
| Minimum stay | Check in 2027-03-01; check out 2027-03-02; 1 guest; nights available | Valid 1-night booking; total $250. |
| Maximum stay | Check in 2027-03-01; check out 2027-04-01; 5 guests; nights available | Valid 31-night booking; total $6,250. |
| Guest cap | 13 guests for 2 available nights | Invalid booking error; reservation not accepted. |
| Extra guest fee | 7 guests for 3 available nights | Base $600 + guest fees $150 + cleaning $50 = $800. |
| Check-in order | Check in 2027-04-05; check out 2027-04-04 | Invalid booking error. |
| Availability | Ask for a stay that includes a night known to be unavailable | Unavailable error; reservation not accepted. |

These are draft ideas supplied by AI. Do not label them independently human-generated unless you actually produced them independently.

## Step 2 — General prompt and complete AI response

**Exact prompt sent to the LLM:**

```text
Create tests for a vacation booking application.
```

**AI response (generated for this exercise):**

1. Verify that a customer can create a booking with valid dates.
2. Verify that invalid dates are rejected.
3. Verify that a booking for too many guests is rejected.
4. Verify that a customer can cancel a booking.
5. Verify that the total booking cost is calculated correctly.
6. Verify that a customer receives an email confirmation.
7. Verify that a customer cannot book dates that are already taken.
8. Verify that the booking application works on mobile devices.

**Evaluation of general response:**

| AI-generated idea | Classification | Explanation |
|---|---|---|
| Valid dates | Vague but useful | Doesn't define dates, stay length, guest count, availability, or expected total. |
| Invalid dates | Vague but useful | Does not specify whether equal/reversed dates or 0/32-night stays are tested. |
| Too many guests | Vague but useful | Correct category, but does not identify the 12-guest maximum. |
| Cancel booking | Unsupported | Cancellation is not described in the requirements. |
| Total cost | Vague but useful | Doesn't specify $200/night, the cleaning fee, or extra-guest fees. |
| Email confirmation | Unsupported | No email requirement exists. |
| Already-booked dates | Useful but incomplete | Availability is required, but exact unavailable error expectation is missing. |
| Mobile devices | Unsupported | No mobile device requirement is specified. |

**Missed requirements:** 1-night and 31-night boundaries; 1 and 12 guest boundaries; $50 one-time cleaning fee; $25 per extra guest above five per night; exclusion of checkout date; precise invalid-versus-unavailable error categories.

## Step 3 — Contextual prompt and complete AI response

**Contextual prompt sent to the LLM:**

```text
Act as a software test-design assistant. I am the tester and will independently verify and decide which of your ideas to accept.

Task: Create exactly 10 distinct black-box test ideas for North Vacation Booking. Use boundary-value analysis, equivalence partitioning, negative testing, price calculation, and availability-risk testing.

Requirements:
- A reservation must be between 1 and 31 nights.
- A reservation must have between 1 and 12 guests.
- Each reserved night costs $200.
- Each valid booking adds a one-time $50 cleaning fee.
- Each guest above five adds $25 per night.
- Check-in must occur before checkout.
- Checkout day does not count as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

For each idea supply: ID, requirement, preconditions (especially date availability), exact dates and guest numbers, input/action, numeric expected price for valid bookings or the expected type of error for invalid bookings, and a testing technique.

Use hypothetical dates in March/April 2027 and say which dates are assumed available or unavailable. Do not invent unsupported requirements, user interface details, exact error message text, cancellation rules, payment behavior, taxes, or email notifications. Flag anything not specified.
```

**AI response (10 ideas):**

| AI ID | Requirement / technique | Preconditions | Input/action | Expected result |
|---|---|---|---|---|
| AI-01 | Minimum stay / boundary | March 1 night available | 2027-03-01 to 2027-03-02; 1 guest | Valid; 1 night × $200 + $50 = **$250**. |
| AI-02 | Maximum stay / boundary | Entire March available | 2027-03-01 to 2027-04-01; 5 guests | Valid; 31 × $200 + $50 = **$6,250**. |
| AI-03 | Over max nights / negative boundary | All dates available | 2027-03-01 to 2027-04-02; 2 guests | Invalid booking error (32 nights). |
| AI-04 | Guest upper bound / boundary | March 1–3 available | 2027-03-01 to 2027-03-04; 12 guests | Valid; 3 × ($200 + 7 × $25) + $50 = **$1,175**. |
| AI-05 | Over guest cap / negative | March 1–2 available | 2027-03-01 to 2027-03-03; 13 guests | Invalid booking error. |
| AI-06 | Extra guest threshold / boundary | March 1–2 available | Two separate 2-night bookings: 5 guests and 6 guests | 5 guests: **$450**; 6 guests: **$500**. |
| AI-07 | Checkout excluded / date count | March 10–11 available | 2027-03-10 to 2027-03-12; 2 guests | Exactly 2 nights; **$450**, not 3 nights. |
| AI-08 | Same check-in/out / negative | Date availability irrelevant | 2027-03-10 to 2027-03-10; 2 guests | Invalid booking error; zero nights. |
| AI-09 | Dates reversed / negative | Date availability irrelevant | 2027-03-11 to 2027-03-10; 2 guests | Invalid booking error. |
| AI-10 | Unavailable night / negative | 2027-03-11 unavailable; March 10 available | 2027-03-10 to 2027-03-12; 2 guests | Unavailable error; booking not accepted. |

**AI limitations flagged:** Actual database availability, UI controls, literal error wording, and whether the app implements these business rules are not established by the requirements. These ideas must be validated against the product and confirmed test data before execution.

## Step 4 — Review the contextual response (proposed judgments; student to verify)

| AI idea | Decision | Reason | Required correction |
|---|---|---|---|
| AI-01 | Accept | Correct 1-night boundary, $250 total. | Confirm March 1 availability in test data. |
| AI-02 | Accept | March 1 to April 1 is 31 nights; $6,250 correct. | Confirm every night available. |
| AI-03 | Accept | March 1 to April 2 is 32 nights, outside limit. | Verify invalid error category; do not assume exact text. |
| AI-04 | Accept | 12 guests allowed; 7 extra guests × $25 × 3 nights = $525; $600 + $525 + $50 = $1,175. | Confirm availability. |
| AI-05 | Accept | 13 exceeds 12-guest cap. | Verify invalid error category. |
| AI-06 | Revise | Using two bookings could introduce an availability conflict if the first reserves the dates. | Use separate/reset test fixtures for each price comparison. |
| AI-07 | Accept | Checkout not counted; total is $450. | Verify nights available. |
| AI-08 | Accept | Identical dates give zero nights. | No correction. |
| AI-09 | Accept | Checkout earlier than check-in is invalid. | No correction. |
| AI-10 | Revise | The unavailable-date test assumes a fixture not proven to exist. | Seed/control March 11 as unavailable before running, then verify the unavailable error. |

**Coverage check:** These ten ideas cover core length, guests, prices, dates, availability, and invalid errors. They do not explicitly test a **0 guest** boundary; add it in the final set. Test results cannot be claimed without executing the application.

## Step 5 — Comparing prompts

The **contextual prompt** produced more useful tests because it supplied exact rules, boundaries, prices, and output fields. The general response was mostly broad suggestions with no numbers or defined expected results. Adding requirements made it possible to calculate $250, $450, $500, $1,175, and $6,250 and identify invalid and unavailable errors.

A weakness of the general response was that it **invented email confirmation and cancellation**. A weakness remaining in the contextual response is that its availability assumptions need controlled test data before execution.

An AI-suggested test worth adding was checking **5 versus 6 guests**, where the extra-person fee begins. One useful test from the initial draft that the contextual response did not include directly was a **7-guest, 3-night stay totaling $800**.

## Step 6 — Final reviewed test-case drafts

**General preconditions:** An accessible North Vacation Booking test environment with controllable availability. For cases expected to succeed, mark all requested nights available. Every test is independent: reset or use fresh booking test data before the next case. Confirm actual product behaviors before marking a case passed. An expected error is a *type*, not a claim about literal UI wording.

| Test case ID | Requirement | Preconditions | Inputs or actions | Expected result | Source |
|---|---|---|---|---|---|
| TC-01 | At least 1 night; basic price; cleaning fee | March 1 available | 2027-03-01 to 2027-03-02; 1 guest | Valid booking for 1 night; **$250** total | AI-generated and verified |
| TC-02 | At most 31 nights | All of March available | 2027-03-01 to 2027-04-01; 5 guests | Valid 31-night booking; **$6,250** | AI-generated and verified |
| TC-03 | Maximum 31 nights | Availability not material | 2027-03-01 to 2027-04-02; 2 guests | Invalid booking error for 32 nights; no accepted reservation | AI-generated and verified |
| TC-04 | Maximum 12 guests; per-extra-guest pricing | March 1–3 available | 2027-03-01 to 2027-03-04; 12 guests | Valid; **$1,175** | AI-generated and verified |
| TC-05 | More than 12 guests invalid | Availability not material | 2027-03-01 to 2027-03-03; 13 guests | Invalid booking error; no accepted reservation | AI-generated and verified |
| TC-06 | Extra guest fee starts above 5 | Two separate clean fixtures; March 1–2 available in both | Case A: 5 guests, 2027-03-01 to 2027-03-03. Reset fixture. Case B: same dates, 6 guests | Case A **$450**; Case B **$500** (extra $25 per night) | AI-generated and revised |
| TC-07 | Checkout day is excluded | March 10–11 available | 2027-03-10 to 2027-03-12; 2 guests | Valid, **2 nights**; **$450**, not $650 | AI-generated and verified |
| TC-08 | Check-in strictly before checkout | Availability not material | 2027-03-10 to 2027-03-10; 2 guests | Invalid booking error; no accepted reservation | AI-generated and verified |
| TC-09 | Check-in strictly before checkout | Availability not material | 2027-03-11 to 2027-03-10; 2 guests | Invalid booking error; no accepted reservation | AI-generated and verified |
| TC-10 | Every night must be available | Seed March 11 unavailable, March 10 available | 2027-03-10 to 2027-03-12; 2 guests | **Unavailable error**; no accepted reservation | AI-generated and revised |
| TC-11 | At least 1 guest | Availability not material | 2027-03-01 to 2027-03-02; **0 guests** | Invalid booking error; no accepted reservation | AI-generated and revised |
| TC-12 | All dates available, 7-guest price | March 1–3 available | 2027-03-01 to 2027-03-04; **7 guests** | Valid; 3 × ($200 + 2 × $25) + $50 = **$800** | AI-generated and revised |

**Source integrity:** Since these cases were drafted with an LLM in this conversation, none are represented as independently human-generated. The “verified” label means the expected results were checked against the written requirements and arithmetic, *not* that the software was executed. Student review is still required.

## Step 7 — Reflection draft (edit to reflect your actual work)

**1. What did the LLM help you complete more quickly?**  
The LLM helped me organize testing ideas into tables and think of boundary cases. It also helped calculate the expected reservation prices.

**2. What information did the LLM misunderstand, overlook, or invent?**  
The general answer suggested cancellation and email confirmation even though those were not in the requirements. It also left out the exact fee amounts and guest limits.

**3. What knowledge did you need to evaluate its response?**  
I needed to understand boundary testing, count the nights correctly, check the price formula, and separate invalid booking errors from unavailable date errors.

**4. What could happen if a tester used the response without reviewing it?**  
They could test features that do not exist, miss important limits, or report a correct price as a bug. That would waste time and make the test report unreliable.

**5. Which testing decisions should remain the responsibility of the tester?**  
The tester should decide which requirements matter, confirm the test inputs, check the expected results, review AI mistakes, and decide whether a real test passed or failed.

## Submission / verification checklist

- [ ] Replace the proposed Step 1 entries with ideas you personally created before AI use (or clearly disclose if that was not done).
- [ ] Read the actual general/contextual AI responses and check the Step 4 decisions.
- [ ] Review and edit the Step 7 reflection so it describes your own work.
- [ ] Keep test-design results distinct from test execution.
- [ ] Confirm the repository is public.
- [ ] Submit the repository URL in Canvas.

## AI transparency

ChatGPT (an LLM) generated the example responses and helped draft the evaluation, test cases, calculations, and reflection. The instructor's requirements came from the provided starter ZIP. Human review and any real test execution are not claimed to have happened.
