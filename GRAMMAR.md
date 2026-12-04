Here is the unit-syntax understood by the UDUNITS-2 package. Words printed \_Thusly\_ indicate non-terminals; words printed THUSLY indicate terminals; and words printed \<thusly\> indicate lexical elements.

// Main Grammar Structure

    _Unit-Spec_: one of
            nothing
            _Shift-Spec_

    _Shift-Spec_: one of
            _Product-Spec_
            _Product-Spec_ SHIFT REAL
            _Product-Spec_ SHIFT INT
            _Product-Spec_ SHIFT _Timestamp_

    _Product-Spec_: one of
            _Power-Spec_
            _Product-Spec_ _Power-Spec_
            _Product-Spec_ MULTIPLY _Power-Spec_
            _Product-Spec_ DIVIDE _Power-Spec_

    _Power-Spec_: one of
            _Basic-Spec_
            _Basic-Spec_ INT
            _Basic-Spec_ EXPONENT

    _Basic-Spec_: one of
            ID
            "(" _Shift-Spec_ ")"
            LOGREF _Product-Spec_ ")"      // token includes "<log>(" and base marker; parser provides the closing ")"
            _Number_

// Lexical Building Blocks

    <space>: one of
            U+0020      // space
            U+0009      // horizontal tab
            U+000D      // carriage return
            U+000C      // form feed
            U+000B      // vertical tab
            // Note: newline (U+000A) is NOT included
            // Note: non-breaking space (U+00A0) is NOT included

    <digit>:
            [0-9]

    <alpha>:
            [A-Za-z_]
            <iso-8859-1-alpha>

    <iso-8859-1-alpha>: one of
            U+00A0          // non-breaking space (sic!) allowed in identifiers
            U+00AD          // soft hyphen
            U+00B0          // degree sign
            U+00B5          // micro sign
            U+00C0-U+00D6   // Latin capital letters with diacritics (À-Ö, excluding U+00D7 multiplication sign)
            U+00D8-U+00F6   // Latin capital and small letters with diacritics (Ø-ö, excluding U+00F7 division sign)
            U+00F8-U+00FF   // Latin small letters with diacritics (ø-ÿ)

    <alphanum>: one of
            <alpha>
            <digit>

// Numbers

    _Number_: one of
            INT
            REAL

    INT:
            [+-]? <digit>+                    // optional sign followed by one or more digits

    REAL:
            [+-]? <real-value>

    <real-value>: one of
            <digit>+ <exponent>               // e.g., 5e10, 3E-2
            <mantissa> <exponent>?            // e.g., 3.14, .5, 2., 3.14e-10

    <mantissa>: one of
            <digit>+ "."                      // e.g., 2.
            "." <digit>+                      // e.g., .5
            <digit>+ "." <digit>+             // e.g., 3.14

    <exponent>:
            ("e" | "E") [+-]? <digit>+
    // NOTE: <exponent> is the exponent of a REAL mantissa, as in 5e10.  It is
    //       unrelated to EXPONENT, which raises a unit to a power.  The two are
    //       distinct and should not be conflated.

    // Note: NaN and Inf[inity] are explicitly excluded

// Identifiers

    ID: one of
            <id>
            "%"
            "'"         // single quote
            "\""        // double quote
            U+00B0      // degree sign
            U+00B5      // micro sign

    <id>: one of
            <alpha>
            <alpha> <alphanum>* <alpha>
            // Multi-character identifiers must end with <alpha>, not <digit>

