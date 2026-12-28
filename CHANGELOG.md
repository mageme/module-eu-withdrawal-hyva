## 1.2.1

+ New: Signed-in customers can find an order they placed as a guest by its order number and email, in a form below the order list on the storefront withdrawal page; the form appears with EU Withdrawal 1.3.1 or later
- Fix: Quantity fields on the storefront withdrawal form having no name for screen readers

## 1.2.0

+ New: On phones, the item step of the storefront withdrawal form keeps Total Refund and the Continue to Review button in a bar at the bottom of the screen
+ New: The storefront Find Your Order form shows a Check Your Inbox screen when the order link is sent by email, a contact us link when no order matches, and a message after too many attempts
- Fix: The storefront withdrawal confirmation screen having a second main page heading, read by search engines and screen readers
- Fix: The lock icon on the withdrawal card of the order page in the customer account sitting apart from the card heading
- Fix: An empty gap under the Find My Order button of the storefront order lookup form when no reCAPTCHA is shown there
* Change: Storefront withdrawal pages say withdrawal instead of return, in 22 languages; redo your theme's own translations of the old texts
* Other: Requires EU Withdrawal 1.3.0

## 1.1.0

+ New: Customers see the name and email of their withdrawal before confirming
+ New: Order lookup says the receipt goes to the email entered
- Fix: Review and confirmation steps show the legal deadlines, no prepaid label
- Fix: View Return Policy link shown when Return Shipping Notice is empty
- Fix: Confirming after adding a seal photo no longer fails
* Change: Confirmation steps use new texts; own translations need updating
* Other: Requires EU Withdrawal 1.2.0

## 1.0.12

- Fix: Return summary after submitting: VAT counted once, adjustment on its line

## 1.0.11

- Fix: Withdrawal pages styled on themes with the previous Tailwind generation
- Fix: Pending request note beside an item in the storefront language

## 1.0.10

+ New: Clickable steps at the top of the withdrawal page
- Fix: Qty and Reason labels on phones in the storefront language
* Other: Rebuild your theme's Tailwind styles after updating

## 1.0.9

+ New: Return summary lists the items, with each bundle part to send back
+ New: Confirmation page repeats the items, quantities and refund total
+ New: Download or service bundle parts marked "Nothing to send back"
- Fix: Empty return summary now explains why nothing can be withdrawn
* Change: Heading reads "Items to return" when there is nothing to pick
* Change: Parts of bundles returned whole show no price
* Other: Rebuild your theme's Tailwind styles after updating

## 1.0.8

- Fix: Bundle returned whole asks about the seal once, not per part
- Fix: No refund note when the only item is set aside for an opened seal
* Change: Full order mode note in a bordered info box

## 1.0.7

+ New: Bundle parts grouped under their bundle with their share of the price
- Fix: Correct refunds with discount codes, VAT display, delivery, large quantities
- Fix: Seal question now asked for sealed variants and bundle parts
* Change: An opened seal on a bundle part excludes the whole bundle
* Change: Refund summary VAT line is included in the amounts above it
* Change: Item table quantity columns read "Purchased" and "Returned"

## 1.0.6

+ New: Refund summary VAT follows your store's tax display setting
+ New: Withdrawal form uses your Hyvä theme's accent colour
- Fix: Items of blocked orders no longer shown as returnable

## 1.0.5

- Fix: Withdrawal page no longer fails with an older EU Withdrawal

## 1.0.4

* Other: Internal cleanup of inline scripts

## 1.0.3

+ New: Full order selection mode in the withdrawal form
+ New: Support for the Seal Photos step
- Fix: Final button reads "Confirm withdrawal" in the customer's language
* Change: Tidier withdrawal form layout on phones

## 1.0.2

- Fix: Refund summary includes order discounts and custom totals

## 1.0.1

+ New: Show More Orders in the order picker

## 1.0.0

+ New: Hyvä support: order lookup, withdrawal steps, account and order view
