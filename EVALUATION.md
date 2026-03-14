# Duke Energy Home Assistant Integration Evaluation

This document evaluates the existing `aiodukeenergy` library and outlines what can be done to better connect Home Assistant to Duke Energy for pulling data and analytics regarding energy, gas, and pricing/billing.

## 1. Gas Usage

**Current Codebase Status:**
- The `get_meters` function in `src/aiodukeenergy/dukeenergy.py` iterates over all meters found in the `account["details"]["meterInfo"]` array, returned by the `/account-details-v2` API endpoint.
- It maps the meters to their serial numbers and saves their `serviceType` property directly from the API response payload.
- In `get_energy_usage`, the API call to `/account/usage/graph` uses `meter["serviceType"]` as part of the query payload (`"serviceType": meter["serviceType"]`).

**Evaluation & Next Steps:**
- Since the library relies on the `meterInfo` array and dynamic `serviceType` mapping, gas meters are likely already discovered and exposed if Duke Energy returns them in the same array as electric meters.
- The `get_energy_usage` API call natively injects the gas meter's `"serviceType"` (e.g., `"GAS"`), which suggests the API might natively support gas usage out of the box using the exact same code path.
- **Action Items:** We need a user with both electric and gas service via Duke Energy to test fetching data for their gas meters via `examples/browser_auth.py` and the Home Assistant integration. If the API behaves differently or returns usage differently for gas (e.g., different units), minor adjustments to the parsing logic in `get_energy_usage` may be necessary.

## 2. Pricing and Billing Analytics

**Current Codebase Status:**
- The library uses the endpoints `/account-list` and `/account-details-v2` to retrieve the user's account and meter details.
- The `get_accounts` function only maps basic account information to a dictionary and returns it, extracting nested fields for meters.
- There is currently no `get_billing` or `get_pricing` function implemented.

**Evaluation & Next Steps:**
- It is highly likely that `/account-details-v2` or another endpoint (e.g. `/account-list`) contains the user's current billing data, total amount due, and pricing tiers.
- Because we do not have a live sample of the full JSON payload for these endpoints, we cannot blindly extract the billing data.
- **Action Items:** We should intercept the traffic from the Duke Energy mobile app (using a proxy like Charles Proxy or HTTP Toolkit, or by modifying `_get_json` to log the raw payload and running `browser_auth.py`). Once the raw response format for `account-list` or `account-details-v2` is known, we can:
  1. Add a `get_billing` method to `DukeEnergy` to parse and return billing data (current balance, due date, etc.).
  2. Map these data points to new sensor entities within the Home Assistant integration, allowing users to track their energy costs alongside their usage.

## Summary

The `aiodukeenergy` library is built robustly using Duke Energy's Mobile API (v2). It may already inadvertently support gas usage due to dynamic parameter passing. Expanding the library to support pricing and billing analytics is straightforward but requires access to the raw API responses from users with active Duke Energy accounts.