// Operators

    // The keywords "after", "from", "since", "ref" and "per" are accepted in
    // any case: "Since", "SINCE" and "pEr" mean the same as their lowercase
    // forms.  This is kept for backward compatibility; lowercase is the
    // recommended form.

    SHIFT:
            <space>* <shift-op> <space>*

    <shift-op>: one of
            "@"
            "after"     // case-insensitive
            "from"      // case-insensitive
            "since"     // case-insensitive
            "ref"       // case-insensitive

    MULTIPLY: one of
            "-"         // accepted as multiply operator in running text as per the SI Brochure
            "."
            "*"
            <space>+
            U+00B7      // centered middot

    DIVIDE:
            <space>* <divide-op> <space>*

    <divide-op>: one of
            " per "      // case-insensitive; surrounding space required
            "/"

    EXPONENT: one of
            <raise-with-int>
            <utf8-exponent>

    <raise-with-int>:
            ("^" | "**") INT

    <utf8-exponent>:
            <utf8-exp-sign>? <utf8-exp-digit>+

    <utf8-exp-sign>: one of
            U+207A      // superscript plus sign
            U+207B      // superscript minus sign

    <utf8-exp-digit>: one of
            U+2070      // superscript zero
            U+00B9      // superscript one
            U+00B2      // superscript two
            U+00B3      // superscript three
            U+2074      // superscript four
            U+2075      // superscript five
            U+2076      // superscript six
            U+2077      // superscript seven
            U+2078      // superscript eight
            U+2079      // superscript nine

    // VALIDATION PHILOSOPHY FOR EXPONENTS:
    // As with date/time elements below, the lexical patterns above are intentionally
    // PERMISSIVE. <raise-with-int> and <utf8-exponent> accept any number of digits,
    // and leading zeros are permitted and carry no meaning: m2, m02 and m⁰⁰² denote
    // the same unit, as do 10^2 and 10^02. The value must be representable as an
    // int. The superscript form accumulates a magnitude before applying the sign,
    // so its most negative accepted value is -INT_MAX. The ASCII forms are converted
    // to a long first: a value outside the range of a long is a malformed token
    // (UT_SYNTAX), and one inside it but outside the range of an int is rejected
    // by the parser (UT_BAD_ARG). The width of a long varies between platforms, so
    // the status for such a value does too; that it is rejected does not.
    // Everything else is decided during semantic
    // analysis, because it depends on what the exponent is applied to, which the
    // grammar cannot see.
    //
    // LIMITS APPLIED DURING SEMANTIC ANALYSIS:
    //   - Applied to a unit, an exponent yields a unit power, whose magnitude must
    //     not exceed 255. This is a policy limit rather than a property of any type;
    //     no physical quantity approaches it, and it may be changed.
    //   - Applied to a number, an exponent yields a scale factor, bounded only by
    //     being a finite, non-zero double. The base is unrestricted: 10^308 and
    //     2^1000 are accepted, 10^400 is not.
    //   - A numeric factor applied to a unit is both, and both limits apply:
    //     "(1000 m)^308" is rejected on the power of the metre, "(1000 m)^103" on
    //     the resulting scale factor.
    //
    // THE LIMIT ON UNIT POWERS APPLIES TO RESULTS, NOT ONLY TO WHAT IS WRITTEN:
    // raising and multiplying can produce a power that no specification could have
    // expressed. Each of the following is a single specification, and each is
    // rejected even though every exponent written in it is within range:
    //         "m^200 m^100"  →  m300   // juxtaposition multiplies the units
    //         (m^16)^16      →  m256
    // Two reasons: formatted output must be parseable again, which fails if an
    // operation may produce a power that may not be written; and a limit on written
    // exponents alone could be circumvented by factoring.

