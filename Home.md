## Welcome to the MJTS_GTFS wiki!

The ultimate goal here is simple: to have our `generate_feed.py` script fully realized and generate a valid GTFS feed on-demand for submission to Google Transit, and use in other transit applications. 

## Process
See: [http://maps.google.com/help/maps/mapcontent/transit/participate.html](http://maps.google.com/help/maps/mapcontent/transit/participate.html)

1. Prepare a data feed according to [General Transit Feed Specification](http://developers.google.com/transit/gtfs/?hl=en) and [Best Practices document](http://maps.google.com/help/maps/mapcontent/transit/bestpractices.html).
1. Validate the feed using the [Feed Validator](http://github.com/google/transitfeed/wiki/FeedValidator?hl=en). > `generate_feed.py` automatically validates the feed when invoked. 
1. Inspect the feed in [Schedule Viewer](http://github.com/google/transitfeed/wiki/ScheduleViewer?hl=en).
1. Zip the files in your feed. Name the zip file __google_transit.zip__.
1. Host the feed on a web server for Google to fetch. We support both HTTP and HTTPS.
1. [Contact](http://support.google.com/transitpartners/?hl=en#contact=1) the Google Transit team to sign-up for the partnership
1. Google will be in touch to setup a private preview and have the agency complete an online agreement before launch.
1. Agency will test the data in the private preview until the result is satisfactory.
1. __Launch!__