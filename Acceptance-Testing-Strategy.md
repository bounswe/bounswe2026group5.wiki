## Requirements Review
## Acceptance Testing Strategy



## Data Strategy

Our project will use **fully synthetic data** for testing. We avoid using real user data due to privacy and ethical concerns, as mentor–mentee platforms may include sensitive personal information such as profiles, schedules, and interactions. 

We do not consider this a limitation, since from a system perspective, test data primarily acts as structured input to exercise functionality. Whether a mentor has 1 skill or 50, or whether a mentee searches for a specific topic, does not affect system correctness. However, to ensure meaningful testing, our synthetic data will still reflect realistic usage patterns.

---

### Data Population & Accumulation

We will generate synthetic data for:
- mentors and mentees,
- skills and expertise areas,
- biographies and interests,
- availability slots,
- bookings (various states),
- reviews and ratings.

---

### Methodologies

We will use the following methodologies:

- **Scenario-Based Generation:**  
  Data is created around realistic user flows (searching mentors, booking sessions, reviewing mentors).

- **Relational Consistency Modeling:**  
  All data respects relationships (e.g., bookings reference valid users and availability).

- **Domain-Constrained Randomization:**  
  Random data is limited to realistic domains (e.g., predefined skills in database, working hours, rating distributions).

- **Edge Case Injection:**  
  Includes cases such as empty profiles, no availability, fully booked mentors, and extreme ratings.

- **Lifecycle-Based Modeling:**  
  Data represents different stages (new users, active bookings, completed sessions).

- **Reproducible Generation:**  
  Seeded scripts ensure datasets can be recreated for consistent testing.

---

### Validation Strategy

We will validate the test data in two ways: technical correctness and realistic structure.

For technical correctness, we will check that:

- required fields are filled,
- user roles are valid,
- mentor and mentee profiles are correctly linked to users,
- availability slots have valid start and end times,
- bookings reference valid users and slots,
- unavailable or already-booked slots cannot be booked again,
- ratings stay within the allowed range.

For realism, we will check that:

- mentor skills match their biographies,
- mentee interests are plausible,
- availability slots resemble real work hours,
- ratings and reviews are not all perfect,
- the dataset includes both new and experienced mentors,
- the dataset includes incomplete, hidden, or low-activity profiles for edge-case testing.

---

### Summary

We use **fully synthetic but realistic data** to avoid ethical concerns while still enabling effective testing. By combining structured generation, realistic constraints, and validation, the dataset supports both functional correctness and realistic usage scenarios.

## Example Acceptance Tests