// Date/Time Elements

    _Timestamp_: one of
            DATE
            DATE _UtcDesignator_
            DATE _DateTimeSep_ CLOCK
            DATE _DateTimeSep_ CLOCK _Zone_
            DATE _DateTimeSep_ CLOCK _Offset_

    _DateTimeSep_: one of
            SPACE_SEP
            T_SEP

    _UtcDesignator_:
            SPACE_SEP? Z_TOK
    // NOTE: after a bare DATE only "Z" is accepted.  GMT and UTC are rejected
    //       with a diagnostic saying that a time is required.

    _Zone_: one of
            SPACE_SEP? Z_TOK
            SPACE_SEP? GMT_TOK
            SPACE_SEP? UTC_TOK

    _Offset_:
            SPACE_SEP? TZ_CLOCK

    // VALIDATION PHILOSOPHY FOR DATE/TIME ELEMENTS:
    // The lexical patterns for date/time components (<year-broken>, <year-packed>,
    // <month>, <day>, <tod-hour>, <minute>, <second>, <tz-hour>) are intentionally
    // PERMISSIVE - they accept any appropriate-length digit sequences. Range validation
    // (e.g., month must be 1-12, hour must be 0-23) is performed during semantic
    // analysis, not during lexical analysis. This approach:
    //   - Provides better error messages showing the actual invalid values
    //   - Maintains clean separation between lexical tokenization and validation
    //   - Allows consistent error reporting through the parser
    //
    // NORMALIZATION AFTER VALIDATION: values that pass validation may still be adjusted
    // when the date/time is encoded:
    //   - A <day> that is within the per-month maximum, but outside what is allowed in
    //     the Julian/Gregorian calendar, is silently interpreted as the corresponding
    //     day of the next month, e.g., 1999-02-29 (non-leap year) → 1999-03-01,
    //     2004-02-29 (leap year) stays the same.
    //   - Year 0 is silently normalized to year 1 because in the Julian calendar there
    //     is no year zero, which is used in the combined Julian/Gregorian (standard)
    //     calendar that UDUNITS follows.

    SPACE_SEP:
            <space>+
    // NOTE: recognised only after a DATE or a CLOCK, and only where a further
    //       timestamp component follows.  Elsewhere <space>+ is MULTIPLY, so
    //       the scanner decides by context which one it is.
    // NOTE: no whitespace may follow a timestamp, as for any other unit
    //       specification (ut_parse() expects none; see ut_trim()).
    //       Invalid: "2024-06-01 ", "2024-06-01 12:00 ", "2024-06-01 12:00Z "

    T_SEP:
            "T"
    // NOTE: recognised only after a DATE.  Elsewhere "T" is an identifier --
    //       it is the symbol for the tesla.
    // NOTE: no <space> is admitted on either side of T_SEP, and the grammar
    //       provides no production in which T_SEP is not followed by a CLOCK.
    // NOTE: a separator is required before a CLOCK, so that DATE and CLOCK
    //       remain distinct components.  ISO 8601 permits omitting it only
    //       where no confusion can arise, which is not the case here: a digit
    //       run after the shift operator is also a valid numeric origin, and
    //       the longest-match rule takes the whole run, so "seconds since
    //       202401011200" is the number 202401011200 rather than a timestamp.
    //       In the broken forms the boundary is visible but the omission is
    //       rejected too, for one rule rather than two.
    //       Valid:   "2024-06-01T12:00", "2024-06-01 12:00", "2024-06-01"
    //                "2024-06-01T12:00Z", "2024-06-01Z", "2024-06-01 Z"
    //       Invalid: "2024-06-01T 12:00" (space after T)
    //                "2024-06-01 T12:00" (space before T)
    //                "2024-06-01T"       (no time after T)
    //                "2024-06-01TZ"      (a zone designator is not a time)
    //                "2024-06-0112:00"   (no separator at all)

    DATE: one of
            <date-broken>
            <date-packed>
    // NOTE: Packed dates only return DATE token when appearing after time-related units;
    //       otherwise parsed as REAL

    <date-broken>:
            <year-broken> "-" <month> ("-" <day>)?  // allow truncation from the right
            // NOTE: truncation stops at <month>: a broken date requires the month,
            //       otherwise the input is interpreted as a <date-packed>. A bare year
            //       is therefore limited to the 1-4 digits of <year-packed>; years
            //       outside -9999 to 9999 must be written with at least a month, e.g.
            //       "1000000-06".

    <date-packed>:
            <year-packed> (<month> <day>?)?
            // Allow truncation from the right:
            // Length-based interpretation for <date-packed> (not counting a sign):
            //   len = 1-4  → Y, YY, YYY, YYYY  → YYYY0101
            //   len = 5    → YYYYM             → YYYY0M01
            //   len = 6    → YYYYMM            → YYYYMM01
            //   len = 7    → YYYYMMD           → YYYYMM0D
            //   len = 8    → YYYYMMDD          → YYYYMMDD
            //   decimal point and decimals are accepted but then <date-packed> is interpreted as a REAL and not as a DATE

    CLOCK: one of
            <clock-broken>
            <clock-packed>

    <clock-broken>:
            <tod-hour> ":" <minute> (":" <second>)?  // allow truncation from the right

    <clock-packed>:
            <tod-hour> (<minute> (<second>)?)?
            // Allow truncation from the right:
            // Length-based interpretation for <clock-packed>.
            // Length is measured on the INTEGER part (before any decimal point).
            //   len = 1  → H       → 0H0000   decimals are not allowed
            //   len = 2  → HH      → HH0000   decimals are not allowed
            //   len = 3  → HHM     → HH0M00   decimals are not allowed
            //   len = 4  → HHMM    → HHMM00   decimals are not allowed
            //   len = 5  → HHMMS   → HHMM0S   decimals accepted: HHMM0S.dddd...
            //   len = 6  → HHMMSS  → HHMMSS   decimals accepted: HHMMSS.dddd...
            // NOTE: fields are taken from the left, two digits each, so an odd
            //       number of digits shortens the LAST field: "123" is 12:03:00
            //       and "12345" is 12:34:05, as in UDUNITS 2.2.28.  These
            //       odd-length forms are ambiguous ("123" could also mean 01:23
            //       or 12:30) and are a UDUNITS extension; ISO 8601 basic format
            //       has only the even-length ones.  Write HHMM or HHMMSS, or the
            //       broken form, to avoid the ambiguity.

    <year-broken>:
            [+-]? [0-9]{1,7}
            // Lexically accepts a sign and 1-7 digits
            // Semantic validation: must be in the inclusive range -5,000,000 to 5,000,000
            // NOTE: 8 or more digits is reported as a lexical error

    <year-packed>:
            [+-]? [0-9]{1,4}
            // Lexically accepts a sign and 1-4 digits, so the semantic year range
            // (-5,000,000 to 5,000,000) cannot be exceeded in this form

    <month>:
            [0-9]{1,2}
            // Lexically accepts any 1-2 digit number
            // Semantic validation: must be 1-12

    <day>:
            [0-9]{1,2}
            // Lexically accepts any 1-2 digit number
            // Semantic validation: must not exceed the per-month maximum:
            //     Jan, Mar, May, Jul, Aug, Oct, Dec  →  1-31
            //     Apr, Jun,      Sep, Nov            →  1-30
            //     Feb                                →  1-30
            // These maxima are deliberately lenient: the leap-year rule is not enforced
            // (Feb 29 is accepted in every year) and February admits up to 30, which
            // supports 360-day calendar input. Apr 31, Feb 31, etc. are rejected.

    <tod-hour>:
            [0-9]{1,2}
            // Lexically accepts any 1-2 digit number (no sign allowed)
            // Semantic validation: must be 0-23

    <minute>:
            [0-9]{1,2}
            // Lexically accepts any 1-2 digit number
            // Semantic validation: must be 0-59

    <second>:
            [0-9]{1,2} (\. <digit>*)?
            // Lexically accepts any 1-2 digit number with optional decimal
            // Semantic validation: 0 <= <second> < 60, except that
            //     60 <= <second> < 61 is accepted at 23:59 (leap second)
            // NOTE: a leap second is silently interpreted as 00 of the immediately
            //       succeeding minute, e.g., 23:59:60.5 → 00:00:00.5 of the next day

