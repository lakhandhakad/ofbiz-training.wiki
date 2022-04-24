# Party Data Modeling Wiki!
As a developer, it is very important to know the foundation level of an application. I have been working on apache ofbiz for more than six months it is a very big framework and it has a very large number of tables. Over the past few that I have started to study more about the data modeling ofbiz with its party data model.
During this exercise to get more understanding party data model I have performed certain tasks.
I have chosen contact of myself from my phone and created JSON data for it this step will help me to analyze the data and store it in key-value pair form as we do in map. Also, JSON is mostly used as body and return responses in API. In the next step stored the JSON data into the ofbiz DB by creating insert statements. Also created certain select queries to return the desired data. Repeat the same process on friend's data.


`{
  "name": "Lakhan Dhakad",
  "contactNo": "7898912018",
  "gender": "M",
  "email": "lakhan.dhakad@hotwaxsystems.com",
  "organisation": "Hotwax Systems",
  "dateOfBirth": "1998/11/04",
  "address": [
    {
      "name": "Lakhan Dhakad S/O Ishwarlal Dhakad",
      "buildingNo": "883",
      "line1": "Ghati bala road",
      "line2": "Village post Dhamnar",
      "city": "Mandsaur",
      "state": "Madhya Pradesh",
      "country": "India",
      "pincode": "458667",
      "addressType": "Home"
    },
    {
      "name": "Hotwax Systems",
      "buildingNo": "80",
      "line1": "Scheme Number 78",
      "line2": "Part II, Vijay Nagar",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Office"
    }
  ]
}`

## Insert Queries
SQL’s

SQL for party with person type:
`INSERT INTO PARTY
            (PARTY_ID,
             PARTY_TYPE_ID,
             STATUS_ID)
VALUES     ("100",
            "PERSON",
            "PARTY_ENABLED") 
`

SQL to create value in table person
`INSERT INTO PERSON
            (PARTY_ID,
             SALUTATION,
             FIRST_NAME,
             LAST_NAME,
             GENDER,
             OCCUPATION)
VALUES      ("100",
             "MR",
             "LAKHAN",
             "DHAKAD",
             "M",
             "SOFTWARE ENGINEER") `

SQL to create Contact Mech For e-mail
`INSERT INTO CONTACT_MECH
            (CONTACT_MECH_ID,
             CONTACT_MECH_TYPE_ID,
             INFO_STRING)
VALUES     ("100101",
            "EMAIL_ADDRESS",
            "LAKHAN.DHAKAD@abc.COM") `



SQL to create Contact Mech For Phone Number:
`INSERT INTO CONTACT_MECH
            (CONTACT_MECH_ID,
             CONTACT_MECH_TYPE_ID)
VALUES      ("100102",
             "TELECOM_NUMBER") `


`INSERT INTO TELECOM_NUMBER
            (CONTACT_MECH_ID,
             COUNTRY_CODE,
             CONTACT_NUMBER)
VALUES     ("100102",
            "+91",
            "78XXXXX018") `


SQL to create Contact Mech For Address
`INSERT INTO CONTACT_MECH
            (CONTACT_MECH_ID,
             CONTACT_MECH_TYPE_ID)
VALUES      ("100103",
             "POSTAL_ADDRESS")` 




`INSERT INTO CONTACT_MECH
            (CONTACT_MECH_ID,
             CONTACT_MECH_TYPE_ID)
VALUES      ("100104",
             "POSTAL_ADDRESS") `


`INSERT INTO POSTAL_ADDRESS
            (CONTACT_MECH_ID,
             TO_NAME,
             ADDRESS1,
             ADDRESS2,
             CITY,
             POSTAL_CODE,
             COUNTRY_GEO_ID,
             STATE_PROVINCE_GEO_ID)
VALUES     ("100103",
            "LAKHAN DHAKAD S/O ISHWARLAL DHAKAD",
            "883 GHATI BALA ROAD",
            "VILLAGE POST DHAMNAR",
            "MANDSAUR",
            "458667",
            "IND",
            "MP") `


