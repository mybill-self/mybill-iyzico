# iyzico integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `iyzico`
- Class: `Modules\PaymentGateways\Iyzico\IyzicoGateway`
- Installed path: `modules/payment-gateways/iyzico/IyzicoGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key
- `secret_key` (password), required — Secret Key
- `locale` (select) — Payment page language
- `identity_number` (text) — Default buyer identity number. iyzico requires a buyer identity number (TC Kimlik No). MyBill does not store one, so this value is sent for every buyer. Default 11111111111.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
