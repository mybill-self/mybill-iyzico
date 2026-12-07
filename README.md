# iyzico for MyBill

Cards and iyzico wallet payments in Turkey through the iyzico Checkout Form, verified with the payment detail API.

This is the official iyzico payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- iyzico website: https://www.iyzico.com
- iyzico API documentation: https://docs.iyzico.com

## What it does

- Signed webhook notifications

## Supported currencies

TRY, USD, EUR and GBP

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **iyzico** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the iyzico credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Secret Key | password | Yes |
| Payment page language | select | No |
| Default buyer identity number | text | No |

- **Default buyer identity number** — iyzico requires a buyer identity number (TC Kimlik No). MyBill does not store one, so this value is sent for every buyer. Default 11111111111.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-iyzico/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