`INSERT INTO POSTAL_ADDRESS
            (CONTACT_MECH_ID,
             TO_NAME,
             ADDRESS1,
             ADDRESS2,
             CITY,
             POSTAL_CODE,
             COUNTRY_GEO_ID,
             STATE_PROVINCE_GEO_ID)
VALUES     ("100104",
            "HOTWAX SYSTEMS",
            "80 SCHEME NUMBER 78",
            "PART II, VIJAY NAGARR",
            "INDORE",
            "452010",
            "IND",
            "MP") `


`INSERT INTO PARTY_CONTACT_MECH
            (PARTY_ID,
             CONTACT_MECH_ID,
             FROM_DATE)
VALUES     ("100",
            "100101",
            "2022-04-01 08:17:41.000") `


`INSERT INTO PARTY_CONTACT_MECH
            (PARTY_ID,
             CONTACT_MECH_ID,
             FROM_DATE)
VALUES     ("100",
            "100102",
            "2022-04-01 08:17:41.000") `


`INSERT INTO PARTY_CONTACT_MECH
            (PARTY_ID,
             CONTACT_MECH_ID,
             FROM_DATE)
VALUES     ("100",
            "100103",
            "2022-04-01 08:17:41.000") `


`INSERT INTO PARTY_CONTACT_MECH
            (PARTY_ID,
             CONTACT_MECH_ID,
             FROM_DATE)
VALUES     ("100",
            "100104",
            "2022-04-01 08:17:41.000") `


`INSERT INTO PARTY_CONTACT_MECH_PURPOSE
            (PARTY_ID,
             CONTACT_MECH_ID,
             CONTACT_MECH_PURPOSE_TYPE_ID,
             FROM_DATE)
VALUES     ("100",
            "100101",
            "PRIMARY_EMAIL",
            "2022-04-01 08:17:41.000")`


`INSERT INTO PARTY_CONTACT_MECH_PURPOSE
            (PARTY_ID,
             CONTACT_MECH_ID,
             CONTACT_MECH_PURPOSE_TYPE_ID,
             FROM_DATE)
VALUES      ("100",
             "100102",
             "PHONE_MOBILE",
             "2022-04-01 08:17:41.000") `






`INSERT INTO PARTY_CONTACT_MECH_PURPOSE
            (PARTY_ID,
             CONTACT_MECH_ID,
             CONTACT_MECH_PURPOSE_TYPE_ID,
             FROM_DATE)
VALUES      ("100",
             "100103",
             "SHIPPING_LOCATION",
             "2022-04-01 08:17:41.000") `


`INSERT INTO PARTY_CONTACT_MECH_PURPOSE
            (PARTY_ID,
             CONTACT_MECH_ID,
             CONTACT_MECH_PURPOSE_TYPE_ID,
             FROM_DATE)
VALUES      ("100",
             "100104",
             "ALT_SHIP_LOCATION",
             "2022-04-01 08:17:41.000") `



Hotwax Systems
`INSERT INTO PARTY
            (PARTY_ID,
             PARTY_TYPE_ID,
             STATUS_ID)
VALUES      ("200",
             "PARTY_GROUP",
             "PARTY_ENABLED") `


`INSERT INTO PARTY_CONTACT_MECH
            (PARTY_ID,
             CONTACT_MECH_ID,
             FROM_DATE)
VALUES      ("200",
             "100104",
             "2022-04-01 08:17:41.000")`



`INSERT INTO PARTY_CONTACT_MECH_PURPOSE
            (PARTY_ID,
             CONTACT_MECH_ID,
             CONTACT_MECH_PURPOSE_TYPE_ID,
             FROM_DATE)
VALUES      ("200",
             "100104",
             "GENERAL_LOCATION",
             "2022-04-01 08:17:41.000") `



