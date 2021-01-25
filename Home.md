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
var secret = 'mV9qTfD705gIXKX';