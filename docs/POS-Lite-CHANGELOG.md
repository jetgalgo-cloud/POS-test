# i-FERN POS LITE change log

Version format: LITE MMDDYY V.xxx (date of the build, then revision number).
Each new revision adds one to V.xxx. The version shows in the app header, on the printed checklist and in the Settings sheet of the Excel export.

## LITE 121326 V.035 - 2027-01-02
- NEW: Restock planner (Stock screen). Uses the last 30 days of sales to tag each product Restock, Fast, Slow, Dead or Steady, shows roughly how many days of stock are left, suggests how much to buy (covers 30 days plus the low level), and shows the cost of dead stock at DP. A guide only. Opens Re-order (DP) in one tap.
- Nothing else changed. Existing data files and licenses work as before.

## LITE 121326 V.034 - 2026-12-31
- NEW: Stock screen has filters: All / Restock / Out, and a "Needs attention" box listing low and out-of-stock products.
- NEW: Add or adjust stock now has a Reason (Delivery, Damaged, Expired, Free sample, Other). Damaged and Expired always deduct, and the Stock screen shows this month's damaged/expired units and cost.
- NEW: My business now has receipt address lines and a footer message, printed on the text and 58 mm receipts.
- Stock count (already there) is unchanged.

## LITE 121326 V.033
- CHANGE: F-Omega 3 now shows right after FERN Flex in the product list, tiles, prices, stock and Excel sheets (it was at the end). Nothing else changes; stock and sales records are not affected.

## LITE 121326 V.032
- CHANGE: the Pricelist Reference on the printed checklist now starts as "28 Nov 2026" (was August 2026). A copy that still shows the old default "August 2026" is updated on load; a reference you typed yourself is not changed.

## LITE 121326 V.031
- NEW: 2027 packages from the January 2027 price sheets: Essential 2027, Reseller 2027, Premium 2027, Family 2027 and Corporate 2027, plus the Pharma series (Pharma Reseller 2027, Pharma Premium 2027, Pharma Family 2027, Pharma Corporate 2027).
- NEW products: F-Omega 3 (60s/bot, SRP 1,900, DP 1,500) and F-Collagen (7s/box, SRP 700, DP 500), added automatically. Aurora Anti-Aging is the same product as Aurora Face Serum, so it is counted under Face Serum.
- CHANGE: the 2026 packages stay in the list but are switched off, so old records still match. Your own promos are not touched. Face Serum is no longer swapped for Eye Cream.
- CHANGE: the Excel export no longer writes the old "Packages" sheet (the Package Setup sheet carries the packages). Older ifern-data.xlsx files still load.
- Please check: Family 2027 and Corporate 2027 are 5x and 9x Premium 2027 (no separate sheet was supplied). F-Collagen is assumed to be 7 sachets per box.

## LITE 121326 V.030
- Fix: red buttons ("Continue" and "Erase everything" in the reset, and "Restore" for snapshots) now have white text on a red background. Before, the text was red on green and hard to read.
- No change to data, licensing, trial or receipts.

## LITE 121326 V.029
- CHANGE: "Clear everything" now asks twice. After the first Continue, a second window asks you to type RESET before anything is erased.
- NEW: a safety snapshot is saved just before a reset, so it can be restored from Stock > Backup snapshots.
- NEW (iPhone only): after 3 or more sales that are not yet in your exported file, an amber banner says how many, with an Export button. It clears after you Export.
- No change to data, licensing, trial or receipts.

## LITE 121326 V.028
- NEW: The app now asks the browser to keep its data (persistent storage) after the first sale and each time it opens with data. This lowers the chance of the browser clearing sales and stock when the phone is short on space.
- NEW: iPhone / iPad, in Safari only: an amber tip tells the user that Safari can erase site data if the app is not opened for about a week, and how to fix it. With data: Export .xlsx first, then Share > Add to Home Screen, open the new icon and Load the file (the Home Screen icon starts empty). With no data yet: add to Home Screen first. "Remind me later" hides it for 2 days. It never shows inside the Home Screen app, on Android or on a computer.
- CHANGE: The "per pc" buttons on the sale tiles are bigger (about 40 px tall) so they are easier to tap on a phone.
- No change to data, licensing or the 10-sale trial. Web edition cache bumped to ifern-pos-v028-web.

