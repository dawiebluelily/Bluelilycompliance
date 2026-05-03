Blue Lily Compliance App - One Page PDF Export

Created: 2026-05-03

What is included:
- index.html
- styles.css
- app.js
- requirements-data.json
- documents.json
- source-links.csv
- documents/ folder with legal PDF downloads and the FICA selector workbook
- assets/ folder with the Blue Lily Properties logo

Main app features:
1. Buyer / Seller / Full Transaction selector
2. Client / Owner Type selector:
   Individual, Minor, Non-Resident Individual, Estate Late, Trust, Company, Non-Resident Company, Close Corporation, Partnership, Unincorporated Entity
3. Property / Ownership selector:
   Full Title, Full Title Estate / HOA, Sectional Title, Share Block, Vacant Land, Agricultural Holding / Farm
4. COC selector based on solar, electric fence, gas and province/area
5. Copy checklist button
6. Download PDF Checklist button
7. Print Checklist button
8. Direct compliance PDF downloads with public source buttons in the app
9. Agent selector that reads Name, Number, Email and FFC from the connected Google Sheet
10. Agent details printed at the top of the PDF checklist export
11. PDF export is forced to one A4 page using a compact two-column layout where needed

Latest update:
- PDF checklist export now fits onto one page only.
- Long checklists automatically compress and flow into two columns.
- Logo remains small on the app and PDF.
- The downloaded PDF includes only the selected checklist/certificate section and selected agent details.
- Source links are not included in the downloaded PDF.
- Source links remain available inside the app for client verification.

Deploy:
Upload all files and folders in this ZIP to GitHub/Netlify. Keep the relative folder structure unchanged.

Agent Google Sheet connection:
- Sheet ID: 1OcpmU2rveF1s633NCvCy9BsZN--44lKocjqYSAx5wAY
- Expected headers on row 1: Name, Number, Email, FFC
- The sheet must be shared as: Anyone with the link can view
- The app loads the agent list using the Google Visualization endpoint, so no backend is required.
