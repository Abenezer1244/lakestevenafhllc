# Google Business Profile setup kit: Lake Stevens AFH LLC

Checked 2026-12-15: Google has **no existing listing** for this home, so this is a new profile, not a claim.
Start at https://business.google.com/create, signed in with the **owner's** Google account (Zinash's), not a personal one of anyone else. Google ties ownership to that account.

Copy every field exactly as written. Name, address and phone must match the website character for character.

## 1. Basics

| Field | Enter |
|---|---|
| Business name | `Lake Stevens AFH LLC` (no extra words like "Senior Care" or "Best"; Google suspends keyword-stuffed names) |
| Primary category | `Assisted living facility` |
| Additional categories | `Adult foster care service`, `Senior citizens care service`, `Retirement home` |
| Do customers visit? | **Yes**, add a location |
| Address | `11921 24th PL NE`, `Lake Stevens`, `WA`, `98258` |
| Map pin | Drag it onto the house itself, not the street. Afterwards copy these coordinates back into the website schema |
| Also serve customers outside? | **Yes**: Lake Stevens, Everett, Marysville, Snohomish, Machias, Monroe, Arlington, Bothell |
| Phone | `(206) 383-3109` |
| Website | `https://lakestevensafh.com/?utm_source=google&utm_medium=organic&utm_campaign=gbp` (the tag lets analytics show visits that came from this profile) |

Do **not** pick "Nursing home" (implies skilled nursing, which an AFH is not) or "Home health care service" (means caregivers who visit people's houses).

## 2. Hours

- Regular hours: **Open 24 hours**, all 7 days (care staff are awake on site around the clock, matching the website).
- More hours → **Visiting hours** if offered, otherwise skip. The website says there are no fixed visiting hours.

## 3. Description (659 of 750 characters)

```
Lake Stevens AFH LLC is a state-licensed adult family home in Lake Stevens, WA (DSHS license #759247), caring for no more than 4 residents in a real house rather than a facility. Caregivers are awake and on site 24 hours a day, 7 days a week. We provide dementia and memory care, help with bathing, dressing, grooming and mobility, medication management, and home-cooked meals. The home has accessible bathrooms with a roll-in shower, a garden and a covered patio. Owner Zinash Shibeshe is the home's primary caregiver. We welcome families from Lake Stevens, Everett, Marysville, Snohomish, Monroe and across Snohomish County. Call to schedule a private tour.
```

Opening date: the year the license was issued (2025); use the exact month if you have it.

## 4. Services (Edit services → Add custom service)

| Service | Description (under 300 characters) |
|---|---|
| Dementia & memory care | Calm, familiar routines and patient one-on-one attention for residents living with Alzheimer's or other dementia, in a small home with no more than 4 residents. |
| Daily living assistance | Help with bathing, dressing, grooming and mobility, given with dignity by caregivers who know each resident well. |
| Medication management | Medications organized, given on schedule and tracked, with communication to doctors and pharmacies. |
| Home-cooked meals | Nutritious meals cooked in the home each day, adapted to each resident's diet and preferences. |
| 24/7 awake staff | Caregivers are awake and on site day and night, with never more than 4 residents per caregiver. |

## 5. Photos and logo (files in this folder)

- **Logo:** `logo.png`
- **Cover:** `cover.jpg` (front of the house)
- **Photos:** everything in `photos/`, 15 files: exterior, entrance, living areas, dining, kitchen, 3 bedrooms, accessible bathroom and shower, garden, patio, back yard.

Upload the exterior photos first: Google uses them to confirm the location. Add a few new photos every month; active profiles rank better.

## 6. Attributes (Edit profile → More)

Only tick what is true. The owner should confirm each before ticking:
- Wheelchair-accessible entrance / parking / restroom
- Identifies as women-owned
- Appointments required for tours ("Onsite services", "Appointment required")

## 7. Verification

Google will most likely ask for a **video verification** because it is a home address. Record in one take, without cuts:
1. The street sign or the house number outside, then walk to the front door.
2. Something that shows it's a care home: the posted DSHS license, the resident bedrooms, accessible bathroom.
3. Proof you run it: unlock the door, or show the license paperwork with the name **Lake Stevens AFH LLC**.

If Google offers a postcard instead, the code arrives by mail in about 5–14 days. Don't edit the name, address or category while verification is pending: edits restart it.

## 8. After verification (hand back to Claude)

Send these from the dashboard:
1. The **review link** (Home → "Ask for reviews" → copy link). It goes on the website's "Review Us on Google" button.
2. The **Maps link** of the listing ("Share" → copy link). It goes into the website's `sameAs` and `hasMap` data.
3. The **map pin coordinates** (right-click the pin in Google Maps → first line).

Then ask 3–5 families who know the home to leave honest reviews, and answer every review within a few days.
