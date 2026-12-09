# 🚐 EzShuttle Quick Bookings API Specification Version 2.4

![Specification Version](https://img.shields.io/badge/Specification-v2.4-blue)
![Quick Bookings API Version](https://img.shields.io/badge/API-v1.5-brightgreen)
![Authentication](https://img.shields.io/badge/Authentication-HTTP%20Basic-orange)
![Format](https://img.shields.io/badge/Format-JSON%20%7C%20PDF-lightgrey)

Production integration reference for the **EzShuttle Quick Bookings API** (`version 1.5`), covering location resolution, quoting, booking lifecycle management, error handling, and real-time webhook notifications.

---

## 📋 Table of Contents

- [🧭 Endpoint Overview](#-endpoint-overview)
- [🌐 1. Base API URL](#-1-base-api-url)
- [🔐 2. Authorization](#-2-authorization)
- [📍 3. Location Finder](#-3-locationfinder)
- [💰 4. Quick Quotes](#-4-quickquotes)
- [📊 5. Quick Multi Quotes](#-5-quickmultiquotes)
- [🚕 6. Quick Bookings (Create)](#-6-quickbookings-create)
- [❌ 7. Quick Bookings (Cancel)](#-7-quickbookings-cancel)
- [🔍 8. Quick Bookings (Get)](#-8-quickbookings-get)
- [📄 9. Quick Confirmations (Get)](#-9-quickconfirmations-get)
- [🧾 10. Update Purchase Order Request](#-10-updatepurchaseorderrequest)
- [👤 11. Update Passenger Details Request](#-11-updatepassengerdetailsrequest)
- [🔄 12. Update Primary Trip Quote Request](#-12-updateprimarytripquoterequest)
- [🔁 13. Update Return Trip Quote Request](#-13-updatereturntripquoterequest)
- [🔗 14. Quick Client Reference Lookup](#-14-quickclientreferencelookup)
- [💳 15. Vault Card (Get)](#-15-vaultcard-get)
- [⚠️ 16. Error Codes](#-16-error-codes)
- [🔔 17. Webhook](#-17-webhook)

---

## 🧭 Endpoint Overview

| Method | Endpoint | Description | Section |
| :--- | :--- | :--- | :--- |
| 🟢 `GET` | `/AutoComplete` | Search addresses and obtain a Google Place ID *(LocationFinder base URL)* | [📍 Location Finder](#-3-locationfinder) |
| 🟢 `GET` | `/GooglePlaceIdLookup` | Convert a Google Place ID or IATA code to an EzShuttle `EzPID` *(LocationFinder base URL)* | [📍 LocationFinder](#-3-locationfinder) |
| 🟢 `GET` | `/QuickQuotes/get` | Retrieve a single vehicle type quote in ZAR cents | [💰 Quick Quotes](#-4-quickquotes) |
| 🟢 `GET` | `/QuickMultiQuotes/get` | Retrieve quotes across available vehicle types (with optional availability & amendment flags) | [📊 QuickMultiQuotes](#-5-quickmultiquotes) |
| 🔵 `POST` | `/QuickBookings/post` | Create a new one-way or return reservation | [🚕 Quick Bookings (Create)](#-6-quickbookings-create) |
| 🔴 `DELETE` | `/QuickBookings/delete` | Cancel an existing reservation | [❌ Quick Bookings (Cancel)](#-7-quickbookings-cancel) |
| 🟢 `GET` | `/QuickBookings/get` | Retrieve reservation details by EzShuttle reference ID | [🔍 Quick Bookings (Get)](#-8-quickbookings-get) |
| 🟢 `GET` | `/QuickConfirmations/get` | Download a reservation confirmation as a PDF | [📄 Quick Confirmations (Get)](#-9-quickconfirmations-get) |
| 🔵 `POST` | `/UpdatePurchaseOrderRequest/post` | Update the purchase order number on an existing reservation | [🧾 Update Purchase Order Request](#-10-updatepurchaseorderrequest) |
| 🔵 `POST` | `/UpdatePassengerDetailsRequest/post` | Update passenger contact details on an existing reservation | [👤 Update Passenger Details Request](#-11-updatepassengerdetailsrequest) |
| 🔵 `POST` | `/UpdatePrimaryTripQuoteRequest/post` | Amend the primary leg of a reservation using an amendment `QuoteId` | [🔄 Update Primary Trip Quote Request](#-12-updateprimarytripquoterequest) |
| 🔵 `POST` | `/UpdateReturnTripQuoteRequest/post` | Amend the return leg of a round-trip reservation using an amendment `QuoteId` | [🔁 Update Return Trip Quote Request](#-13-updatereturntripquoterequest) |
| 🟢 `GET` | `/QuickClientReferenceLookup/get/{clientReservationId}` | Look up an EzShuttle `ReferenceId` using your `ClientReservationId` | [🔗 Quick Client Reference Lookup](#-14-quickclientreferencelookup) |
| 🟢 `GET` | `/VaultCard/get` | Retrieve saved PayVault payment cards belonging to the authenticated user | [💳 Vault Card (Get)](#-15-vaultcard-get) |

---

## 🌐 1. Base API URL

All endpoints documented in this guide-except the **LocationFinder** and **VehicleType** services-use the following base URL:

| Service | Base URL |
| :--- | :--- |
| **Quick Bookings API** *(default)* | `https://api.ezshuttle.co.za/ezx/quickbooking/api/` |
| **Location Finder API** | `https://api.ezshuttle.co.za/ezx/locationfinder/api/` |
| **Vehicle Type Reference** | `https://api.ezshuttle.co.za/ezx/quote/api/VehicleType` |

---

## 🔐 2. Authorization

API authorization uses **HTTP Basic Authentication** to maintain compatibility with legacy partner applications.

- Use the same **username** and **password** you use to sign in to the [EzShuttle Client Portal](https://clientportal.ezshuttle.co.za).
- If you do not yet have an account, select **Want to open an account** on the Client Portal login page to apply.
- Include the `Authorization` header with every request:

```http
Authorization: Basic <base64(username:password)>
```

---

## 📍 3. Location Finder

EzShuttle endpoints accept either **Google Place IDs** (from Google Places Autocomplete) or **EzShuttle Place IDs** (`EzPID` from the LocationFinder API).

Using `EzPID` values resolved via the LocationFinder service is strongly recommended for the following reasons:

1. Results are automatically filtered to locations serviced by EzShuttle.
2. Built-in handling of **IATA airport codes** for airport pickups and drop-offs.
3. Lower latency during quote generation and reservation creation.

> [!TIP]
> We recommend pairing the LocationFinder endpoints with a lightweight autocomplete library such as [autoComplete.js](https://github.com/TarekRaafat/autoComplete.js).
> A basic jQuery working demo is available under the folder `Samples/LocationFinder`.

### AutoComplete Service

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Base URL** | `https://api.ezshuttle.co.za/ezx/locationfinder/api/` |
| **Endpoint** | `/AutoComplete` |
| **Headers** | `Content-Type: application/json` |

#### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `querytext` | `string` | Yes | Search text entered by the user. |
| `sessionid` | `string` | Yes | Unique session identifier for each lookup session. |
| `partnerKey` | `string` | Yes | Partner key supplied upon account creation. |

#### Response (`200 OK`)

```json
{
  "displayName": "Sandton City, Rivonia Road, Sandhurst, Sandton, South Africa",
  "googlePlaceId": "ChIJu6K6ei1zlR4RS3iNn8RaO24"
}
```

### GooglePlaceIdLookup Service

Once a `googlePlaceId` is obtained from the `AutoComplete` service, convert it to an EzShuttle Place ID (`EzPID`).

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Base URL** | `https://api.ezshuttle.co.za/ezx/locationfinder/api/` |
| **Endpoint** | `/GooglePlaceIdLookup` |
| **Headers** | `Content-Type: application/json` |

#### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `googlePlaceId` | `string` | Yes | Google Place ID returned by `AutoComplete`, or an IATA airport code string. |
| `sessionId` | `string` | Yes | Unique session identifier (must match the `sessionid` used in the `AutoComplete` call). |

> [!NOTE]
> **IATA Format (Airports):** For airport locations, pass `|IATA|***` as the `googlePlaceId` parameter, where `***` is the 3-letter IATA airport code (for example, `|IATA|PLZ`).

#### Response (`200 OK` - `EzPID`)

```text
EZKnYwMDEqMnwtMjYuMTY1NTA4Nzk5OTk5OTl8MjguMTQwNzkxMnwtMXw0OXw3OSBCb2VpbmcgUmQgRSwgQmVkZm9yZHZpZXcsIEdlcm1pc3RvbiwgMjAwNywgU291dGggQWZyaWNhfDEwMDR8MXwxMC4yNzExfA==
```

---

## 💰 4. Quick Quotes

Retrieves a price quote for a single specified vehicle type.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickQuotes/get` |
| **Request Headers** | `Content-Type: application/json` |
| **Response Headers** | `Content-Type: text/plain` |

### Query Parameters

| Parameter | Type | Required | Example | Description |
| :--- | :--- | :--- | :--- | :--- |
| `pickupDateTime` | `datetime` | Yes | `2027-04-14T04:00:00` or `2027-04-14T04:00:00Z` | SAST (`+02:00`) or UTC (`Z`) pickup date and time. |
| `pickupPlaceId` | `string` | Yes | `ChIJwymiBTgUlR4R1iEoeUAcv7M` | Pickup Google Place ID or EzShuttle `EzPID`. |
| `destinationPlaceId` | `string` | Yes | `ChIJ3XLuZMcPlR4RXSWvBLcK5o8` | Destination Google Place ID or EzShuttle `EzPID`. |
| `vehicleType` | `int` | Yes | `1` | Vehicle type code (see [Recommended Vehicle Type Codes](#recommended-vehicle-type-codes)). |
| `numberOfPassengers` | `int` | Yes | `1` | Passenger count (`min: 1`, `max: 13`). |
| `includeBabySeat` | `bool` | Yes | `false` | Set to `true` if a baby seat is requested. |
| `includeTrailer` | `bool` | Yes | `false` | Set to `true` if a luggage trailer is requested. |
| `returnPickupDateTime` | `datetime` | No | `2027-04-14T08:00:00.000Z` | Return pickup date and time. Omit or pass `null` for a one-way reservation. |

### Response (`200 OK`)

```text
50000
```

The response body is the quoted amount in **ZAR cents** (for example, `50000` equals **R 500.00**).

### Recommended Vehicle Type Codes

| Type Code | Max Passengers | Vehicle Category |
| :---: | :---: | :--- |
| `1` | 3 pax | Sedan |
| `3` | 9 pax | Minibus (9 pax) |
| `4` | 13 pax | Minibus (13 pax) |

> [!TIP]
> All supported vehicle types-including vehicle thumbnail URLs-can be retrieved dynamically from `https://api.ezshuttle.co.za/ezx/quote/api/VehicleType`.
> Ignore vehicles other then the recommended codes above.

---

## 📊 5. Quick Multi Quotes

Retrieves quotes across multiple vehicle types in a single request, including quote IDs, cancellation deadlines, and optional online booking availability checks.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickMultiQuotes/get` |
| **Headers** | `Content-Type: application/json` |

### Query Parameters

| Parameter | Type | Required | Default | Example | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `pickupDateTime` | `datetime` | Yes | - | `2027-04-14T04:00:00` | UTC DateTime. Any timezone or offset passed is stripped from the request. |
| `pickupPlaceId` | `string` | Yes | - | `ChIJwymiBTgUlR4R1iEoeUAcv7M` | Pickup Google Place ID or EzShuttle `EzPID`. |
| `destinationPlaceId` | `string` | Yes | - | `ChIJ3XLuZMcPlR4RXSWvBLcK5o8` | Destination Google Place ID or EzShuttle `EzPID`. |
| `numberOfPassengers` | `int` | Yes | - | `1` | Passenger count (`min: 1`, `max: 13`). |
| `includeBabySeat` | `bool` | Yes | - | `false` | Set to `true` if a baby seat is requested. |
| `includeTrailer` | `bool` | Yes | - | `false` | Set to `true` if a luggage trailer is requested. |
| `returnPickupDateTime` | `datetime` | No | `null` | `2027-04-14T08:00:00.000Z` | Return pickup date and time. Omit or pass `null` for a one-way trip. |
| `includeAvailabilityCheck` | `bool` | No | `false` | `true` | Set to `true` to perform an online booking availability check. |

### Response (`200 OK`)

```json
[
  {
    "PrimaryTripQuoteId": "d941c276-062c-48df-9d2b-601db2574966",
    "ReturnTripQuoteId": "c8b58b75-5337-4f64-9c42-f9fa94b7274e",
    "TotalAmountInCents": 70000,
    "VehicleTypeId": 1,
    "VehicleTypeName": "Comfort - Sedan (3 seater)",
    "VehicleTypePax": 3,
    "TermsAndConditionsUrl": "https://www.ezshuttle.co.za/terms.html",
    "CancelAllowedDeadlineMinutes": 30,
    "CancelBillableDeadlineMinutes": 120,
    "IsAvailableForOnlinebookingPrimary": true,
    "IsAvailableForOnlinebookingReturn": true
  },
  {
    "PrimaryTripQuoteId": "b4dec742-2ffd-499c-8f0b-0a2ab63a32d3",
    "ReturnTripQuoteId": "291bb893-e084-4fd0-a0ec-b0b915a9bca5",
    "TotalAmountInCents": 105000,
    "VehicleTypeId": 2,
    "VehicleTypeName": "Business - Sedan (3 seater)",
    "VehicleTypePax": 3,
    "TermsAndConditionsUrl": "https://www.ezshuttle.co.za/terms.html",
    "CancelAllowedDeadlineMinutes": 30,
    "CancelBillableDeadlineMinutes": 120,
    "IsAvailableForOnlinebookingPrimary": true,
    "IsAvailableForOnlinebookingReturn": true
  },
  {
    "PrimaryTripQuoteId": "ed0cee4e-dd9c-4604-a11c-88845310c227",
    "ReturnTripQuoteId": "d37b3d87-1e33-4063-85df-1a2354e7e2d5",
    "TotalAmountInCents": 106000,
    "VehicleTypeId": 3,
    "VehicleTypeName": "Comfort - Van (9 seater)",
    "VehicleTypePax": 9,
    "TermsAndConditionsUrl": "https://www.ezshuttle.co.za/terms.html",
    "CancelAllowedDeadlineMinutes": 30,
    "CancelBillableDeadlineMinutes": 120,
    "IsAvailableForOnlinebookingPrimary": true,
    "IsAvailableForOnlinebookingReturn": true
  },
  {
    "PrimaryTripQuoteId": "1110f22d-4a7f-4e30-b2b9-5975aed48c0d",
    "ReturnTripQuoteId": "90996938-303c-4398-ad53-154ac2b308ce",
    "TotalAmountInCents": 106000,
    "VehicleTypeId": 4,
    "VehicleTypeName": "Comfort - Minibus (13 seater)",
    "VehicleTypePax": 13,
    "TermsAndConditionsUrl": "https://www.ezshuttle.co.za/terms.html",
    "CancelAllowedDeadlineMinutes": 30,
    "CancelBillableDeadlineMinutes": 120,
    "IsAvailableForOnlinebookingPrimary": true,
    "IsAvailableForOnlinebookingReturn": true
  }
]
```

---

## 🚕 6. Quick Bookings (Create)

Creates a new one-way or return reservation.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `POST` |
| **Endpoint** | `/QuickBookings/post` |
| **Headers** | `Content-Type: application/json` |

### Request Body Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `PickupPlaceId` | `string` | Yes | Google Place ID or EzShuttle `EzPID` for pickup. |
| `DestinationPlaceId` | `string` | Yes | Google Place ID or EzShuttle `EzPID` for destination. |
| `PickupDisplayAddress` | `string` | No | Additional address notes appended to the pickup location address. |
| `DestinationDisplayAddress` | `string` | No | Additional address notes appended to the destination location address. |
| `PickupFlightNumber` | `string` | Conditional | Compulsory when the primary pickup or drop-off is an airport. |
| `ReturnPickupFlightNumber` | `string` | Conditional | Compulsory when the return pickup or drop-off is an airport. |
| `PickupDateTime` | `datetime` | Yes | UTC DateTime (timezone/offset is stripped from request). Example for 09:00 AM SAST: `2027-03-14T07:00:00`. |
| `ReturnPickupDateTime` | `datetime` | No | Return pickup UTC DateTime. Pass `null` for a one-way reservation. |
| `NumberOfPassengers` | `int` | Yes | Passenger count (`min: 1`, `max: 13`). |
| `VehicleType` | `int` | Yes | Vehicle type code. |
| `IncludeBabySeat` | `bool` | Yes | Whether a baby seat is requested. |
| `IncludeTrailer` | `bool` | Yes | Whether a trailer is requested. |
| `SpecialInstructions` | `string` | No | Additional driver or booking instructions. |
| `PaymentMethod` | `string` | Yes | Payment type code (`"4"` = Account, `"5"` = Credit Card). Only Account and Credit Card are supported. |
| `UseVaultCard` | `bool` | Conditional | Set to `true` to pay using a saved PayVault card. **Required to be `true`** when `PaymentMethod` is `"5"` (Credit Card); must be `false` for `"4"` (Account). Defaults to `false`. |
| `SelectedVaultCardId` | `guid?` | No | Optional UUID of a specific saved PayVault card (from [`VaultCard (Get)`](#-15-vaultcard-get)). When `UseVaultCard` is `true` and this is omitted or `null`, the authenticated user's default saved card is used. Must be `null` when `UseVaultCard` is `false`. |
| `SelectedVaultCardCVV` | `string` | Conditional | Required 3 or 4-digit numeric CVV string when `UseVaultCard` is `true` (sent as a string to preserve leading zeroes). Must be `null`/omitted when `UseVaultCard` is `false`. |
| `Name` | `string` | Yes | Passenger first name. |
| `Surname` | `string` | Yes | Passenger surname. |
| `Cell` | `string` | Yes | Passenger mobile number (single MSISDN in international format, e.g. `+27123456789`). |
| `Email` | `string` | Yes | Single valid passenger email address. |
| `PurchaseOrder` | `string` | No | Client-defined purchase order reference. |
| `CostCentre` | `string` | No | Client-defined cost centre reference. |
| `ClientReservationId` | `string` | No *(Recommended)* | Unique client-defined system reference used for idempotency of Reservations. |

### Payment Selection & Validation Rules

| `PaymentMethod` | `UseVaultCard` | `SelectedVaultCardId` | `SelectedVaultCardCVV` | Behaviour |
| :---: | :---: | :---: | :---: | :--- |
| `"4"` (Account) | `false` | `null` | `null` | Standard Account booking flow (no card payment). |
| `"5"` (Credit Card) | `true` | `null` | 3-4 digits | Pre-validates default saved card, creates trip(s), and charges the user's **default** PayVault card. |
| `"5"` (Credit Card) | `true` | Provided (`Guid`) | 3-4 digits | Pre-validates selected saved card ownership & expiry, creates trip(s), and charges the **selected** PayVault card. |
| `"5"` (Credit Card) | `false` | Any | Any | **Rejected immediately** (`errorCode: 120`, `InvalidPaymentMethodOrVaultUsage`). |
| `"5"` (Credit Card) | `true` | Any | Missing / invalid | **Rejected immediately** (`errorCode: 121`, `InvalidVaultCardCvv`). |
| `"4"` (Account) or Other | `true` (or non-null card/CVV) | Any | Any | **Rejected immediately** (`errorCode: 120`, `InvalidPaymentMethodOrVaultUsage`). |

> [!IMPORTANT]
> - **Pre-booking validation:** Payment method, `UseVaultCard`, CVV format (`3` or `4` numeric digits), saved card existence/ownership (`errorCode: 122`), and card expiry (`errorCode: 123`) are all validated **before** creating any contact or trip.
> - **Automatic rollback on failed payment:** For Credit Card bookings, the reservation is created first and then charged via PayVault. If payment is not confirmed (`ErrorProcessingVaultPayment`, `errorCode: 301`), the newly created reservation is **immediately cancelled** and `400 Bad Request` is returned.
> - **CVV security & `IsPaid`:** `SelectedVaultCardCVV` is never persisted, cached, logged, or returned in the response. `IsPaid` is updated asynchronously by the payment service webhook rather than synchronously on the booking response.

### Request Example

```json
{
  "PickupPlaceId": "ChIJwymiBTgUlR4R1iEoeUAcv7M",
  "DestinationPlaceId": "ChIJ3XLuZMcPlR4RXSWvBLcK5o8",
  "PickupDisplayAddress": "Cape Town International Airport",
  "DestinationDisplayAddress": "Camps Bay Beach, Cape Town, 8005, South Africa",
  "PickupFlightNumber": "BA01",
  "ReturnPickupFlightNumber": null,
  "PickupDateTime": "2027-04-14T07:00:00",
  "ReturnPickupDateTime": null,
  "NumberOfPassengers": 1,
  "VehicleType": 1,
  "IncludeBabySeat": false,
  "IncludeTrailer": false,
  "SpecialInstructions": null,
  "PaymentMethod": "4",
  "UseVaultCard": false,
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123456789",
  "Email": "richard@mailinator.com",
  "PurchaseOrder": "PO1234",
  "CostCentre": "C04321",
  "ClientReservationId": "NC123456"
}
```

#### Credit Card (PayVault) Request Example

```json
{
  "PickupPlaceId": "ChIJwymiBTgUlR4R1iEoeUAcv7M",
  "DestinationPlaceId": "ChIJ3XLuZMcPlR4RXSWvBLcK5o8",
  "PickupDisplayAddress": "Camps Bay Beach, Cape Town, 8005, South Africa",
  "DestinationDisplayAddress": "Cape Town International Airport",
  "PickupFlightNumber": "",
  "ReturnPickupFlightNumber": "BA01",
  "PickupDateTime": "2027-04-14T07:00:00",
  "ReturnPickupDateTime": null,
  "NumberOfPassengers": 1,
  "VehicleType": 1,
  "IncludeBabySeat": false,
  "IncludeTrailer": false,
  "SpecialInstructions": null,
  "PaymentMethod": "5",
  "UseVaultCard": true,
  "SelectedVaultCardId": "02150f4b-8a2c-7d1e-b510-9c4f02a49688",
  "SelectedVaultCardCVV": "123",
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123456789",
  "Email": "richard@mailinator.com",
  "ClientReservationId": "CC123456"
}
```

### Response (`200 OK`)

```json
{
  "PickupPlaceId": "ChIJuUZtdVNmzB0R-7OvUK-IBzE",
  "DestinationPlaceId": "ChIJvQtA90JFzB0RkF7P43l1SEA",
  "PickupDisplayAddress": "Camps Bay Beach, Cape Town, 8005, South Africa",
  "DestinationDisplayAddress": "Cape Town International Airport",
  "PickupFlightNumber": "",
  "ReturnPickupFlightNumber": "BA01",
  "PickupDateTime": "2027-04-06T19:00:00",
  "ReturnPickupDateTime": "2027-04-07T19:00:00",
  "NumberOfPassengers": 1,
  "VehicleType": 1,
  "IncludeBabySeat": false,
  "IncludeTrailer": false,
  "SpecialInstructions": "DropOff FN: BA01, Booking Person Name:Richard, Booking Person Tel:+27123456789",
  "PaymentMethod": "4",
  "ContactId": 1902792,
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123456789",
  "Email": "richard@mailinator.com",
  "VatNumber": null,
  "Address": null,
  "PurchaseOrder": "PO1234",
  "CostCentre": null,
  "ReservationStatus": null,
  "Voucher": null,
  "ReferenceId": 2102250,
  "TripPnr": "JBK07DHZ",
  "ReturnTripPnr": "50UXA3YQ",
  "IsPaid": false,
  "CostInCents": 88200,
  "IsInPast": false,
  "IsCancelled": false,
  "ClientReservationId": "CI123456",
  "InvoiceNumber": null
}
```

> [!NOTE]
> `ReferenceId` (`int`) is the authoritative EzShuttle reservation identifier returned upon creation.

---

## ❌ 7. Quick Bookings (Cancel)

Cancels an existing reservation by its EzShuttle `ReferenceId`.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `DELETE` |
| **Endpoint** | `/QuickBookings/delete` |
| **Headers** | `Content-Type: application/json` |

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `reference` | `int` | Yes | EzShuttle reservation `ReferenceId`. |

### Response (`200 OK`)

```text
Reservation Has Been Deleted For Id = 123456
```

---

## 🔍 8. Quick Bookings (Get)

Retrieves the full details of an existing reservation.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickBookings/get` |
| **Headers** | `Content-Type: application/json` |

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `reference` | `int` | Yes | EzShuttle reservation `ReferenceId`. |

### Response (`200 OK`)

```json
{
  "PickupPlaceId": "ChIJwymiBTgUlR4R1iEoeUAcv7M",
  "DestinationPlaceId": "ChIJ3XLuZMcPlR4RXSWvBLcK5o8",
  "PickupDisplayAddress": "Cape Town International Airport",
  "DestinationDisplayAddress": "Entrance 4, Cape of Good Hope, Cape Town, South Africa",
  "PickupFlightNumber": "BA01",
  "ReturnPickupFlightNumber": null,
  "PickupDateTime": "2027-04-14T07:00:00",
  "ReturnPickupDateTime": null,
  "NumberOfPassengers": 1,
  "VehicleType": 1,
  "IncludeBabySeat": false,
  "IncludeTrailer": false,
  "SpecialInstructions": null,
  "PaymentMethod": "4",
  "ContactId": 12345,
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123456789",
  "Email": "richard@mailinator.com",
  "VatNumber": null,
  "Address": null,
  "PurchaseOrder": "PO4321",
  "CostCentre": "CO1234", 
  "ReservationStatus": null,
  "Voucher": null,
  "ReferenceId": 123456,
  "TripPnr": "EZ123456",
  "ReturnTripPnr": "",
  "IsPaid": false,
  "CostInCents": 50000,
  "IsInPast": false,
  "IsCancelled": false,
  "ClientReservationId": "PR123456",
  "InvoiceNumber": null
}
```

---

## 📄 9. Quick Confirmations (Get)

Downloads a booking confirmation document in PDF format.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickConfirmations/get?reference={reference}` |
| **Response Headers** | `Content-Type: application/pdf` |

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `reference` | `int` | Yes | EzShuttle reservation `ReferenceId`. |

### Response (`200 OK`)

Binary PDF file stream (`application/pdf`).

---

## 🧾 10. Update Purchase Order Request

Updates the purchase order reference for an existing reservation.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `POST` |
| **Endpoint** | `/UpdatePurchaseOrderRequest/post` |
| **Headers** | `Content-Type: application/json` |

### Request Body Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ReferenceId` | `int` | Yes | EzShuttle reservation `ReferenceId`. |
| `PurchaseOrder` | `string` | Yes | Updated purchase order value. |

### Request Example

```json
{
  "ReferenceId": 123456,
  "PurchaseOrder": "New Updated Purchase Order"
}
```

### Response (`200 OK`)

```json
true
```

---

## 👤 11. Update Passenger Details Request

Updates passenger contact details (`Name`, optional `Surname`, `Cell`, and `Email`) for an existing reservation by `ReferenceId`. 
Allowed for all authenticated users, including those using the PO-authorization workflow.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `POST` |
| **Endpoint** | `/UpdatePassengerDetailsRequest/post` |
| **Headers** | `Content-Type: application/json` |

### Request Body Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ReferenceId` | `int` | Yes | EzShuttle reservation `ReferenceId`. |
| `Name` | `string` | Yes | Passenger first name. |
| `Surname` | `string` | No | Recommended to send the Passenger surname. If omitted, only `Name` is used. |
| `Cell` | `string` | Yes | Valid mobile number in international format (e.g., `+27123456789`). |
| `Email` | `string` | Yes | Valid passenger email address. |

### Request Example

```json
{
  "ReferenceId": 123456,
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123456789",
  "Email": "richard@mailinator.com"
}
```

### Response (`200 OK`)

```json
true
```

---

## 🔄 12. Update Primary Trip Quote Request

Amends the **primary (first) leg** of an existing reservation using a `QuoteId` obtained from [`Quick Multi Quotes`](#-5-quickmultiquotes). Performs availability (`BlockTrip`), vehicle capacity, deadline, and PO-authorization checks before applying the quote, and returns `true` on success (or `{ "errorCode": ... }` on `400 Bad Request`).

> [!IMPORTANT]
> **PO-Auth Users (`CancelIfMissingPo`):** Requests from accounts with the PO Authorization Workflow enabled are rejected with `errorCode: 119` (`AmendmentsNotAllowedForPOAuthUser`).

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `POST` |
| **Endpoint** | `/UpdatePrimaryTripQuoteRequest/post` |
| **Headers** | `Content-Type: application/json` |

### Request Body Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ReferenceId` | `int` | Yes | EzShuttle reservation `ReferenceId`. |
| `QuoteId` | `guid` | Yes | Amendment quote ID returned by `QuickMultiQuotes`. |

### Request Example

```json
{
  "ReferenceId": 123456,
  "QuoteId": "d941c276-012c-40df-8d2b-602db2575906"
}
```

### Response (`200 OK`)

```json
true
```

---

## 🔁 13. Update Return Trip Quote Request

Amends the **return (second) leg** of an existing round-trip reservation using a `QuoteId` obtained from [`Quick Multi Quotes`](#-5-quickmultiquotes). Performs availability (`BlockTrip`), vehicle capacity, deadline, and PO-authorization checks before applying the quote, and returns `true` on success (or `{ "errorCode": ... }` on `400 Bad Request`).

> [!NOTE]
> - If the reservation is one-way (has no return leg), `errorCode: 65` (`ReservationOrTripNotFound`) is returned.
> - If the user's account has the PO Authorization Workflow enabled, `errorCode: 119` (`AmendmentsNotAllowedForPOAuthUser`) is returned.
> - When calling `QuickMultiQuotes` for a single return leg only, pass the returned `PrimaryTripQuoteId` as `QuoteId`.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `POST` |
| **Endpoint** | `/UpdateReturnTripQuoteRequest/post` |
| **Headers** | `Content-Type: application/json` |

### Request Body Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ReferenceId` | `int` | Yes | EzShuttle reservation `ReferenceId`. |
| `QuoteId` | `guid` | Yes | Amendment quote ID returned by `QuickMultiQuotes`. |

### Request Example

```json
{
  "ReferenceId": 123456,
  "QuoteId": "d551c486-064c-41df-8d4b-602db2505906"
}
```

### Response (`200 OK`)

```json
true
```

---

## 🔗 14. Quick Client Reference Lookup

Resolves a client-defined `ClientReservationId` to its corresponding EzShuttle `ReferenceId`.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickClientReferenceLookup/get/{clientReservationId}` |
| **Response Headers** | `Content-Type: text/plain` |

### Path Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `clientReservationId` | `string` | Yes | Client-defined reference passed when creating the booking via [`Quick Bookings (Create)`](#-6-quickbookings-create). |

### Responses

| Status Code | Body | Description |
| :--- | :--- | :--- |
| `200 OK` | `"123456"` or `"123456,789777,876666"` | Comma-delimited string containing all `ReferenceId`s found matching the supplied `clientReservationId`. |
| `404 Not Found` | *(empty)* | No booking found matching the supplied `clientReservationId`. |

> [!TIP]
> **Timeout Recovery:** If a network timeout occurs during booking creation, call this endpoint to verify whether the reservation was successfully created. Ensure every `ClientReservationId` submitted is **globally unique**-this endpoint returns the first matching booking found.

---

## 💳 15. Vault Card (Get)

Retrieves all saved in Vault payment cards belonging to the authenticated user. Returns an empty array (`[]`) with HTTP `200 OK` when no saved cards exist. Sensitive tokens, CVV and raw card numbers are never exposed.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/VaultCard/get` |
| **Headers** | `Content-Type: application/json` |

### Response (`200 OK`)

```json
[
  {
    "Id": "02150f4b-8a2c-7d1e-b510-9c4f02a49688",
    "MaskedCardNumber": "416501******0007",
    "CardExpiryMonth": 12,
    "CardExpiryYear": 2035,
    "CardHolderName": "Richard McIntyre",
    "CardType": "CC",
    "CardNetwork": "Visa",
    "CardLabel": "Personal",
    "IsDefault": true,
    "IsExpired": false
  }
]
```

### Response Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `Id` | `guid` | Saved card UUID identifier (pass as `SelectedVaultCardId` when booking). |
| `MaskedCardNumber` | `string` | Masked card number returned by PayGate PayVault. |
| `CardExpiryMonth` | `short` | Card expiry month (`1`-`12`). |
| `CardExpiryYear` | `short` | Four-digit card expiry year in YYYY format. |
| `CardHolderName` | `string` | Cardholder name on the saved card (if provided). |
| `CardType` | `string` | Payment method / type (e.g., `CC`, `DC`). |
| `CardNetwork` | `string` | Card network / brand (e.g., `Visa`, `MasterCard`, `Amex`, `Discover`, `Diners Club`, `JCB`). |
| `CardLabel` | `string` | User-assigned card label (defaults to `Personal`). |
| `IsDefault` | `bool` | `true` if this is the user's default saved card, when creating a booking with `UseVaultCard` with `true` and if not specified `SelectedVaultCardId` in the body then this default card will be used. |
| `IsExpired` | `bool` | `true` if the saved card has passed its expiry month / year. |

---

## ⚠️ 16. Error Codes

When an error occurs, the API returns an **HTTP `400 Bad Request`** response containing a JSON payload with details:

```json
{
  "errorCode": 83
}
```

Inspect the `errorCode` field against the tables below to diagnose the error.

### Validation Errors

| Error Code | Error Name |
| :---: | :--- |
| `46` | `SMSOrEmailNotificationFailure` |
| `47` | `BlockTripLuxuryVehicle` |
| `48` | `BlockTripOver3Passengers` |
| `49` | `BlockTripUnder4Passengers` |
| `50` | `BlockTrip` |
| `51` | `DestinationDestionationTrip` |
| `52` | `VehicleTypeUnknown` |
| `53` | `Trip24Hours` |
| `54` | `NoDropOff` |
| `55` | `NoPickup` |
| `56` | `NoPassenger` |
| `57` | `ParentClientInvalid` |
| `58` | `ParentClientBooking` |
| `59` | `InvalidClientPassenger` |
| `60` | `PassengerNotFound` |
| `61` | `ClientNotFound` |
| `62` | `ReservationIdNotNull` |
| `63` | `ReservationIsNull` |
| `64` | `ReservationClientNoLongerExist` |
| `65` | `ReservationOrTripNotFound` |
| `66` | `ReservationIdNullOrZero` |
| `67` | `NotificationTypeNotSpecified` |
| `68` | `QuoteConvertedAlreadyOrNotFound` |
| `69` | `TripTimeInvalid` |
| `70` | `PickupTimeIsNull` |
| `71` | `SuburbsOfficesInvalid` |
| `72` | `PricePlanNotFound` |
| `73` | `DestinationInvalid` |
| `74` | `SuburbInvalid` |
| `75` | `SuburbDestinationOfficesInvalid` |
| `76` | `NoAddressSpecified` |
| `77` | `UnauthorizedVehicleType` |
| `78` | `CancellationDeadlineExpired` |
| `79` | `AdhocTripsInternalError` |
| `80` | `CannotCancelPaidTrip` |
| `81` | `ReservationPaymentNotCreditCard` |
| `82` | `TripOutOfRangeOfOffice` |
| `83` | `TripOnlineDeadline` |
| `84` | `JhbPtaSuburbToSuburbNotSupported` |
| `85` | `SuburbOrDestinationNotFound` |
| `86` | `TrailerRequiresAdditionalPax` |
| `92` | `CancelTripLimitExceeded` |
| `94` | `QuoteNotAvailable` |
| `97` | `QuoteNotFound` |
| `98` | `GeneralValidationError` |
| `99` | `VehicleTypePaxMismatch` |
| `103` | `NotAllowedUpdateQuoteAfterPickup` |
| `115` | `CancelledTripUpdateNotAllowed` |
| `118` | `AccountBookingRestrictedAccess` |
| `119` | `AmendmentsNotAllowedForPOAuthUser` |
| `120` | `InvalidPaymentMethodOrVaultUsage` |
| `121` | `InvalidVaultCardCvv` |
| `122` | `VaultCardNotFound` |
| `123` | `VaultCardExpired` |
| `300` | `MultiTripReservationNotSupported` |

#### Vault Card & Payment Error Scenarios

| Error Code | Error Name | When Returned |
| :---: | :--- | :--- |
| `100` | `Unauthorized` | Authenticated caller lacks permission to access PayVault saved cards (`401`/`403` from VCS). |
| `120` | `InvalidPaymentMethodOrVaultUsage` | Unsupported `PaymentMethod`, `PaymentMethod = "5"` with `UseVaultCard = false`, or `UseVaultCard = true` / vault fields supplied with a non-credit-card `PaymentMethod`. |
| `121` | `InvalidVaultCardCvv` | `UseVaultCard = true` and `SelectedVaultCardCVV` is missing, empty, or not a 3- or 4-digit numeric string. |
| `122` | `VaultCardNotFound` | No default saved card exists for the user, or the supplied `SelectedVaultCardId` does not exist or does not belong to the authenticated user. |
| `123` | `VaultCardExpired` | The selected or default saved card has passed its expiry date. |
| `301` | `ErrorProcessingVaultPayment` | Reservation was created, but PayVault payment processing failed or was declined; the created reservation is immediately cancelled. |

### General Errors

| Error Code | Error Name |
| :---: | :--- |
| `99` | `GeneralError` |
| `100` | `Unauthorized` |
| `101` | `InternalServerError` |
| `102` | `ResourceNotFound` |
| `1000` | `AccountBlocked` |

### Process Errors

| Error Code | Error Name |
| :---: | :--- |
| `200` | `ErrorSendingSMSOrEmailNotification` |
| `300` | `ErrorProcessingPayment` |
| `301` | `ErrorProcessingVaultPayment` |

---

## 🔔 17. Webhook

You can register a webhook so that EzShuttle pushes real-time updates for trips booked under your account. Contact your account manager and provide the publicly accessible `HTTPS` URL exposed by your environment (for example, `https://www.mytravelcorp.com/api/ez_webhook`).

### Webhook Request Headers & Signature Verification

All webhook notifications are delivered as `HTTP POST` requests with a UTF-8 JSON body (`Content-Type: application/json; charset=utf-8`) and include the following headers:

| Header | Required | Description |
| :--- | :---: | :--- |
| `X-EzShuttle-EventId` | Always | Unique event identifier (UUID). Use this value for idempotency to deduplicate retried deliveries. |
| `X-EzShuttle-EventType` | Always | Internal event type identifier associated with the notification. |
| `X-Hub-Signature-256` | When configured | HMAC-SHA256 signature of the raw request body, formatted as `sha256=<lowercase-hex-digest>`. |

> [!NOTE]
> **Webhook Secret Key Management:** Webhook signing secrets are managed by EzShuttle and are not exposed or self-configurable via the API. 
> If you would like incoming webhook requests to be signed, share your secret key with your EzShuttle account manager during initial setup (or request a key update). Once configured, `X-Hub-Signature-256` will be included on every webhook request sent to your endpoint.

To verify the authenticity of a webhook request when a secret key is configured:

1. Read the **raw** UTF-8 request body bytes (before parsing or re-serializing the JSON).
2. Compute the **HMAC-SHA256** digest of those bytes using your configured secret key (UTF-8 encoded).
3. Format the digest as a **lowercase hexadecimal** string and prepend `sha256=`.
4. Compare the result with the `X-Hub-Signature-256` header using a **constant-time** string comparison to prevent timing attacks.

### Signature Verification Examples

#### C# (.NET)

```csharp
using System.Security.Cryptography;
using System.Text;

app.MapPost("/api/ez_webhook", async (HttpRequest request) =>
{
    var secret = Environment.GetEnvironmentVariable("EZ_WEBHOOK_SECRET")!;
    var signatureHeader = request.Headers["X-Hub-Signature-256"].FirstOrDefault();

    if (string.IsNullOrEmpty(signatureHeader) || !signatureHeader.StartsWith("sha256="))
        return Results.Unauthorized();

    // Read the raw UTF-8 request body bytes before deserializing
    using var ms = new MemoryStream();
    await request.Body.CopyToAsync(ms);
    var bodyBytes = ms.ToArray();

    var hash = HMACSHA256.HashData(Encoding.UTF8.GetBytes(secret), bodyBytes);
    var expected = "sha256=" + Convert.ToHexString(hash).ToLowerInvariant();

    var isValid = CryptographicOperations.FixedTimeEquals(
        Encoding.UTF8.GetBytes(expected),
        Encoding.UTF8.GetBytes(signatureHeader));

    if (!isValid)
        return Results.Unauthorized();

    var eventId = request.Headers["X-EzShuttle-EventId"].FirstOrDefault();
    var payload = Encoding.UTF8.GetString(bodyBytes);
    // TODO: Deduplicate by eventId, deserialize payload, and process the update

    return Results.Ok();
});
```

#### Node.js (Express)

```javascript
const crypto = require("crypto");
const express = require("express");
const app = express();

// Capture raw request body bytes before JSON parsing
app.post(
  "/api/ez_webhook",
  express.raw({ type: "application/json" }),
  (req, res) => {
    const secret = process.env.EZ_WEBHOOK_SECRET;
    const signatureHeader = req.get("X-Hub-Signature-256") || "";

    const digest = crypto
      .createHmac("sha256", secret)
      .update(req.body) // raw Buffer (UTF-8 bytes)
      .digest("hex");

    const expected = `sha256=${digest}`;
    const expectedBuf = Buffer.from(expected, "utf8");
    const receivedBuf = Buffer.from(signatureHeader, "utf8");

    if (
      expectedBuf.length !== receivedBuf.length ||
      !crypto.timingSafeEqual(expectedBuf, receivedBuf)
    ) {
      return res.status(401).send("Invalid signature");
    }

    const eventId = req.get("X-EzShuttle-EventId");
    const payload = JSON.parse(req.body.toString("utf8"));
    // TODO: Deduplicate by eventId and process payload.UpdateTypeId

    return res.sendStatus(200);
  }
);
```

### Delivery Timeouts & Retries

- **Request Timeout:** Each webhook delivery waits up to **10 seconds** for your endpoint to respond. Any non-`2xx` HTTP status code, timeout, or connection failure is treated as a failed delivery.
- **Retry Policy:** By default, failed deliveries are attempted up to **3 times** in total (1 initial delivery plus 2 retries) with increasing delays between attempts (**10s**, and **20s**).
- **Recommended Endpoint Behavior:** Respond with an HTTP `2xx` status code as quickly as possible (ideally before doing heavy downstream work, by queuing updates asynchronously) and use `X-EzShuttle-EventId` to safely deduplicate any retried deliveries.

### Webhook Payload Example

```json
{
  "PNR": "T0M7CRU50",
  "UpdateTypeId": 6,
  "PickupDateTime": "2026-12-14T19:30:00Z",
  "PickupDisplayAddress": "Cape Town International Airport",
  "DropOffDisplayAddress": "Taj Hotel & Suites",
  "PriceInCents": 9990000,
  "DriverName": "Tom Cruise",
  "DriverEta": "2026-12-14T19:29:00Z",
  "DriverPositionLatitude": -33.918861,
  "DriverPositionLongitude": 18.423300,
  "TripProgressPercentage": 0.98,
  "PreviousTripStatus": "OnRoute",
  "TripStatus": "OnRoute",
  "VehicleRegistration": "CA T0M-CRUS",
  "VehicleDescription": "Bugatti Chiron Super Sport (Black)",
  "IsCancelled": false,
  "MessageCreatedDateTimeUtc": "2026-12-14T19:09:30Z"
}
```

### Supported Update Type Codes (`UpdateTypeId`)

| `UpdateTypeId` | Event Name | Description |
| :---: | :--- | :--- |
| `1` | `Create` | New booking created. |
| `2` | `PickupTimeChanged` | Pickup date or time modified. |
| `3` | `PickupDropOffLocationChanged` | Pickup or drop-off location modified. |
| `4` | `DriverNameChanged` | Driver assigned (typically <= 3 hours before trip). |
| `5` | `DriverEtaChanged` | Driver ETA updated. |
| `6` | `DriverLocationChanged` | Driver position updated (trip is in progress). |
| `9` | `Cancelled` | Trip cancelled (supports cancellation without assigned driver). |
| `10` | `Driver5MinuteArrivalAlarm` | Driver is less than 5 minutes away from the pickup point. |
| `11` | `TripEndEtaChange` | Trip end ETA changed. |
| `12` | `TripProgressChanged` | Progress percentage updated (General client group `*` only). |
| `13` | `TripStatusChanged` | Status updated (General client group `*` only). |

### Currently Supported Updates via Webhook

Our system publishes webhook notifications for **all of the following update events**:

| `UpdateTypeId` | Event Name | Description |
| :---: | :--- | :--- |
| `1` | `Create` | Triggered when a new trip booking is successfully created. |
| `2` | `PickupTimeChanged` | Triggered when a trip's scheduled pickup date or time is updated. |
| `3` | `PickupDropOffLocationChanged` | Triggered when a trip's pickup or drop-off location is modified. |
| `4` | `DriverNameChanged` | Triggered when a driver is assigned or reassigned to a trip (typically within 3 hours of pickup). |
| `5` | `DriverEtaChanged` | Triggered when the assigned driver's estimated time of arrival (ETA) is updated during routing. |
| `6` | `DriverLocationChanged` | Triggered when the driver's GPS coordinates update while en route or on trip. |
| `9` | `Cancelled` | Triggered when a trip is cancelled (supports both assigned and unassigned trips). |
| `10` | `Driver5MinuteArrivalAlarm` | Triggered when the assigned driver is within 5 minutes of arriving at the pickup point. |
| `11` | `TripEndEtaChange` | Triggered when the estimated trip completion time (drop-off ETA) is updated. |

---

*For technical support and account management, please contact your EzShuttle account manager.*
