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
    "sourceid": "AsOurceId",
    "campaigns": [{
        "icon": "http://is4.mzstatic.com/image/thumb/Purple69/v4/af/6e/8c/af6e8c14-38b4-94f1-ad2d-086a1d41a10f/source/512x512bb.jpg", //Campaign Icon
        "name": "DragonVale", //Campaign Name
        "platform": "ios", //Campaign platform: "ios" or "android"
        "category1": "games", //Campaign category: "apps" or "games"
        "category2": "simulation", //Any String that comes from appstore
        "list": [{
            "id": "OBoMKiY8HiY2aAV3SlBtRnM", //our internal campaignID
            "countries": ["gb", "au", "ca", "nz"], //list of countries available in this campaignID
            "payout": 0.69, //payout in double for this campaignId
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/OBoMKiY8HiY2aAV3SlBtRnM" // see offerlinks details
        }, {
            "id": "PAAcNSonTWFkYQd-RFI",
            "countries": ["ca"],
            "payout": 0.77,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/PAAcNSonTWFkYQd-RFI"
        }, {
            "id": "PAAcNSonTWFkYQd-RVc",
            "countries": ["au"],
            "payout": 0.93,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/PAAcNSonTWFkYQd-RVc"
        }, {
            "id": "OBoMKiY8HiY2aAV3Q1ZqR3M",
            "countries": ["gb"],
            "payout": 0.63,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/OBoMKiY8HiY2aAV3Q1ZqR3M"
        }, {
            "id": "PAAcNSonTWFkYQd_QFA",
            "countries": ["gb"],
            "payout": 0.73,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/PAAcNSonTWFkYQd_QFA"
        }, {
            "id": "OBoMKiY8HiY2aAd1QVNgRn8",
            "countries": ["us"],
            "payout": 1.68,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/OBoMKiY8HiY2aAd1QVNgRn8"
        }, {
            "id": "PAAcNSonTWFkYQd-R1c",
            "countries": ["us"],
            "payout": 1.04,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/PAAcNSonTWFkYQd-R1c"
        }],
        "bundleId": "440045374"
    }, {
        "icon": "http://lh3.googleusercontent.com/ESRwYOiZXLcjBV9EOMt1UUYY8qqzEzCLgTALvPuGxml5GPloDkmfHSu91z95BzYplw=w300",
        "name": "Fairway Solitaire Blast",
        "platform": "android",
        "category1": "games",
        "category2": "card",
        "list": [{
            "id": "IQEdMCYkTWdqZAJ0",
            "countries": ["ch", "dk", "no", "ca", "de", "us", "au", "at", "se", "gb"],
            "payout": 1.4,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/IQEdMCYkTWdqZAJ0"
        }, {
            "id": "OBoMKiY8HiY2aAV2QFJtR3I",
            "countries": ["gb"],
            "payout": 0.9,
            "offerLink": "http://t.mobrand.net/tracking/aff/HonDGHwPSR6GsdXsF8VqXQ/pRlVLxnyTCuBwuWjL6G9og/OBoMKiY8HiY2aAV2QFJtR3I"
        }],
        "bundleId": "air.com.bigfishgames.fairwayrevengegooguniversalf2p"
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