1. Download photo
    * Windows Explorer: remove metadata
    * (Microsoft) Paint: rotate and reduce to less than 2MB - or see below
    * PhotoME: image orientation - 0% top/left
    * https://www.adobe.com/express/feature/image/resize [sign in with Google]
    * current best re-sizer: Photos (microsoft? also: can't rotate?)

1. Photo protocol:
   - first pic: lcra####.jpg - #### is row in spreadsheet
   - second pic: lcra####a.jpg
   - third pic: lcra####b.jpg
1. Add photo to lcra or roadside-images (no need to add to roadsides-prerendered and roadsides repositories). 
1. Commit and push/sync with github. 
1. Add to spreadsheet - https://docs.google.com/spreadsheets/d/1PVn85xw6xt7YQgUYJrMJ_UgTC_XHyvxujfzwc6ff7BM/edit
    - note: keep URL cell completely blank (going forward)
1. Render: http://174.138.112.84:4724/
1. After fully rendered, purge everything: https://dash.cloudflare.com/c84e7707c8cc68f8afb9bbe7dff97bf4/roadsideattractions.ca/caching (https://dash.cloudflare.com/c84e7707c8cc68f8afb9bbe7dff97bf4/roadsideattractions.ca/caching/configuration)
https://developers.cloudflare.com/cache/how-to/purge-cache/
newest: https://dash.cloudflare.com/c84e7707c8cc68f8afb9bbe7dff97bf4/roadsideattractions.ca/caching/configuration
1. Add it to the map
    1. Go to [this link](http://174.138.112.84:8080/) (open in new INCOGNITO tab - then reload) to download a map .kml
    1. Go to [the map](https://www.google.com/maps/d/u/0/edit?mid=1n9BYTMRAXcuawwWFeLr7Tqav2qc&ll=61.54226979556559%2C-96.784517&z=3)
    1. Click the three dots beside "All Roadsides", then click "Delete this layer"
    1. Click "Import"
    1. Upload the .kml file you downloaded, then wait for it to load
    1. Press "OK"