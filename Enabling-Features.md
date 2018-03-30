## Enable Team Configuration per course
To enable team configuration for any course. 
Go to Studio -> Course -> Settings -> Advanced Settings -> Teams Configuration, and paste the following JSON text.

```
{
    "topics": [
        {
            "id": "AsiaPacific",
            "name": "Asia and the Pacific",
            "description": "For learners operating in Asia and the Pacific."
        },
        {
            "id": "MiddleEastNorthAfrica",
            "name": "Middle East and North Africa",
            "description": "For learners operating in the Middle East and North Africa."
        },
        {
            "id": "EuropeWestAsia",
            "name": "Europe and West Asia",
            "description": "For learners operating in Europe and West Asia."
        },
        {
            "id": "AmericasCaribbean",
            "name": "Americas and the Caribbean",
            "description": "For learners operating in the Americas and the Caribbean."
        },
        {
            "id": "SubSaharanAfrica",
            "name": "Sub Saharan Africa",
            "description": "For learners operating in Sub Saharan Africa."
        }
    ],
    "max_team_size": 8
}
```