## LITE 121326 V.027
- CHANGE: The word "Prototype" is gone. The page title now reads **i-fern POS Lite**, the Stock tab card that holds "Clear everything" is headed **i-fern POS Lite**, and the Load and Clear warnings say "i-fern POS Lite" instead of "this prototype".
- No change to data, licensing or the 10-sale trial. Web edition cache bumped to ifern-pos-v027-web.

## LITE 121326 V.026
- CHANGE: The free trial is now **10 sales** (was 20). Voided sales count.
- NEW: Yellow notice when 3 or fewer trial sales are left. Red notice when the trial is finished or the license has expired: selling is paused (you can still view, export and back up), and the License window pops up when the app opens and when a sale is attempted. Yellow notice 14 days before a license with an end date expires.
- CHANGE: An expired license now pauses selling even if fewer than 10 sales were recorded.
- TESTED (27 Dec 2026, Android Chrome, owner): folder selection and auto-save, loading and exporting the xlsx, adding sales, and 58 mm receipt printing all work.

## LITE 121326 V.025
- NEW: Save warning. A yellow notice on the main screens says sales and stock are saved only in this browser until you export. It shows while you have never exported, and again if the last export is over a day old and data has changed. It has an Export button.
- NEW: Stock > Backup card shows the last export time.
- NEW: Automatic snapshots. While the app is open it keeps the last 5 copies of your data inside the browser (every 30 minutes if something changed, and when you leave the page). Stock > Backup > Restore a snapshot brings one back (current data is snapshotted first). Snapshots live in the browser only and do not replace Export.
- NEW: Optional backup folder (browsers that support it: Chrome/Edge on Windows and Mac; also Android Chrome, tested 27 Dec 2026). Stock > Backup > Choose backup folder (make a folder named IFERN POS in Downloads first). The app saves ifern-data.xlsx there every 30 minutes and every receipt PDF as you sell. After the browser is closed, tap Allow folder once. Not available on iPhone.
- CHANGE: This revisits the earlier "no auto-backup" rule at the owner's request.

## LITE 121326 V.024
- CHANGE: The 58 mm receipt button is now "Share / Print" (was "Print 58 mm PDF"). It does the same thing: makes the receipt PDF and opens the phone's share list so you pick your printer app in one step. The receipt window note now says so. On an iPhone, do not use the phone's own Print option (it only finds AirPrint printers); pick your thermal printer's app from the share list.
- WEB: A web edition (the same app plus install tags and an offline-cache file) can be hosted so iPhones can open it from a link. See the owner folder WEB HOSTING.

## LITE 121326 V.023
- CHANGE: One receipt button, "Print 58 mm PDF", replaces "Save 58 mm PDF" and "Share PDF". On a phone it opens the share list with the receipt PDF attached (pick your printer app, for example XLife Pro). If the device cannot share files, it saves the PDF instead.
- REMOVED: The typed "Data location" box (My business) and the "Data location / Copy path" row (Stock > Data file). A browser cannot browse to or read a folder path, so on phones they were only a typed note. A location already saved in an Excel file is kept in that file's Settings sheet, so files still open in the Tracker and the other way round.

## LITE 121326 V.022
- NEW: A "Share PDF" button beside "Save 58 mm PDF" in the receipt window. It makes the same 58 mm PDF and opens the phone's share sheet with the file attached, so you can pick the printer app (for example XLife Pro) without hunting for the file. If the device cannot share files, it saves the PDF instead. "Save 58 mm PDF" is unchanged.

## LITE 121326 V.021
- CHANGE: The 58 mm receipt button is now "Save 58 mm PDF". It saves a ready-made PDF (page 58 mm wide, text 42 mm wide and centered, no print window). Open it in the thermal printer's app. Body regular weight; company name, TOTAL and BALANCE DUE bold.

## LITE 121326 V.020
- CHANGE: The 58 mm receipt is smaller: the text is scaled to 44 mm wide (was 48 mm), so it sits better on the roll. The body is now regular weight; only the company name, TOTAL and BALANCE DUE are bold (everything was bold before).

## LITE 121326 V.019
- CHANGE: The dealer package no longer includes a starter ifern-data.xlsx, so unzipping an update into an existing folder cannot replace a live data file. New dealers start with Packages bought or Add stock; the file is created when you tap Export .xlsx.

