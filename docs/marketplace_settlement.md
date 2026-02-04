# Marketplace Settlement

## Purpose
Settlement represents cash received from marketplace platforms
for multiple previously shipped sales invoices.

## Actors
- User (internal staff)
- Marketplace platform
- Bank account

## Status Flow
SALES:
- SHIPMENT → PAID

SETTLEMENT:
- DRAFT → POSTED

## Business Rules
- Sales can be assigned to only one settlement
- Settlement in DRAFT can be rolled back
- Settlement in POSTED is immutable

## Posting Moment
Journal entries are created when:
- User clicks POST on settlement
- Status changes from DRAFT → POSTED
