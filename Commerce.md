# Commerce

Price books hold product prices per currency. Items can only be added, changed or removed while the price book is inactive. Payment links sell line items at a checkout page (`paymentLinkUrl`).

```powershell
$PriceBook = New-HubSpotPriceBook -Name 'Partner prices' -Currency USD
$Item = Add-HubSpotPriceBookItem -PriceBookId $PriceBook.id -ProductId 464302997740
Set-HubSpotPriceBookItem -PriceBookId $PriceBook.id -Id $Item.id -Price @{ USD = 49.99 }
Enable-HubSpotPriceBook -Id $PriceBook.id

$LineItem = @{ mode = 'FROM_PRODUCT'; productId = '464302997740'; quantity = 1; pricing = @{ pricingModel = 'FLAT'; prices = @(@{ currencyCode = 'USD'; price = '49.99' }) } }
$Link = New-HubSpotPaymentLink -Name 'Workshop ticket' -Currency USD -LineItem $LineItem
Set-HubSpotPaymentLink -Id $Link.id -Properties @{ expirationSettings = @{ maxPurchases = 20 } }
```