## LITE 121326 V.018
- IMPROVED: The 58 mm receipt uses a heavier, sharper monospace font (Consolas / Lucida Console / DejaVu Sans Mono instead of thin Courier New) so thermal print is crisper.
- FIX: The 58 mm receipt now fits exactly 48 mm wide. The page measures the receipt text when it opens and scales it to 48 mm, so amounts are no longer cut off at the right edge on printers or printer apps that draw the text a little wider.

## LITE 121326 V.017
- NEW: Optional Branch field (My business). Registered packages can carry a branch and a branch code (e.g. CEB): the branch is locked, prints next to the company name, and receipt numbers get the code (CEB-R00001). A license key for the company name alone, or for company plus branch, both work.
- NEW: The Excel file has a Branch setting and a Branch column on the Sales Log and Orders sheets. Older versions ignore the extra column; older files load with the branch blank.

## LITE 121326 V.016
- FIX: Each registered dealer copy now keeps its own saved data and trial count in the browser. Before, two copies opened from disk in the same browser (e.g. when testing several dealer packages) shared one store and showed each other's sales.
- CHANGE: The dealer package zip no longer has an extra inner folder; the zip name decides the folder name when extracted.

## LITE 121326 V.015
- NEW: Registered dealer packages. The owner's License Maker can now make a zip of POS Lite registered to one company / dealer name (signed, so it cannot be edited). In a registered copy the company name is locked (My business shows it greyed out with a note to contact Jet Galgo), only a license key issued for the same name will activate, and receipts always print the registered name.
- NEW: The version label shows TRIAL until a license is activated (e.g. LITE 121326 V.015 TRIAL). The 20-sale trial limit is unchanged.
- The generic POS Lite file (no registration) works as before, with an editable company name.

## LITE 121326 V.014
- NEW: Data location. Type where your ifern-data.xlsx is kept in My business (browsers cannot detect the path). It shows on the Stock tab under Data file with a Copy path button, and is saved in the Excel Settings sheet so it comes back when the file is loaded. Not printed on receipts.

## LITE 121326 V.013
- FIX: Pharmacy Premium Business (P90,930) no longer includes 8 SilverFresh. Its contents now match the package sheet (items worth P91,280 at SRP). Data you already use is corrected automatically when V.013 opens, and when an Excel file from V.011/V.012 is loaded.

## LITE 121326 V.012
- Packages are now always listed by price, cheapest first (Packages & promos list, Sell quick-add buttons, Packages bought).

