{
  "merchantRef": "ffd031516002",
  "transactionType": "score_only",
  "originalTransactionType": "transaction/purchase",
  "originalTransactionId": "fraudFAPI1231231",
  "amount": "1100",
  "currencyCode": "USD",
  "customer": {
    "id": "125Xasdf57D",
    "startDate": "2017-01-04",
    "firstName": "John",
    "lastName": "Smith",
    "middleName": "First",
    "email": "accept@xyz.com",
    "sessionId": "session-1",
    "username": "username",
    "gender": "male",
    "dateOfBirth": "2017",
    "address": {
      "street": "123 Main Street",
      "street2": "Apartment 123",
      "stateProvince": "NY",
      "city": "New York",
      "country": "US",
      "phone": {
        "type": "cell",
        "number": "212-515-1212"
      },
      "zipPostalCode": "11375"
    }
  },
  "billingAddress": {
    "firstName": "John",
    "lastName": "Smith",
    "middleName": "First",
    "street": "123Mainstreet",
    "street2": "Apartment 123",
    "stateProvince": "NY",
    "city": "NewYork",
    "country": "CAN",
    "phone": {
      "type": "cell",
      "number": "212-515-1212"
    },
    "zipPostalCode": "11375"
  },
  "device": {
    "deviceType": "device/mobile",
    "deviceId": "BDE000:008945:58AC03:F02569",
    "networks": [
      {
        "networkType": "network/wifi",
        "ip": "10.201.0.244",
        "phoneNumber": "302-123-4567",
        "carrierName": "T-Mobile",
        "mobileNetworkCode": "004",
        "subscriptionIdentificationNumber": "123456789",
        "locationAreaCode": "12345",
        "cellId": "2224",
        "standard": "GSM",
        "mac": "02:00:00:00:00:00",
        "ssid": "Boston-5G-1",
        "bssid": "e8:fc:af:fb:4b:8c",
        "userDefined": {
          "battery": "5h 10m",
          "uptime": "0.95",
          "downtime": "123"
        }
      }
    ],
    "latitude": 90,
    "longitude": 90,
    "imei": "49-015420-323751",
    "model": "iphone",
    "manufacturer": "apple",
    "timezoneOffset": "+02:00",
    "rooted": false,
    "malwareDetected": false,
    "userDefined": {
      "battery": "5h 10m",
      "uptime": "0.95",
      "downtime": "123"
    }
  },
  "loyalty": {
    "id": "LY342XYS",
    "program": "GOLD",
    "balance": 200
  },
  "payment": {
    "paymentType": "payment/card",
    "method": {
      "methodType": "method/card",
      "methodId": "123",
      "methodAlias": "card_method",
      "card": {
        "taTokenKey": "ab56",
        "cardholderName": "John Smith",
        "cardNumber": "444444444444",
        "expDate": "122018",
        "cvv": "Y",
        "issuer": "Bank of America",
        "cardReissuedNumber": "3",
        "taToken": "7591787425749818"
      },
      "provider": "apple",
      "userDefined": {
        "battery": "5h 10m",
        "uptime": "0.95"
      }
    },
    "pinPresent": false,
    "entryMethod": "remote",
    "issuerResponse": {
      "code": "000",
      "status": "approved",
      "scheme": "visa"
    },
    "issuerapprovedAmount": "2468",
    "issuercardBalance": "1357",
    "verificationAvs": {
      "code": "1",
      "status": "2",
      "scheme": "3"
    },
    "verification3ds": {
      "code": "4",
      "status": "approved",
      "scheme": "6"
    },
    "verificationCvv": {
      "code": "7",
      "status": "approved",
      "scheme": "9"
    },
    "userDefined": {
      "failedPinAttempts": "20"
    }
  },
  "merchant": {
    "merchantUniqueId": "FAPI_TEST",
    "location": {
      "locationId": "FAPI_TEST",
      "merchantAddress": {
        "street": "123 Main street",
        "street2": "St",
        "stateProvince": "NY",
        "city": "New York",
        "country": "US",
        "zipPostalCode": "11375"
      },
      "timezoneOffset": "-05:00",
      "hierarchy": "abc"
    },
    "mcc": "7311"
  },
  "order": {
    "shipToAddress": {
      "phone": "123-123-1234",
      "address1": "123 Second Ave.",
      "address2": "222",
      "city": "Atlanta",
      "state": "GA",
      "zip": "30024",
      "country": "US"
    },
    "items": [
      {
        "id": "1234",
        "name": "mouse",
        "quantity": "6",
        "unit": 1,
        "unitPrice": "1299",
        "categories": [
          [
            "Books",
            "Computer",
            "Programming"
          ],
          [
            "Books",
            "Text Books",
            "Computer Science"
          ]
        ],
        "detailsUrl": "https://mystore.domain/product/978-0444751041",
        "userDefined": {
          "weight": "5021.23",
          "vat": "0.06"
        }
      }
    ],
    "detailsUrl": "https://mystore.domain/product/978-0555751041",
    "userDefined": {
      "delivery": "express",
      "carrier": "ups"
    }
  },
  "userDefined": {
    "inauthTransId": "1234"
  }
}