# Siunta Icons

153 open-source outline icons for online stores. *Siunta* is Lithuanian for "parcel".

Most icon sets have a truck and a box. This one also covers what a shop in the Baltics or the Nordics needs every day: **parcel lockers**, compartment sizes, pickup codes, return labels and cash on delivery.

![Siunta Icons](previews/1-cover.png)

![All icons](preview.png)

- 24 × 24 grid, 1.5 px stroke, round caps and joins
- `currentColor`, no fills, no masks: colour and size come from your CSS
- The same status marks across families (`-check`, `-x`, `-clock`, `-return`, `-search` …), so order states look consistent
- MIT licence, no attribution needed

## Families

| Family | Examples |
|---|---|
| Delivery | `parcel-locker`, `parcel-locker-open`, `compartment-s`, `package-return`, `truck-fast`, `pickup-point`, `tracking` |
| Packing | `fragile`, `keep-dry`, `dimensions`, `weight`, `pallet`, `eco-packaging` |
| Shopping | `cart-plus`, `bag-heart`, `store`, `online-store`, `restock`, `size-guide` |
| Payment | `card-check`, `cash-on-delivery`, `bank-transfer`, `installments`, `coupon-percent`, `receipt-return` |
| Codes and help | `pickup-code`, `scan-qr`, `order-check`, `delivery-24h`, `secure-checkout`, `easy-returns` |

## Use

Copy a file from [`icons/`](icons) and paste it inline:

```html
<button style="color:#0b63ce">
  <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">…</svg>
  Choose a parcel locker
</button>
```

`icons.json` lists every icon with its category and search tags.

## Author

Made by Justas at [Kokybiška svetainė](https://kokybiskasvetaine.lt), a web developer from Lithuania who builds [custom online stores](https://kokybiskasvetaine.lt/en/services/ecommerce-development/). Missing an icon? Open an issue.
