# Party Data Modeling Wiki!
As a developer, it is very important to know the foundation level of an application. I have been working on apache ofbiz for more than six months it is a very big framework and it has a very large number of tables. Over the past few that I have started to study more about the data modeling ofbiz with its party data model.
During this exercise to get more understanding party data model I have performed certain tasks.
I have chosen contact of myself from my phone and created JSON data for it this step will help me to analyze the data and store it in key-value pair form as we do in map. Also, JSON is mostly used as body and return responses in API. In the next step stored the JSON data into the ofbiz DB by creating insert statements. Also created certain select queries to return the desired data. Repeat the same process on friend's data.

***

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
}
`
