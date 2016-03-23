# Direct Offer links Bulk API

This document describes how to make an API call.

You will need:  
* Your publisher ID
* Your source/app ID (check on your My Sources/Apps dashboards)
* A valid JWT issued by Mobrand

## Endpoint

### Method 1  
https://api.mobrand.net/{publisherId}/bulk/offers/{sourceid/appid}?jwt={validJWT}

### Method 2  
https://api.mobrand.net/{publisherId}/bulk/offers/{sourceid/appid}

Http Headers:  
**Authorization**: Bearer {JWT}

Example Response:  
```
{
  "sourceid": "tSDe58XoQwKDzvg7fSPSSA",
  "campaigns": [
    {
      "icon": "http://is4.mzstatic.com/image/thumb/Purple69/v4/af/6e/8c/af6e8c14-38b4-94f1-ad2d-086a1d41a10f/source/512x512bb.jpg", //Campaign Icon
      "name": "DragonVale", //Campaign Name
      "platform": "ios", //Campaign platform, can be 'ios' or 'android'
      "category1": "games", //Campaign first order category, can be 'apps' or 'games'
      "category2": "simulation", //Campaign category as from appstore
      "list": [
        {
          "id": "HDAAKxoNb11jZ3IJYXM",   //Our internal campaign id
          "countries": [  //countries list
            "gb"
          ],
          "payout": 0.73, //payout in USD, double
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/HDAAKxoNb11jZ3IJYXM"
        },
        {
          "id": "GCoQNBYWPBoxbnIDYHBdY3E",
          "countries": [
            "us"
          ],
          "payout": 1.68,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/GCoQNBYWPBoxbnIDYHBdY3E"
        },
        {
          "id": "GCoQNBYWPBoxbnABYnVXYn0",
          "countries": [
            "gb"
          ],
          "payout": 0.63,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/GCoQNBYWPBoxbnABYnVXYn0"
        },
        {
          "id": "HDAAKxoNb11jZ3IIZXE",
          "countries": [
            "ca"
          ],
          "payout": 0.77,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/HDAAKxoNb11jZ3IIZXE"
        },
        {
          "id": "GCoQNBYWPBoxbnABa3NQY30",
          "countries": [
            "gb",
            "au",
            "ca",
            "nz"
          ],
          "payout": 0.69,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/GCoQNBYWPBoxbnABa3NQY30"
        },
        {
          "id": "HDAAKxoNb11jZ3IIZnQ",
          "countries": [
            "us"
          ],
          "payout": 1.04,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/HDAAKxoNb11jZ3IIZnQ"
        },
        {
          "id": "HDAAKxoNb11jZ3IIZHQ",
          "countries": [
            "au"
          ],
          "payout": 0.93,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/HDAAKxoNb11jZ3IIZHQ",
          "caps": [
            {
              type: "Installs",
              title: "Daily Cap",
              amount: 1990
            },
          "notes": "Notes from network. Can be everything from Conversion Flow to Retention rates"
          ]
        }
      ],
      "bundleId": "440045374"
    }]
}
```


# Offerlink Details

To get postback details and get better tracking you need to add the following arguments

Arguments available:

**aff_sub** for click_id that will be then postbacked

**source** for your subid

**idfa** iOS idfa for better tracking

**android_id** android device id for better tracking

**advid** android advertising id for better tracking

### Offerlink example:

<div>http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/_LNeaW6gQYKnKJso90PbJA/GCoQNBYWPBoxbnABa3VUZHA?<strong>aff_sub</strong>=947017de-e150-11e5-b86d-9a79f06e9478&<strong>source</strong>=thebestsource&<strong>idfa</strong>=AEBE52E7-03EE-455A-B3C4-E57283966239&<strong>android_id</strong>=android_id_hash&<strong>advid</strong>=96bd03b6-defc-4203-83d3-dc1c730801f7</div>