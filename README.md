# Joyflow · QA Analyst

**Brussels, Belgium** · Functional testing · Regression testing · API testing

I’ve spent over two years testing digital public services. I turn business rules into test cases in **TestRail**, check APIs with **Postman** and document reproducible defects in **Redmine**.

## Joyflow

Joyflow is my personal project for exploring AI and test automation. I’m learning **Playwright and TypeScript** and experimenting with ways to review AI-generated test cases for missing boundaries and duplicate scenarios.

## Test design sample · Booking a workshop

> Illustrative rule — A booking accepts 1 to 5 seats per person, up to the number of seats remaining. Rejected requests must leave availability unchanged.

Each test starts with fresh data.

| Seats left | Requested | Expected result |
| ---: | ---: | --- |
| 8 | 0 | Reject · 8 left |
| 8 | 1 | Accept · 7 left |
| 8 | 5 | Accept · 3 left |
| 8 | 6 | Reject · 8 left |
| 3 | 3 | Accept · sold out |
| 3 | 4 | Reject · 3 left |

**What I’d test next** — Two people try to reserve the last seat at the same time. I’d check both API responses, then verify that exactly one booking exists and availability is zero.
