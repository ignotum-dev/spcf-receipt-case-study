# SPCF Receipt Generator

## Project Summary
A web scraping and automation solution built with Greasemonkey (Firefox 34) to extract transaction data from the SPCF system and generate printable receipts aligned with BIR compliance requirements.

## Problem Statement
The school needed a faster, standardized way to generate compliant receipts from an older web system. The old receipt is not updated with the BIR standards.

## Solution Overview
- Automated data extraction from the existing SPCF web pages.
- Normalized transaction data into a consistent receipt schema.
- Rendered print‑ready receipts with fixed alignment and compliance‑ready fields.

## Key Challenges Encountered
1. **Legacy UI constraints**
   - The target system was built for older browsers and did not expose APIs.
   - Solution: DOM scraping and resilient selectors tailored to the page structure.

2. **Print layout alignment**
   - Receipts had to match pre‑printed BIR forms.
   - Solution: Pixel‑level CSS adjustments and print stylesheets to lock layout.

3. **Dynamic page updates**
   - The app updated content without full reloads.
   - Solution: Mutation observers and safe retry logic for element availability.

4. **Error handling and user feedback**
   - Operators needed clarity when data was missing or malformed.
   - Solution: Inline prompts and warnings with actionable guidance.

## Technical Highlights
- Greasemonkey user script injection
- DOM scraping and parsing
- Custom print CSS and layout control
- Client‑side validation and formatting
- Minimal performance impact on legacy pages

## Impact
- Automated receipt generation
- Reduced errors from manual transcription
- Consistent, compliant output across users

## Stack
- JavaScript (ES5, Firefox 34)
- CSS2/3 (print-focused)
- Greasemonkey

## Screenshots
![Receipt generator data extraction](assets/images/scpf-receipt.png)
![Receipt preview with aligned fields](assets/images/scpf-receipt1.png)
![Print-ready receipt output](assets/images/scpf-receipt2.png)