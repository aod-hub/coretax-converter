# coretax-converter
Convert Accurate 5 / e-Faktur data to Coretax import XML, in the browser. No file leaves the computer.

- **Faktur Keluaran** tab: e-Faktur Faktur Keluaran CSV to `TaxInvoiceBulk` XML (Coretax e-Faktur import).
- **Digunggung** tab (`#digunggung`): Accurate 5 sales report (.xls, .xlsx, .csv) to `RetailInvoiceBulk` XML (SPT Masa PPN, Induk I.A number 5).
  The report needs Date, Invoice No., Customer, DPP or Total, and PPN. Tax Type is optional and, when present, selects Digunggung rows automatically.

`vendor/xlsx.full.min.js` is SheetJS 0.20.3 (Apache-2.0, npm `@e965/xlsx`), loaded only when an Excel file is opened.
