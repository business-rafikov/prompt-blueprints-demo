# Files

## General rules

- Read with an established library, not with own text patterns. Foreign files: `security/security`, *Input*.
- Large files are processed as a stream. Written files appear under their final name only when they are complete.
- An export states its format and version. An import checks everything first and reports errors with their position, without leaving half of the data.
- Repeating an import does not create duplicates.
- Large or generated files are not committed unless the project file permits it.

## Office documents

- DOCX, XLSX and similar formats are ZIP archives with XML: the limits for unpacking and the rules for XML apply. Never execute macros.
- Spreadsheets change data: write identifiers, leading zeros and long numbers as text, and dates as real dates.
- PDF is a format for display. Extracted text can have a wrong order, and scans need OCR; mark uncertain values.

## CSV

- UTF-8, RFC 4180 quoting, a header row. State the delimiter, and whether there is a byte order mark (Excel may need one).
- Numbers and dates in exports for machines do not depend on the language.
- Protect cells against formula injection when people may open the file in a spreadsheet.

## JSON

- Validate foreign JSON against a schema. Unknown fields are ignored or refused, but this is decided deliberately.
- Money and numbers over 2^53 as text. Points in time in ISO 8601 with time zone.
- One naming style for keys in the whole project. For many records, one object per line (JSON Lines).

## XML

- Switch off external entities and DTDs. Limit size and depth.
- Take namespaces into account, and validate against the XSD where an official one exists.

## Graphic files

Permitted formats for pictures, audio and video: `business/legal`, *Media formats*.

- Keep the original or say that it is lost. State formats, maximum dimensions and quality.
- Remove hidden information such as the place of the photo before storing or publishing. Apply the EXIF rotation first.
- Limit the number of pixels before decoding, not only the file size.
- SVG can contain scripts: sanitize foreign SVG or refuse it.
