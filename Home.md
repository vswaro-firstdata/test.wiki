lxU4AqnarvmcGyMZgiBxbq66aoEyI6Xf
q30Gbqi1Lm2ksGDM



curl --location --request POST 'https://localhost:8443/ipgrestapi/v2/services/payments/' \
--header 'Client-Request-Id: 564654646' \
--header 'App-Id: test1' \
--header 'Authorization-Type: STORE_ID' \
--header 'Authorization-Id: 11099500014' \
--header 'Content-Type: application/json' \
--header 'CERT_REMOTE_USER: WSXAPIGEE' \
--header 'REQUEST_UUID: ljklkjlkjasdflkjlkj123' \
--header 'Developer_Email: Ishtiaq.Ahmed@firstdata.com' \
--header 'Authorization: Basic V1NJUEc6dGVzdGVyMDI=' \
--header 'Cookie: JSESSIONID=D52B7650A0666D1423831D50D5E3A693.ipg_default_1' \
--data-raw '{
    "requestType": "PaymentCardSaleTransaction",
    "storeId": "11099500014",
    "transactionAmount": {
        "total": "30",
        "currency": "GBP"
    },
    "paymentMethod": {
        "paymentCard": {
            "number": "4035874000424977",
            "securityCode": "977",
            "expiryDate": {
                "month": "12",
                "year": "21"
            }
        }
    },
    "order": {
        "industrySpecificExtensions": {
            "mcc6012": {
                "dateOfBirth": "19950202",
                "accountFirst6": "411111",
                "accountLast4": "2343",
                "accountNum": "4012000033330026",
                "postCode": "30101",
                "surname": "Walker"
            }
        },
        "billing": {
            "name": "John Doe",
            "birthDate": "1980-01-31",
            "contact": {
                "phone": "1234567890",
                "mobilePhone": "1234567890",
                "fax": "1234567890",
                "email": "GANESHBABU.RS@FIRSTDATA.COM"
            },
            "address": {
                "company": "Accenture",
                "address1": "4210 Dunwdooy Gables Dr",
                "address2": "Point at Perimeter",
                "city": "Atlanta",
                "region": "Georgia",
                "postalCode": "30338",
                "country": "USA"
            }
        },
        "shipping": {
            "name": "Sam",
            "contact": {
                "phone": "987654321",
                "mobilePhone": "6797964446",
                "fax": "21346576654",
                "email": "SAM.T@FIRSTDATA.COM"
            },
            "address": {
                "company": "Accenture",
                "address1": "4210 Dunwdooy Gables Dr",
                "address2": "Point at Perimeter",
                "city": "Atlanta",
                "region": "Georgia",
                "postalCode": "30338",
                "country": "USA"
            }
        }
    }
}'


curl --location --request POST 'https://cert.api.firstdata.com/gateway/v2/payment-url' \
--header 'Content-Type: application/json' \
--header 'Client-Request-Id: {{ClientRequestId}}' \
--header 'Api-Key: {{key}}' \
--header 'Timestamp: {{time}}' \
--header 'Message-Signature: {{signature}}' \
--data-raw '{
    "transactionType": "SALE",
    "transactionAmount": {
        "total": 15,
        "currency": "USD"
    },
    "storeId": "540995300",
    "clientLocale": {
        "language": "en",
        "country": "US"
    }
}'

//Below Key/Secret is for CI
var key = 'gQ6KNIRDAH17798TKIoC6GWdQDT5aOeR';
var secret = 'mV9qTfD705gIXKX';I

{
      "clientRequestId": "267e9f57-7939-4fc1-aba7-981f5a6a9e8f",
      "apiTraceId": "rrt-04b773d2e97b8c8e8-b-ea-28044-19562868-1",
      "requestStatus": "SUCCESS",
      "orderId": "R-1bff3c85-ea03-47e0-99db-b9b35e76257e",
      "paymentUrl": "https://test.ipg-online.com/connect/gateway/processing?storename=540995300&oid=R-1bff3c85-ea03-47e0-99db-b9b35e76257e&paymentUrlId=9ebe3e1f-7383-4813-9dc0-553375346c4c",
      "transactionId": "84554909167"
    }


-----------


{
    "requestType": "PaymentCardPreAuthTransaction",
    "storeId": "39152208022",
    "merchantTransactionId": "merchantid-846649040884892",
    "transactionAmount": {
        "total": "40",
        "currency": "MXN"
    },
    "transactionOrigin": "ECOM",
    "paymentMethod": {
        "paymentCard": {
            "number": "4539795502344341",
            "securityCode": "977",
            "expiryDate": {
                "month": "12",
                "year": "25"
            }
        }
    },
    "order": {
        "additionalDetails": {
            "ipgDeferredAuth": "true"
        }
    }
}


'l3WlSlcmAGtRl7NfnG56doU0WwQBgRRf'

'kKcKiQ7ZSQV2FX2N'



{
    "requestType": "PaymentCardSaleTransaction",
    "merchantTransactionId": "ipgtransactionId-prod_issue1",
    "transactionAmount": {
        "total": "0.01",
        "currency": "USD"
    },
    "paymentMethod": {
        "paymentCard": {
            "number": "4035874000424977",
            "securityCode": "977",
            "expiryDate": {
                "month": "12",
                "year": "22"
            }
        }
    }
}
    

varkey='1qo4zsXNKtxFF5ciDTBqkAAirjd6hqnF';
varsecret='3wjBM7Ejkd2cQbdc'; 

{
      "clientRequestId": "f237a21e-a937-48b6-a5a2-7f0e99aa084f",
      "apiTraceId": "rrt-0e69963be1668e75d-d-ea-12439-197597496-1",
      "ipgTransactionId": "84554910863",
      "orderId": "R-e76435e1-1f14-458e-8569-09f926db20ab",
      "transactionType": "SALE",
      "transactionOrigin": "ECOM",
      "paymentMethodDetails": {
        "paymentCard": {
          "expiryDate": {
            "month": "12",
            "year": "2022"
          },
          "bin": "403587",
          "last4": "4977",
          "brand": "VISA"
        },
        "paymentMethodType": "PAYMENT_CARD"
      },
      "country": "Germany",
      "terminalId": "1588390",
      "merchantId": "939650001885",
      "merchantTransactionId": "ipgtransactionId-prod_issue1",
      "transactionTime": 1611602619,
      "approvedAmount": {
        "total": 0.01,
        "currency": "USD",
        "components": {
          "subtotal": 0.01
        }
      },
      "transactionStatus": "APPROVED",
      "schemeTransactionId": "011025162334659",
      "processor": {
        "referenceNumber": "84554910863 ",
        "authorizationCode": "OK9702",
        "responseCode": "00",
        "network": "VISA",
        "associationResponseCode": "000",
        "responseMessage": "APPROVAL",
        "avsResponse": {
          "streetMatch": "NO_INPUT_DATA",
          "postalCodeMatch": "NO_INPUT_DATA"
        },
        "securityCodeResponse": "NOT_CHECKED"
      }
    }
  }