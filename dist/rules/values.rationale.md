# Values and Representation Standards — Rationale

Reasons for the rules in `values.md`. Each heading below matches the heading of the same
name in `values.md`, and each labeled entry gives the reason for the rule with the same
label there. This file states no obligation of its own: the rules are in `values.md`.

Values that are stored or exchanged are read later, elsewhere, by other code; a
representation that depends on the writer's machine, locale, or type quirks changes meaning
silently on the way, without any error to warn anyone.

## Money and Exact Quantities

- **Never use binary floating-point for money or exact counts**: Binary floating point cannot represent most decimal fractions exactly, so amounts drift by a cent at a time and the errors accumulate silently.
- **Make rounding mode explicit**: Languages and libraries default to different rounding modes; inheriting one silently produces results that differ from the specification and between platforms. One home for a shared policy keeps every calculation rounding the same way.

## Time and Dates

- **Store and transmit instants in UTC**: A local time without an offset changes meaning with the server's location, the machine's time zone, and daylight-saving transitions.
- **Keep calendar dates distinct from instants**: A date stored as local midnight becomes the previous or next day when read in another time zone.

## Machine-Readable Formatting

- **Use culture-invariant formats across machine boundaries**: The running machine's locale changes decimal separators and date formats, so data written on one machine is misread or fails to parse on another.

## Text Length and Equivalence

- **Measure text limits in the boundary's real unit**: Stores and protocols count length in different units; a check in the wrong unit lets text through that is then truncated or rejected downstream, especially with surrogate pairs and combining marks.
- **Normalize and compare text explicitly**: Visually identical strings can differ in their code points, and ambient locale defaults compare differently on different machines, producing duplicates and missed matches.
