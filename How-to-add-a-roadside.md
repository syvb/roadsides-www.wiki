1. Download photo
    * Windows Explorer: remove metadata
    * (Microsoft) Paint: rotate and reduce to less than 2MB
    * PhotoME: image orientation - 0% top/left
1. Photo protocol:
   - first pic: URL, with .jpg instead of .html
   - second pic: lcra####a.jpg
   - third pic: lcra####b.jpg
1. Add photo to roadside-images (no need to add to roadsides-prerendered and roadsides repositories). Commit and sync with github. 
1. Add to spreadsheet - https://docs.google.com/spreadsheets/d/1PVn85xw6xt7YQgUYJrMJ_UgTC_XHyvxujfzwc6ff7BM/edit

1. Temporary: Add a placeholder dummy roadside -- needs a name, production ready
1. Render: https://roadsideattractions.ca/internal/render
1. After fully rendered, purge everything: https://dash.cloudflare.com/c84e7707c8cc68f8afb9bbe7dff97bf4/roadsideattractions.ca/caching
1. Add it to the map
    1. Go to [this link](https://east-wholesaler.glitch.me/) (open in new tab) to download a map KML
    1. Go to [the map](https://www.google.com/maps/d/u/0/edit?mid=1n9BYTMRAXcuawwWFeLr7Tqav2qc&ll=61.54226979556559%2C-96.784517&z=3) (currently the beta map)
    1. Click the three dots beside "All Roadsides", then click "Delete this layer"
    1. Click "Import"
    1. Drag in the ``map.kml`` file you download, then wait for it to load
    1. Press "OK"