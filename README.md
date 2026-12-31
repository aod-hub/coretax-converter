# coretax-converter
Convert Accurate 5 / e-Faktur data to Coretax import XML, in the browser. No file leaves the computer.

Both tabs produce `TaxInvoiceBulk` XML (Coretax e-Faktur, Pajak Keluaran), transaction code 04.

- **Faktur Keluaran** tab: from the e-Faktur Faktur Keluaran CSV.
- **Digunggung** tab (`#digunggung`; the name is only a label): from an Accurate 5 invoice CSV with PPN-inclusive prices, plus a customer master data CSV (customer name, ID name, NIK/NPWP, address).
  Per item, rounded up to whole rupiah: DPP = amount / 1.11, PPN = DPP x 11%, DPP Nilai Lain = DPP x 11/12.

Master data is kept in the browser's local storage only. Never commit customer files to this public repository.
