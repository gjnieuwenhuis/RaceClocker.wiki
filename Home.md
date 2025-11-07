# Welcome to the RaceClocker wiki!

The core of this application is the PHP script which creates the JSON data.

### Required parameters
When calling jsondata.php, the following parameters are required to be submitted:
* Location => Either Start or Finish
* PrimaryID => RaceClocker ID as found in the URL of the results page
* SecondaryID => RaceClocker ID as found in the URL of the results page
* Number => Number of times to show
* Refresh => Refresh rate in seconds
* MaxDeviation => Maximum deviation in seconds between the primary and secondary times

The detailed explanation of these parameters can be found in the usage.html

### Output

Below is an example of the JSON as created.

`[`
  `{`
    `"JSONVersion": "v0.3"`
  `},`
  `{`
    `"Location": "Start"`
  `},`
  `{`
    `"Number": "2"`
  `},`
  `{`
    `"MaxDeviation": "0.5"`
  `},`
  `{`
    `"Refresh": "5"`
  `},`
  `{`
    `"PrimaryTitle": "BBR 2024-2025-8-Primair"`
  `},`
  `{`
    `"SecondaryTitle": "BBR 2024-2025-8-Secundair"`
  `},`
  `{`
    `"PrimaryURLStatus": "OK"`
  `},`
  `{`
    `"SecondaryURLStatus": "OK"`
  `},`
  `{`
    `"ListsInSyncStatus": "OK"`
  `},`
  `{`
    `"Results": {`
      `"Bib": "58",`
      `"Name": "De Haen",`
      `"Primary": "16:05:22.3",`
      `"Secondary": "16:05:22.3",`
      `"Deviation": "0"`
    `}`
  `},`
  `{`
    `"Results": {`
      `"Bib": "57",`
      `"Name": "Mooy",`
      `"Primary": "16:04:56.7",`
      `"Secondary": "16:04:56.7",`
      `"Deviation": "0"`
    `}`
  `}`
`]`



### Errors

Required parameters errors:

* "Error": "Location parameter is missing or incorrect"
* "Error": "PrimaryID parameter is missing or incorrect"
* "Error": "SecondaryID parameter is mssing or incorrect"
* "Error": "Number parameter is missing or incorrect"
* "Error": "MaxDeviation parameter is missing or incorrect"
* "Error": "Refresh parameter is missing or incorrect"
* "Error": "Required parameters are missing"

Processing errors:

* "Error": "Unable to fetch results for primary URL"
* "Error": "Unable to fetch results for secondary URL"
* "Error": "There is a difference between the number of entries for the primary and secondary lists"
* "Error": "There is a difference between the Bib numbers for the primary and secondary lists"
* "Error": "There is a difference between the Category names for the primary and secondary lists"

### Screenshot example


<img width="946" height="639" alt="Screenshot 2025-11-07 at 16 53 38" src="https://github.com/user-attachments/assets/ca63f519-c8a5-4801-8bd8-b0495a1fa7a6" />




