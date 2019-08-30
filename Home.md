Welcome to the -tci-bw-geolocation wiki!

This is a plugin for Tibco BusinessWorks for geolocate an address or a latitude/longitude.
There are 2 palettes, one for get location informations by address and other one for get these informations by latitude/longitude.

![](https://github.com/surfra/-tci-bw-geolocation/blob/master/images/palette.PNG)


---------------------------------------------------------------------------------------------------------------------------


For address,these are example input parameters:

![](https://github.com/surfra/-tci-bw-geolocation/blob/master/images/address.PNG)



For latitude/longitude, these are example parameters:

![](https://github.com/surfra/-tci-bw-geolocation/blob/master/images/latitudelongitude.PNG)



Output response is in a json format (example):

{
   "results": [
      {
         "address_components": [
            {
               "long_name": "23",
               "short_name": "23",
               "types": [
                  "street_number"
               ]
            },
            {
               "long_name": "Via del Corso",
               "short_name": "Via del Corso",
               "types": [
                  "route"
               ]
            },
            {
               "long_name": "Roma",
               "short_name": "Roma",
               "types": [
                  "locality",
                  "political"
               ]
            },
            {
               "long_name": "Roma",
               "short_name": "Roma",
               "types": [
                  "administrative_area_level_3",
                  "political"
               ]
            },
            {
               "long_name": "Città Metropolitana di Roma",
               "short_name": "RM",
               "types": [
                  "administrative_area_level_2",
                  "political"
               ]
            },
            {
               "long_name": "Lazio",
               "short_name": "Lazio",
               "types": [
                  "administrative_area_level_1",
                  "political"
               ]
            },
            {
               "long_name": "Italy",
               "short_name": "IT",
               "types": [
                  "country",
                  "political"
               ]
            },
            {
               "long_name": "00187",
               "short_name": "00187",
               "types": [
                  "postal_code"
               ]
            }
         ],
         "formatted_address": "Via del Corso, 23, 00187 Roma RM, Italy",
         "geometry": {
            "location": {
               "lat": 41.9088516,
               "lng": 12.4773922
            },
            "location_type": "ROOFTOP",
            "viewport": {
               "northeast": {
                  "lat": 41.9102005802915,
                  "lng": 12.4787411802915
               },
               "southwest": {
                  "lat": 41.9075026197085,
                  "lng": 12.4760432197085
               }
            }
         },
         "place_id": "ChIJ8VOHpvhgLxMR5Y7JZXHqNDs",
         "plus_code": {
            "compound_code": "WF5G+GX Rome, Metropolitan City of Rome, Italy",
            "global_code": "8FHJWF5G+GX"
         },
         "types": [
            "street_address"
         ]
      }
   ],
   "status": "OK"
}


Installing the plugin under TIBCO Business Studio:

•	Download P2 Installer created for Plug-in on your local machine, P2 installed can be found under:
https://github.com/surfra/-tci-bw-geolocation
(You may use GitZip to download it on your local machine)

•	Open TIBCO Business Studio on your machine.

•	Navigate to Help > Install New Software:
![alt text](https://github.com/surfra/Tibco/blob/master/images/Install_New_Software.png)
 
•	In the pop-up dialog, click on Add followed by selecting Local and select the location of P2 installed downloaded above from GitHub repo and click OK:
![alt text](https://github.com/surfra/Tibco/blob/master/images/P2_installer.png)
 
•	Select the Plugin needed to be installed and click Next.

•	Select Plugin again under Install Dialog and Click Next.

•	In Review Licenses Dialog, select I accept the terms and license agreement and click Next.

•	You’ll get a security warning, click OK to proceed with installation:
![alt text](https://github.com/surfra/Tibco/blob/master/images/Security_Warning.png)

•	Once installation is completed, select Restart Now on the pop-up dialog.

•	You can find new activities added under Palette named: Utilities

![alt text](https://github.com/surfra/-tci-bw-geolocation/blob/master/images/palette.PNG)

