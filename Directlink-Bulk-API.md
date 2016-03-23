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
      "icon": "http://lh3.googleusercontent.com/-MNNMA7VPCuQAL9EEXMISd87GhMO2hJ7dV6K0j6LCE8jGhtnRQ8VdZlITTdziQvWMLw=w300",
      "name": "DomiNations",
      "platform": "android",
      "category1": "games",
      "category2": "strategy",
      "list": [
        {
          "id": "CSkTIAJYYF1nZ3IA",
          "countries": [
            "kr"
          ],
          "payout": 3.2,
          "incent": false,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/CSkTIAJYYF1nZ3IA",
          "caps": [],
          "notes": null
        },
        {
          "id": "GCoQNBYWPBoxbnACZHRQZnk",
          "countries": [
            "kr"
          ],
          "payout": 2.24,
          "incent": false,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/GCoQNBYWPBoxbnACZHRQZnk",
          "caps": [],
          "notes": null
        },
        {
          "id": "BTYcMxoNN1ZhYiUDZ3NdZ3gyH2kzVg",
          "countries": [
            "kr"
          ],
          "payout": 2.5,
          "incent": false,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/BTYcMxoNN1ZhYiUDZ3NdZ3gyH2kzVg",
          "caps": [
            {
              "type": "Installs",
              "title": "Daily Cap",
              "amount": 1996
            }
          ],
          "notes": "USER FLOW: \r\n1) User clicks on creative and is forwarded to Apple / Google Play Store \r\n2) User downloads the App on the phone \r\n3) User opens the App after download"
        },
        {
          "id": "HDAAKxoNb15kZHIEZHU",
          "countries": [
            "kr"
          ],
          "payout": 1.81,
          "incent": false,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/HDAAKxoNb15kZHIEZHU",
          "caps": [],
          "notes": null
        },
        {
          "id": "ETAHOwcSPFZlZHMAan9cYw",
          "countries": [
            "hk"
          ],
          "payout": 3.38,
          "incent": false,
          "offerLink": "http://t.mobrand.net/tracking/aff/h_rZwbUlTTC1RGeVHTzXQg/tSDe58XoQwKDzvg7fSPSSA/ETAHOwcSPFZlZHMAan9cYw",
          "caps": [
            {
              "type": "Installs",
              "title": "Daily Cap",
              "amount": 50
            }
          ],
          "notes": null
        }
      ],
      "bundleId": "com.nexonm.dominations.adk"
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