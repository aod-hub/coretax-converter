# coretax-converter
Convert Accurate 5 / e-Faktur data to Coretax import XML, in the browser. No file leaves the computer.

Both tabs produce `TaxInvoiceBulk` XML (Coretax e-Faktur, Pajak Keluaran), transaction code 04.

- **Faktur Keluaran** tab: from the e-Faktur Faktur Keluaran CSV.
- **Digunggung** tab (`#digunggung`; the name is only a label): from Accurate 5 "Faktur Penjualan" PDFs (one invoice per file, PPN-inclusive prices, no discount, unit Piece), plus a customer master data CSV (customer name, ID name, NIK/NPWP, address).
  Per item: unit price = PDF unit price / 1.11, rounded down to 2 decimals; DPP = unit price x quantity; DPP Nilai Lain = DPP x 11/12 and PPN = 12% of it, both rounded to the nearest 2 decimals. The invoice totals shown on the page are rounded to whole rupiah; the XML has no total fields, Coretax adds up the items itself.

`vendor/pdf*.mjs` is pdf.js 4.10.38 (Apache-2.0, npm `pdfjs-dist`, legacy build), loaded only when a PDF is processed.

Master data and invoices stay in the browser. Never commit customer files to this public repository.