// Timezone Elements

    TZ_CLOCK: one of
            <tz-clock-broken>
            <tz-clock-packed>

    <tz-clock-broken>:
            <tz-hour> ":" <minute>     // timezone: no seconds; e.g., +11:00, -05:30

    <tz-clock-packed>:
            <tz-hour> <minute>?        // timezone: no seconds; e.g., +11, -0530
            // Length-based interpretation after the sign:
            //   total_len(sign excluded) = 1 → H
            //   total_len(sign excluded) = 2 → HH
            //   total_len(sign excluded) = 3 → HMM (so "+530" is +05:30), except
            //       that a leading zero is rejected (e.g., "+053", "-053") because
            //       it would lose the sign; write "+0:53" or "+0053" instead
            //   total_len(sign excluded) = 4 → HHMM

    <tz-hour>:
            [+-][0-9]{1,2}
            // Lexically accepts sign followed by any 1-2 digit number
            // Semantic validation: must be ±0 to ±14, and ±14 only with <minute> = 00,
            //     i.e., ±14:00 is the largest offset accepted
            // NOTE: -00:00 (negative zero) is not allowed

    // The Z / GMT / UTC tokens are conventionally written in uppercase
    // (as shown below), but are accepted in any case: "z", "gmt", "Utc",
    // etc. all mean the same as their uppercase forms.

    Z_TOK:
            "Z"     // case-insensitive

    GMT_TOK:
            "GMT"   // case-insensitive

    UTC_TOK:
            "UTC"   // case-insensitive

// Logarithmic Elements

    LOGREF:
            <log> <space>* "(" <space>* <re> (":" <space>* | <space>+)   // NOTE: LOGREF token spans through the base marker (e.g., "lg(re " or "ln(re:"), but not the closing ")"
            // <re> requires an explicit separator after it -- a colon
            // (optionally followed by spaces) or one-or-more spaces -- and
            // is never matched bare. Without a required separator, "re"
            // immediately followed by any identifier character in any
            // script (e.g. the "rem" in "lg(rem)", or the "reµm" in
            // "lg(reµm)") is indistinguishable, one token of lookahead at a
            // time, from "re" as the start of a longer identifier; the
            // separator is what breaks that ambiguity. A consequence is
            // that a delimiter-free numeric reference such as "lg(re1 nV)"
            // is not valid: write "lg(re 1 nV)" or "lg(re:1 nV)" instead.

    <log>: one of
            "log"
            "lg"
            "ln"
            "lb"

    <re>:
            [Rr][Ee]
