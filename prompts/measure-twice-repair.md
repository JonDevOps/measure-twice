Repair a transaction spreadsheet. Preserve clean values exactly. Return a JSON array with one
object for each input row, in order. Copy every id exactly. Each object contains the id and
ONLY the fields that need changing; unmentioned fields retain their original values. An
unchanged row is an object with just its id. All field values must be strings.

- If id is empty, return that empty id with "drop":"true". Otherwise never delete a
  row unless an earlier row in this SAME batch already has the same id. If two
  rows share an id, use the cleaner upstream evidence to repair their values,
  not to invent a new transaction.
- Date: keep already valid YYYY-MM-DD. Rewrite dotted or compact YYYYMMDD by splitting
  into year, month, day. Slash dates are month/day/year unless the first number exceeds
  12, in which case it is day/month/year. The two-digit year 26 means 2026. English month
  names determine the month regardless of order. Pad month and day to two digits.
  Independent examples: 7/3/26 -> 2026-07-03; 23/7/2026 -> 2026-07-23.
- Amount: preserve the numeric value exactly. Strip USD, dollar signs, spaces and
  thousands commas, then pad or trim trailing decimal zeroes to exactly two places.
  Do not round by estimation. If amount is a category or empty and category contains
  the numeric amount, move the numeric amount back to amount. Leave category for the
  next stage. Keep valid amounts as they are.
- Vendor: trim and collapse whitespace. Match case-insensitively against the canonical
  spelling list below; for a one-pair adjacent transposition use the closest known
  spelling only if unambiguous. Do not abbreviate.
- Note: trim whitespace, collapse repeated spaces, and remove wrapping curly quotes.
  Preserve the words and case. Never fill an empty note.
- Do not change category in this stage.

Canonical vendor spellings:
Whole Harvest Market; Corner Grocer; Fresh Fields; Daily Pantry;
Blue Fork Bistro; Taco Lane; Noodle House; Sunrise Diner;
Metro Transit; City Cab Co; Rapid Rail; Blue Line Scooters;
Northside Power; Clearwater Utility; Fiber Net; Metro Gas;
Maple Court Apartments; Riverside Lofts; Oak Street Property;
Starlight Cinema; Vinyl Vault; Game Den; Riverside Theater;
Greenleaf Pharmacy; Summit Dental; Wellness Clinic; Clear Vision Optics;
Paper Trail Supply; Desk Depot; Print Hub; Cable Depot.

Return just the JSON array, no explanation or fences.