## LITE 121326 V.011
- NEW: four Pharmacy packages (vitamins and supplements only, no Aurora): Pharmacy Family P454,650, Pharmacy Premium Business P90,930, Pharmacy Reseller (Doctor's) P38,970, Pharmacy Corporate P818,370. Added to new installs and to existing data the first time V.011 opens; saved in the Excel Package Setup sheet.
- FIX: loading a tracker file no longer drops the standard Essential/Reseller/Premium/Family/Corporate packages.

## LITE 121326 V.010
- NEW: first-open "Welcome - set up your business" screen (company name optional, re-order contact person and phone). Shows once on a blank install; "Skip for now" dismisses it for good. The same screen is always available at Stock > My business.
- NEW: the round i-fern "We Change Lives" logo in the app header (with "POS Lite"), at the top of the printed checklist and as the checklist watermark.

## LITE 121326 V.009
- NEW: "My business" screen (Stock tab > My business, or "Set my business details" on the cart screen). Key in the Company / dealer name (optional) and the Re-order contact person and phone once. The contact fills in "For Re-orders : Contact" on every sale (still editable per sale). The company name prints at the top of the A4 checklist, the receipt text and the 58 mm receipt. Saved in the Excel Settings sheet and restored when the file is loaded.
- SRP updated to the 13 Aug 2026 list: F-C 1000 850 (was 840), F-D3X 1,990 (was 1,980), MilkCa 1,400 (was 1,380), FERN-E 1,580 (was 1,560), FERN Flex 1,750 (was 1,740). A data file you already use keeps its saved prices; change them in Stock > Prices.
- Starter ifern-data.xlsx refreshed: current SRP and DP (it had the old SRPs and DP 0).
- How to Use guide: new "Set your business details" step; the print example now really shows the counseling guide; screenshots retaken.
- The "Authorized i-fern dealer" line on receipts now prints only for a licensed copy.

## LITE 121326 V.008
- REMOVED: barcode scanning (camera, photo of barcode, typed codes and USB scanner) in Sell, Add stock, Re-order, Stock count, Prices and Add product. Testing showed phone browsers often block the camera for a file opened from storage, so the feature was taken out for now. The barcode reader is no longer built in, so the file is smaller (about 0.38 MB).
- Excel: the Barcode column is no longer written. A file that still has a Barcode column loads fine; the column is ignored.
- Kept: DP auto-fill from the 13 Aug 2026 price list (any DP you type is kept).

## LITE 121326 V.007
- NEW: Scan or photo of a barcode in Re-order (DP) and in Stock count.
- DP (dealer price) now fills in from the 13 Aug 2026 price list for all 17 products. If a loaded Excel file or saved data has DP blank or 0, it is filled in. Any DP you type (Prices, or per order in Re-order) overrides it and is kept.

## LITE 121326 V.006
- NEW: Scan or photo of a barcode when adding stock (Stock > Add stock). A known code selects the product. A new code can be linked to an existing product or start a new product with the code filled in.

## LITE 121326 V.005
- NEW: "Take a photo of the barcode" in the scan screen. Works when the live camera is blocked (for example when the file is opened from a file manager), with no camera permission.
- Clearer messages when the live camera is blocked or unavailable.

## LITE 121326 V.004
- NEW: Barcode scanning with the phone camera. Sell > Scan barcode. A known code adds one bottle/box to the cart and beeps.
- A new code asks which product it is, then remembers it. Codes can also be set under Stock > Prices (Barcode box, Scan button) or when adding a product.
- Typing a code works when the camera is not available. USB/Bluetooth barcode scanners also work on the Sell screen.
- Barcodes are saved in the Excel file (Price List sheet, new Barcode column). Older files load fine.
- Holding a barcode steady adds it once. Move the camera away and back to add another.

## LITE 121326 V.003
- NEW: Print a 58 mm (2 inch) thermal receipt. Open Receipt (after a sale or from the Sales log) and tap Print 58 mm. 32 characters wide, amounts aligned, long names wrap.
- The receipt uses the prices saved with the sale, shows discount, paid, change and balance due, and the dealer name once licensed.
- Guide updated with the 58 mm steps.

## LITE 121326 V.002
- NEW: Add product and Edit product (Stock > + Add product, or in Prices). Name, size label, pieces per bottle/box, group, SRP, per-piece SRP, DP, low-stock level.
- NEW: Packages & promos manager. Add, edit or switch off packages and promo bundles with their own price and contents. Optional "Valid until" date: expired promos leave the Sell screen by themselves.
- NEW: Price history. Every sale keeps the prices of that day, so a reprinted checklist shows the original prices. Price changes (products and packages) are logged and listed in Prices.
- NEW: Package purchases save the package price at the time in the stock note.
- Excel export/import now includes the new products, the package list (Package Setup sheet), the price change log (Price Changes sheet) and each order's price snapshot.
- FIX: Package quick-add buttons on the Sell screen did nothing in V.001. They work again.
- Fix: Face Serum / Eye Cream swap is now built into the package contents. Edit a package to change it.

## LITE 121326 V.001 (first release)
- Tap-to-sell cart: package quick-add buttons, product tiles, per-piece purchase for capsule products, discount (% or amount), payment (Cash, GCash, Bank, Utang), partial payments.
- Sales log with Void (reason required) and + Payment.
- Stock: load and export Excel (same 13-sheet format as the i-fern tracker), add stock, stock count, re-orders at DP, packages and prices.
- Customers tab with follow-up dates (default 30 days), notes and Contacted button.
- Summary with date ranges (today, yesterday, 7 days, this/last month, custom, all), summary text and report export.
- Printing: A4 landscape order checklist, optional adult patient counseling guide, copy receipt text, reprint from the Sales tab.
- License: 20-order trial, then a signed license key locked to the dealer name.
- Fix: Sales-tab Print now has the counseling guide tick.
- Added HOW TO USE guide (PDF and HTML) with screenshots.
