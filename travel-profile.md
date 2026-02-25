---
profile_version: "1.0"
last_updated: "YYYY-MM-DD"

# ── AIRLINES ──────────────────────────────────────────────────────────────────
airlines:
  - program: "United MileagePlus"
    account_number: ""          # FILL IN
    status_level: ""            # e.g., Silver, Gold, 1K
    miles_balance: 0            # FILL IN - current balance
    home_airport: ""            # FILL IN - 3-letter IATA code (e.g., ORD, JFK, LAX)
    preferred: true

  - program: "Delta SkyMiles"
    account_number: ""          # FILL IN
    status_level: ""            # e.g., Silver, Gold, Platinum, Diamond
    miles_balance: 0
    preferred: false

  - program: "American AAdvantage"
    account_number: ""          # FILL IN
    status_level: ""            # e.g., Gold, Platinum, Executive Platinum
    miles_balance: 0
    preferred: false

  - program: "Southwest Rapid Rewards"
    account_number: ""          # FILL IN
    status_level: ""            # e.g., A-List, A-List Preferred, Companion Pass
    points_balance: 0
    companion_pass: false
    preferred: false

# ── HOTELS ────────────────────────────────────────────────────────────────────
hotels:
  - program: "Marriott Bonvoy"
    account_number: ""          # FILL IN
    status_level: ""            # Silver | Gold | Platinum | Titanium | Ambassador
    points_balance: 0           # FILL IN - current balance
    preferred: true

  - program: "World of Hyatt"
    account_number: ""          # FILL IN
    status_level: ""            # Discoverist | Explorist | Globalist
    points_balance: 0
    preferred: false

  - program: "Hilton Honors"
    account_number: ""          # FILL IN
    status_level: ""            # Silver | Gold | Diamond
    points_balance: 0
    preferred: false

  - program: "IHG One Rewards"
    account_number: ""          # FILL IN
    status_level: ""            # Club | Silver Elite | Gold Elite | Platinum Elite | Diamond Elite
    points_balance: 0
    preferred: false

# ── RENTAL CARS ───────────────────────────────────────────────────────────────
rental_cars:
  - program: "National Emerald Club"
    account_number: ""          # FILL IN
    status_level: ""            # Emerald | Executive | Executive Elite
    preferred: true

  - program: "Hertz Gold Plus Rewards"
    account_number: ""          # FILL IN
    status_level: ""            # Gold | Five Star | President's Circle
    preferred: false

  - program: "Avis Preferred"
    account_number: ""          # FILL IN
    status_level: ""            # Preferred | Preferred Plus | Chairman's Club
    preferred: false

  - program: "Enterprise Plus"
    account_number: ""          # FILL IN
    status_level: ""
    preferred: false

# ── CREDIT CARDS ──────────────────────────────────────────────────────────────
credit_cards:
  - name: ""                    # FILL IN - e.g., "Chase Sapphire Reserve"
    last_four: ""               # FILL IN - last 4 digits only (for reference)
    annual_travel_credit: 0     # FILL IN - e.g., 300
    annual_travel_credit_used: 0  # FILL IN - how much used this calendar/card year
    lounge_access: ""           # e.g., "Priority Pass", "Amex Centurion", "none"
    priority_pass_card_number: ""  # FILL IN if applicable
    transfer_partners:
      airlines: []              # FILL IN - e.g., ["United", "Southwest", "British Airways"]
      hotels: []                # FILL IN - e.g., ["Hyatt", "Marriott", "IHG"]
    transfer_ratio: ""          # e.g., "1:1 for most partners"
    car_rental_insurance: ""    # "Primary CDW" | "Secondary CDW" | "none"
    trip_delay_insurance: false
    trip_cancellation_insurance: false
    companion_certificate: false  # some cards offer annual companion cert

  - name: ""                    # FILL IN - add a second card if applicable
    last_four: ""
    annual_travel_credit: 0
    annual_travel_credit_used: 0
    lounge_access: ""
    transfer_partners:
      airlines: []
      hotels: []
    transfer_ratio: ""
    car_rental_insurance: ""
    trip_delay_insurance: false
    trip_cancellation_insurance: false

# ── TRAVEL PREFERENCES ────────────────────────────────────────────────────────
preferences:
  home_airport: ""              # FILL IN - primary departure airport (3-letter IATA)
  cabin_class_preference: "economy"   # economy | premium_economy | business | first
  hotel_tier_preference: "midscale"   # budget | midscale | upscale | luxury
  max_layovers: 1
  preferred_car_class: "midsize"      # economy | compact | midsize | fullsize | suv | luxury
  group_size_default: 1               # FILL IN - typical number of travelers
  known_traveler_number: ""           # FILL IN - TSA PreCheck or Global Entry KTN
  passport_countries: ["US"]
  dietary_restrictions: []
  costco_member: false                # affects rental car rate access

# ── GAP TRACKING ──────────────────────────────────────────────────────────────
# The travel-profile-manager agent updates these flags as you fill in the profile.
# Set each to true once you have configured that section.
profile_gaps:
  home_airport_set: false
  at_least_one_airline_configured: false
  at_least_one_hotel_configured: false
  at_least_one_rental_car_configured: false
  credit_card_configured: false
  known_traveler_number_set: false
---

# Travel Profile

This file is read by the vacation planning agents (`flight-searcher`, `lodging-searcher`, `car-rental-searcher`). Fill in the YAML block above, then ask Claude to "check my travel profile for gaps" — the `travel-profile-manager` agent will walk you through completing it.

## How to Update

1. Fill in all fields marked `# FILL IN` in the YAML above
2. Update `miles_balance` and `points_balance` to your current values
3. Run the `travel-profile-manager` agent to validate your profile
4. The agent will identify what is still missing and help you fill it in

## Removing Programs You Don't Use

If you don't have a particular loyalty program, simply delete that entire list entry (the `-` block) from the YAML. The agents will work with whatever programs you have configured.

## Adding Programs

To add a program not listed above, copy the pattern for an existing entry and add it to the appropriate section (airlines, hotels, or rental_cars).

## Notes

<!-- Add any free-form notes here, for example:
- Chase Sapphire Reserve $300 travel credit resets in [month]
- Marriott status matched through Hyatt challenge until [date]
- Southwest Companion Pass valid through [year] - companion is [name]
- National Executive status - can pick any car in Executive Aisle row
- Global Entry number (also works as TSA PreCheck KTN): [number]
-->
