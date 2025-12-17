# WebDev Finance System

A practical finance system for web developers to track profit, cash flow,
and pricing decisions.

## Goal
- Avoid underpricing
- Track real profit (not fake revenue)
- Make safer business decisions

## Scope
- Solo web developer
- Client projects & own products
- Simple, not full accounting

## Architecture Decision

- Python is the source of truth for all financial logic.
- finance_model.xlsx is used for validation, simulation, and manual review.
- Spreadsheet does NOT contain business logic.
