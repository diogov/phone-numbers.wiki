# Phone-numbers API

### GET /phone/number
####List all phone numbers

**Example**:

_Request_

URL: http://localhost:4567/phone/number

Response
```json
[{
        number: "0812222111310",
        activated: true,
        customerId: 3,
        customerName: "Andrew"
    },
    {
        number: "0812222111322",
        activated: true,
        customerId: 6,
        customerName: "Matt"
    },
    {
        number: "08121323221348",
        activated: true,
        customerId: 2,
        customerName: "David"
    },
    {
        number: "081213221313",
        activated: true,
        customerId: 4,
        customerName: "Diogo"
    },
    {
        number: "0812222111314",
        activated: true,
        customerId: 4,
        customerName: "Diogo"
    }
]
```