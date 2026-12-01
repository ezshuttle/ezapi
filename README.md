# EzShuttle QuickBookings API v2.2

Production integration reference for the **EzShuttle QuickBookings API** (`v2.1`), covering location resolution, quoting, booking lifecycle management, error handling, and real-time webhook notifications.

---

## 📋 Table of Contents

- [Endpoint Overview](#endpoint-overview)
- [1. Base API URL](#1-base-api-url)
- [2. Authorization](#2-authorization)
- [3. LocationFinder](#3-locationfinder)
- [4. QuickQuotes](#4-quickquotes)
- [5. QuickMultiQuotes](#5-quickmultiquotes)
- [6. QuickBookings (Create)](#6-quickbookings-create)
- [7. QuickBookings (Cancel)](#7-quickbookings-cancel)
- [8. QuickBookings (Get)](#8-quickbookings-get)
- [9. QuickConfirmations (Get)](#9-quickconfirmations-get)
- [10. UpdatePurchaseOrderRequest](#10-updatepurchaseorderrequest)
- [11. UpdatePassengerDetailsRequest](#11-updatepassengerdetailsrequest)
- [12. UpdatePrimaryTripQuoteRequest](#12-updateprimarytripquoterequest)
- [13. UpdateReturnTripQuoteRequest](#13-updatereturntripquoterequest)
- [14. QuickClientReferenceLookup](#14-quickclientreferencelookup)
- [15. Error Codes](#15-error-codes)
- [16. Webhook](#16-webhook)

---

## Endpoint Overview

| Method | Endpoint | Description | Section |
| :--- | :--- | :--- | :--- |
| `GET` | `/AutoComplete` | Search addresses and obtain a Google Place ID *(LocationFinder base URL)* | [LocationFinder](#3-locationfinder) |
| `GET` | `/GooglePlaceIdLookup` | Convert a Google Place ID or IATA code to an EzShuttle `EzPID` *(LocationFinder base URL)* | [LocationFinder](#3-locationfinder) |
| `GET` | `/QuickQuotes/get` | Retrieve a single vehicle type quote in ZAR cents | [QuickQuotes](#4-quickquotes) |
| `GET` | `/QuickMultiQuotes/get` | Retrieve quotes across available vehicle types (with optional availability & amendment flags) | [QuickMultiQuotes](#5-quickmultiquotes) |
| `POST` | `/QuickBookings/post` | Create a new one-way or return reservation | [QuickBookings (Create)](#6-quickbookings-create) |
| `DELETE` | `/QuickBookings/delete` | Cancel an existing reservation | [QuickBookings (Cancel)](#7-quickbookings-cancel) |
| `GET` | `/QuickBookings/get` | Retrieve reservation details by EzShuttle reference ID | [QuickBookings (Get)](#8-quickbookings-get) |
| `GET` | `/QuickConfirmations/get` | Download a reservation confirmation as a PDF | [QuickConfirmations (Get)](#9-quickconfirmations-get) |
| `POST` | `/UpdatePurchaseOrderRequest/post` | Update the purchase order number on an existing reservation | [UpdatePurchaseOrderRequest](#10-updatepurchaseorderrequest) |
| `POST` | `/UpdatePassengerDetailsRequest/post` | Update passenger contact details on an existing reservation | [UpdatePassengerDetailsRequest](#11-updatepassengerdetailsrequest) |
| `POST` | `/UpdatePrimaryTripQuoteRequest/post` | Amend the primary leg of a reservation using an amendment `QuoteId` | [UpdatePrimaryTripQuoteRequest](#12-updateprimarytripquoterequest) |
| `POST` | `/UpdateReturnTripQuoteRequest/post` | Amend the return leg of a round-trip reservation using an amendment `QuoteId` | [UpdateReturnTripQuoteRequest](#13-updatereturntripquoterequest) |
| `GET` | `/QuickClientReferenceLookup/get/{clientReservationId}` | Look up an EzShuttle `ReferenceId` using your `ClientReservationId` | [QuickClientReferenceLookup](#14-quickclientreferencelookup) |

---

## 1. Base API URL

All endpoints documented in this guide-except the **LocationFinder** and **VehicleType** services-use the following base URL:

| Service | Base URL |
| :--- | :--- |
| **QuickBookings API** *(default)* | `https://api.ezshuttle.co.za/ezx/quickbooking/api/` |
| **LocationFinder API** | `https://api.ezshuttle.co.za/ezx/locationfinder/api/` |
| **VehicleType Reference** | `https://api.ezshuttle.co.za/ezx/quote/api/VehicleType` |

---

## 2. Authorization

API authorization uses **HTTP Basic Authentication** to maintain compatibility with legacy partner applications.

- Use the same **username** and **password** you use to sign in to the [EzShuttle Client Portal](https://clientportal.ezshuttle.co.za).
- If you do not yet have an account, select **Want to open an account** on the Client Portal login page to apply.
- Include the `Authorization` header with every request:

```http
Authorization: Basic <base64(username:password)>
```

---

## 3. LocationFinder

EzShuttle endpoints accept either **Google Place IDs** (from Google Places Autocomplete) or **EzShuttle Place IDs** (`EzPID` from the LocationFinder API).

Using `EzPID` values resolved via the LocationFinder service is strongly recommended for the following reasons:

1. Results are automatically filtered to locations serviced by EzShuttle.
2. Built-in handling of **IATA airport codes** for airport pickups and drop-offs.
3. Lower latency during quote generation and reservation creation.

> [!TIP]
> We recommend pairing the LocationFinder endpoints with a lightweight autocomplete library such as [autoComplete.js](https://github.com/TarekRaafat/autoComplete.js). A basic jQuery working demo is available under `Samples/LocationFinder`.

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

## 4. QuickQuotes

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
| `pickupDateTime` | `datetime` | Yes | `2027-03-29T07:00:00` or `2027-03-29T05:00:00Z` | SAST (`+02:00`) or UTC (`Z`) pickup date and time. |
| `pickupPlaceId` | `string` | Yes | `ChIJwymiBTgUlR4R1iEoeUAcv7M` | Pickup Google Place ID or EzShuttle `EzPID`. |
| `destinationPlaceId` | `string` | Yes | `ChIJ3XLuZMcPlR4RXSWvBLcK5o8` | Destination Google Place ID or EzShuttle `EzPID`. |
| `vehicleType` | `int` | Yes | `1` | Vehicle type code (see [Recommended Vehicle Type Codes](#recommended-vehicle-type-codes)). |
| `numberOfPassengers` | `int` | Yes | `1` | Passenger count (`min: 1`, `max: 13`). |
| `includeBabySeat` | `bool` | Yes | `false` | Set to `true` if a baby seat is requested. |
| `includeTrailer` | `bool` | Yes | `false` | Set to `true` if a luggage trailer is requested. |
| `returnPickupDateTime` | `datetime` | No | `2027-04-19T08:00:00.000Z` | Return pickup date and time. Omit or pass `null` for a one-way reservation. |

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

---

## 5. QuickMultiQuotes

Retrieves quotes across multiple vehicle types in a single request, including quote IDs, cancellation deadlines, and optional online booking availability checks.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickMultiQuotes/get` |
| **Headers** | `Content-Type: application/json` |

### Query Parameters

| Parameter | Type | Required | Default | Example | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `pickupDateTime` | `datetime` | Yes | - | `2027-03-29T07:00:00` | UTC DateTime. Any timezone or offset passed is stripped from the request. |
| `pickupPlaceId` | `string` | Yes | - | `ChIJwymiBTgUlR4R1iEoeUAcv7M` | Pickup Google Place ID or EzShuttle `EzPID`. |
| `destinationPlaceId` | `string` | Yes | - | `ChIJ3XLuZMcPlR4RXSWvBLcK5o8` | Destination Google Place ID or EzShuttle `EzPID`. |
| `numberOfPassengers` | `int` | Yes | - | `1` | Passenger count (`min: 1`, `max: 13`). |
| `includeBabySeat` | `bool` | Yes | - | `false` | Set to `true` if a baby seat is requested. |
| `includeTrailer` | `bool` | Yes | - | `false` | Set to `true` if a luggage trailer is requested. |
| `returnPickupDateTime` | `datetime` | No | `null` | `2027-04-19T08:00:00.000Z` | Return pickup date and time. Omit or pass `null` for a one-way trip. |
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

## 6. QuickBookings (Create)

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
| `PickupDateTime` | `datetime` | Yes | UTC DateTime (timezone/offset is stripped from request). Example for 09:00 AM SAST: `2027-07-28T07:00:00`. |
| `ReturnPickupDateTime` | `datetime` | No | Return pickup UTC DateTime. Pass `null` for a one-way reservation. |
| `NumberOfPassengers` | `int` | Yes | Passenger count (`min: 1`, `max: 13`). |
| `VehicleType` | `int` | Yes | Vehicle type code. |
| `IncludeBabySeat` | `bool` | Yes | Whether a baby seat is requested. |
| `IncludeTrailer` | `bool` | Yes | Whether a trailer is requested. |
| `SpecialInstructions` | `string` | No | Additional driver or booking instructions. |
| `PaymentMethod` | `string` | Yes | Payment type code (`"4"` = Account). |
| `ContactId` | `int` | No | Existing EzShuttle contact ID (populated by server in response). |
| `Name` | `string` | Yes | Passenger first name. |
| `Surname` | `string` | Yes | Passenger surname. |
| `Cell` | `string` | Yes | Passenger mobile number (single MSISDN in international format, e.g. `+27123460899`). |
| `Email` | `string` | Yes | Single valid passenger email address. |
| `VatNumber` | `string` | No | Passenger or billing VAT number. |
| `Address` | `string` | No | Passenger or billing address. |
| `PurchaseOrder` | `string` | No | Client-defined purchase order reference. |
| `CostCentre` | `string` | No | Client-defined cost centre reference. |
| `RequestedClientId` | `int?` | No | Optional client ID override. |
| `RequestedPricePlanId` | `int?` | No | Optional price plan ID override. |
| `OverRideAmountInCents` | `int?` | No | Optional total price override in ZAR cents. |
| `OverRideAmountInCentsPickup` | `int?` | No | Optional primary leg price override in ZAR cents. |
| `OverRideAmountInCentsDestination` | `int?` | No | Optional return leg price override in ZAR cents. |
| `Voucher` | `string` | No | Optional voucher reference. |
| `ClientReservationId` | `string` | No *(Recommended)* | Unique client-defined system reference used for idempotency and timeout recovery. |

### Request Example

```json
{
  "PickupPlaceId": "ChIJwymiBTgUlR4R1iEoeUAcv7M",
  "DestinationPlaceId": "ChIJ3XLuZMcPlR4RXSWvBLcK5o8",
  "PickupDisplayAddress": "",
  "DestinationDisplayAddress": "entrance 4",
  "PickupFlightNumber": "FLTEST",
  "ReturnPickupFlightNumber": null,
  "PickupDateTime": "2027-07-28T07:00:00",
  "ReturnPickupDateTime": null,
  "NumberOfPassengers": 1,
  "VehicleType": 1,
  "IncludeBabySeat": false,
  "IncludeTrailer": false,
  "SpecialInstructions": null,
  "PaymentMethod": "4",
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123460899",
  "Email": "richard@mailinator.com",
  "PurchaseOrder": "POTEST",
  "CostCentre": "COTEST",
  "ClientReservationId": "PR884526"
}
```

### Response (`200 OK`)

```json
{
	"PickupPlaceId": "ChIJuUZtdVNmzB0R-7OvUK-IBzE",
	"DestinationPlaceId": "ChIJvQtA90JFzB0RkF7P43l1SEA",
	"PickupDisplayAddress": "Camps Bay Beach, Cape Town, 8005, South Africa",
	"DestinationDisplayAddress": "Cape Town International Airport",
	"PickupFlightNumber": "BA01",
	"ReturnPickupFlightNumber": "BA01",
	"PickupDateTime": "2027-04-06T19:00:00",
	"ReturnPickupDateTime": "2027-04-07T19:00:00",
	"NumberOfPassengers": 1,
	"VehicleType": 1,
	"IncludeBabySeat": false,
	"IncludeTrailer": false,
	"SpecialInstructions": "DropOff FN: BA01, Booking Person Name:Richard, Booking Person Tel:+27123460899",
	"PaymentMethod": "4",
	"ContactId": 1902792,
	"Name": "Richard",
	"Surname": "McIntyre",
	"Cell": "+27123460899",
	"Email": "richard@mailinator.com",
	"VatNumber": null,
	"Address": null,
	"PurchaseOrder": "TestPO",
	"CostCentre": null,
	"RequestedClientId": null,
	"RequestedPricePlanId": null,
	"OverRideAmountInCents": null,
	"OverRideAmountInCentsPickup": null,
	"OverRideAmountInCentsDestination": null,
	"ReservationStatus": null,
	"Voucher": null,
	"ReferenceId": 2102250,
	"TripPnr": "JBK07DHZ",
	"ReturnTripPnr": "50UXA3YQ",
	"IsPaid": false,
	"CostInCents": 88200,
	"IsInPast": false,
	"IsCancelled": false,
	"ClientReservationId": null,
	"InvoiceNumber": null
}
```

> [!NOTE]
> `ReferenceId` (`int`) is the authoritative EzShuttle reservation identifier returned upon creation.

---

## 7. QuickBookings (Cancel)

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

## 8. QuickBookings (Get)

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
  "PickupDisplayAddress": "",
  "DestinationDisplayAddress": "entrance 4",
  "PickupFlightNumber": "FLTEST",
  "ReturnPickupFlightNumber": null,
  "PickupDateTime": "2027-07-28T07:00:00",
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
  "Cell": "+27123460899",
  "Email": "richard@mailinator.com",
  "VatNumber": null,
  "Address": null,
  "PurchaseOrder": "POTEST",
  "CostCentre": "COTEST",
  "RequestedClientId": null,
  "RequestedPricePlanId": null,
  "OverRideAmountInCents": null,
  "OverRideAmountInCentsPickup": null,
  "OverRideAmountInCentsDestination": null,
  "ReservationStatus": null,
  "Voucher": null,
  "ReferenceId": 884526,
  "TripPnr": "EZ123456",
  "ReturnTripPnr": "",
  "IsPaid": false,
  "CostInCents": 50000,
  "IsInPast": false,
  "IsCancelled": false,
  "ClientReservationId": "PR884526",
  "InvoiceNumber": null
}
```

---

## 9. QuickConfirmations (Get)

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

## 10. UpdatePurchaseOrderRequest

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
  "ReferenceId": 884526,
  "PurchaseOrder": "My New PO"
}
```

### Response (`200 OK`)

```json
true
```

---

## 11. UpdatePassengerDetailsRequest

Updates passenger contact details (`Name`, optional `Surname`, `Cell`, and `Email`) for an existing reservation by `ReferenceId`. Allowed for all authenticated users, including those using the PO-authorization workflow.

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
| `Surname` | `string` | No | Passenger surname. If omitted, only `Name` is used. |
| `Cell` | `string` | Yes | Valid mobile number in international format (e.g., `+27123460899`). |
| `Email` | `string` | Yes | Valid passenger email address. |

### Request Example

```json
{
  "ReferenceId": 884526,
  "Name": "Richard",
  "Surname": "McIntyre",
  "Cell": "+27123460899",
  "Email": "richard@mailinator.com"
}
```

### Response (`200 OK`)

```json
true
```

---

## 12. UpdatePrimaryTripQuoteRequest

Amends the **primary (first) leg** of an existing reservation using a `QuoteId` obtained from [`QuickMultiQuotes`](#5-quickmultiquotes). Performs availability (`BlockTrip`), vehicle capacity, deadline, and PO-authorization checks before applying the quote, and returns `true` on success (or `{ "errorCode": ... }` on `400 Bad Request`).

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
  "ReferenceId": 884526,
  "QuoteId": "d941c276-062c-48df-9d2b-601db2574966"
}
```

### Response (`200 OK`)

```json
true
```

---

## 13. UpdateReturnTripQuoteRequest

Amends the **return (second) leg** of an existing round-trip reservation using a `QuoteId` obtained from [`QuickMultiQuotes`](#5-quickmultiquotes). Performs availability (`BlockTrip`), vehicle capacity, deadline, and PO-authorization checks before applying the quote, and returns `true` on success (or `{ "errorCode": ... }` on `400 Bad Request`).

> [!NOTE]
> - If the reservation is one-way (has no return leg), `errorCode: 65` (`ReservationOrTripNotFound`) is returned.
> - If the user's account has the PO Authorization Workflow enabled ,  `errorCode: 119` (`AmendmentsNotAllowedForPOAuthUser`) is returned.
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
  "ReferenceId": 884526,
  "QuoteId": "c8b58b75-5337-4f64-9c42-f9fa94b7274e"
}
```

### Response (`200 OK`)

```json
true
```

---

## 14. QuickClientReferenceLookup

Resolves a client-defined `ClientReservationId` to its corresponding EzShuttle `ReferenceId`.

| Property | Value |
| :--- | :--- |
| **HTTP Method** | `GET` |
| **Endpoint** | `/QuickClientReferenceLookup/get/{clientReservationId}` |
| **Response Headers** | `Content-Type: text/plain` |

### Path Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `clientReservationId` | `string` | Yes | Client-defined reference passed when creating the booking via [`QuickBookings (Create)`](#6-quickbookings-create). |

### Responses

| Status Code | Body | Description |
| :--- | :--- | :--- |
| `200 OK` | `"123456"` or `"123456,789777,876666"` | Comma-delimited string containing all `ReferenceId`s found matching the supplied `clientReservationId`. |
| `404 Not Found` | *(empty)* | No booking found matching the supplied `clientReservationId`. |

> [!TIP]
> **Timeout Recovery:** If a network timeout occurs during booking creation, call this endpoint to verify whether the reservation was successfully created. Ensure every `ClientReservationId` submitted is **globally unique**-this endpoint returns the first matching booking found.

---

## 15. Error Codes

When an error occurs, the API returns an **HTTP `400 Bad Request`** response containing a JSON payload with details:

```json
{
  "message": "QuickBookings => POST => Result = Error Occurred",
  "stackTrace": "",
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
| `300` | `MultiTripReservationNotSupported` |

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

---

## 16. Webhook

You can register a webhook so that EzShuttle pushes real-time updates for trips booked under your account. Contact your account manager and provide the publicly accessible URL exposed by your environment (for example, `https://www.mytravelcorp.com/api/ez_webhook`).

### Webhook Payload Example

```json
{
  "PNR": "T0M7CRU50",
  "UpdateTypeId": 6,
  "PickupDateTime": "2026-06-04T19:30:00Z",
  "PickupDisplayAddress": "Cape Town International Airport",
  "DropOffDisplayAddress": "Taj Hotel & Suites",
  "PriceInCents": 9990000,
  "DriverName": "Tom Cruise",
  "DriverEta": "2026-06-04T19:28:00Z",
  "DriverPositionLatitude": -33.918861,
  "DriverPositionLongitude": 18.423300,
  "TripProgressPercentage": 0.50,
  "PreviousTripStatus": "OnRoute",
  "TripStatus": "OnRoute",
  "VehicleRegistration": "CA T0M-CR5",
  "VehicleDescription": "Bugatti Veyron (Black)",
  "IsCancelled": false,
  "MessageCreatedDateTimeUtc": "2026-06-04T19:15:30Z"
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

Our system publishes messages for **all of the following update events**:

1. **Create (`1`)** - Triggered when a new trip booking is successfully created.
2. **PickupTimeChanged (`2`)** - Triggered when a trip's pickup time is updated.
3. **PickupDropOffLocationChanged (`3`)** - Triggered when a trip's destination drop-off location changes.
4. **DriverNameChanged (`4`)** - Triggered when a driver is assigned or reassigned to a trip.
5. **DriverEtaChanged (`5`)** - Triggered when the driver's ETA updates during routing.
6. **DriverLocationChanged (`6`)** - Triggered when the driver's GPS location updates while on route or on trip.
7. **Cancelled (`9`)** - Triggered when the client cancels the trip (now supports unassigned trips as well).
8. **Driver5MinuteArrivalAlarm (`10`)** - Triggered when the driver is within 5 minutes of arrival.
9. **TripEndEtaChange (`11`)** - Triggered when the estimated trip completion time updates.
