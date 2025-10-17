# Forms Dashboard with Law

A comprehensive HTML-based dashboard for managing and visualizing forms data from JSON files.

## Features

- Upload and process JSON files with form data
- Flexible JSON structure support
- Category-based filtering (Dealer, OEM, Generic, Tekion, State, Law, Others)
- State-based filtering for State forms
- Search functionality
- Export to Excel
- Visual statistics and pie chart distribution
- Form validation and expiry tracking

## JSON File Support

The dashboard now supports **large and varied JSON files** with flexible field mapping:

### Supported JSON Structures

1. **Nested data structure**: `{ "data": { "hits": [...] } }`
2. **Direct hits array**: `{ "hits": [...] }`
3. **Direct array**: `[...]`
4. **Single object**: `{ ... }`
5. **Deeply nested structures**: Automatically finds the largest array in nested objects

### Flexible Field Mapping

The dashboard automatically recognizes multiple field name variations:

#### Form Key
- `formKey`, `originalFormKey`, `key`, `form_key`, `formId`, `form_id`, `id`, `Key`, `FormKey`

#### Form Name
- `formName`, `name`, `form_name`, `title`, `Name`, `FormName`, `displayName`, `display_name`

#### Effective Date
- `effectiveDate`, `effective_date`, `startDate`, `start_date`, `dateEffective`, `date_effective`, `createdDate`, `created_date`

#### Expiry Date
- `expiryDate`, `expiry_date`, `endDate`, `end_date`, `expirationDate`, `expiration_date`, `dateExpiry`, `date_expiry`

#### Labels/Tags
- `labels`, `tags`, `categories`, `label`, `tag`, `category`

#### License Number
- `licenseNumber`, `licenceNumber`, `license_number`, `licence_number`, `code`, `formCode`, `form_code`

#### PDF Name
- `pdfName`, `pdf_name`, `fileName`, `file_name`, `documentName`, `document_name`, `pdf`

#### Page Count
- `pageCount`, `page_count`, `pages`, `numPages`, `num_pages`, `totalPages`, `total_pages`

#### Printer Type
- `formPrinterType`, `printerType`, `printer_type`, `form_printer_type`, `printType`, `print_type`

#### State
- `formState`, `form_state`, `state`, `stateCode`, `state_code`

### Supported Date Formats

- Unix timestamps (milliseconds): `1609459200000`
- ISO 8601 strings: `"2024-01-01T00:00:00Z"`
- MM/DD/YYYY format: `"01/15/2024"`
- MM-DD-YYYY format: `"01-15-2024"`
- YYYY-MM-DD format: `"2024-01-15"`

### Error Handling

- Invalid forms are skipped with console warnings
- Processing continues even if some forms have errors
- Clear error messages for JSON parsing issues
- Helpful status messages for large datasets

## Usage

1. Open `forms_dashboard_with_law.html` in a web browser
2. Click "Choose JSON File" to select your JSON file
3. Click "Process & Load Data" to import the data
4. Use filters and search to explore the data
5. Click "Export to Excel" to download the data

## Test Files

Sample test files are included:
- `test-various-json.json` - Mixed field names and structures
- `test-direct-array.json` - Direct array format
- `test-nested-structure.json` - Deeply nested structure
- `test-single-object.json` - Single object format

## Categories

Forms are automatically categorized based on labels or form keys:
- **Dealer**: Dealer-specific forms
- **OEM**: Original Equipment Manufacturer forms
- **Generic**: Generic forms
- **Tekion**: Tekion-specific forms
- **State**: State-specific forms (with state code extraction)
- **Law**: Legal/law-related forms
- **Others**: Uncategorized forms

## State Code Extraction

For State forms, the dashboard automatically extracts state codes from form keys matching the pattern `USA_XX_` where XX is a two-letter state code.

## Browser Compatibility

Works in all modern browsers that support:
- ES6 JavaScript features
- FileReader API
- Chart.js
- XLSX.js

## License

This is a standalone HTML application with no external dependencies except CDN-hosted libraries (Chart.js, XLSX.js).
