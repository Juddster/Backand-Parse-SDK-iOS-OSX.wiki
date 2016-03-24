The equivalent of Parse' CloudCode in Backand is OnDemand actions on specific tables. If you will, in Parse, the actions are global. They are not associated with any specific table. To work around that difference PFCloud expects the actions to be associated with a table named "__CloudCode" (that's underscore underscore CloudCode).

Here's an example of calling a PFCloud function and then the on demand action implementation:

```swift
        PFCloud.callFunctionInBackground("averageReviews", withParameters: ["parentStore": storeObject.objectID!]) { (result, error) -> Void in
            print("Result: \(result)")
            print("Error: \(error)")

            if let result = result as? NSDictionary {
                let reviewAverage = result["reviewAverage"] as? Float
                let numberOfReviews = result["numberOfReviews"] as? Int

                let reviewsArray = result["reviews"] as! [PFObject]

                var tempReviewsArray: [ReviewObject] = []
                if reviewsArray.count > 0 {
                    for review in reviewsArray {
                        tempReviewsArray.append(ReviewObject(parse: review))
                    }
                }

                completionBlock(reviews: tempReviewsArray, reviewAverage: reviewAverage, reviewCount: numberOfReviews, error: error)
            } else {
                completionBlock(reviews: nil, reviewAverage: 0, reviewCount: 0, error: error)
            }
        }
```

In the Backand app, add a table named "__CloudCode".
In that table's Actions, add an on demand action (in this case named "averageReviews").
Here's the implementation:

```javascript
  /* globals
  $http - Service for AJAX calls 
  CONSTS - CONSTS.apiUrl for Backands API URL
  Config - Global Configuration
  socket - Send realtime database communication
  files - file handler, performs upload and delete of files
  request - the current http request
  */
  'use strict';
  function backandCallback(userInput, dbRow, parameters, userProfile) {
	var parentStore = parameters.parentStore;
	var results = $http({
      method: "GET",
      url: CONSTS.apiUrl + "/1/objects/Review",
      params: {
        pageSize:1000000,
        filter: [{
          fieldName: "parentStore",
          operator: "in",
          value: parentStore
        }]
      },
      headers: {"Authorization": userProfile.token}
    });

    var sum = 0;
    var length = results.data.length;
    var reviewAverage = 0;
    if (length > 0) {
        for (var i = 0; i < length; ++i) {
            sum += results.data[i].rating;
        }
    }
    reviewAverage = sum / length
    return {"__cloudCodeResult":{
        "__metadata":{
            fields:{
                "reviews":{"collection":"Review"}
            }},
        "reviewAverage": reviewAverage,
        "numberOfReviews": length,
        "reviews": results.data}};
 }
```

Now take a close look at what this action returns. This is a bit tricky due to the differences in how Parse and Backand encode type info.

The payload that the client code expects is this:

```javascript
      {
        "reviewAverage": reviewAverage,
        "numberOfReviews": length,
        "reviews": results.data;
      }
```

For the SDK to pass this payload to the client code, we need to wrap the payload in another layer like so:

```javascript
      {
        "__cloudCodeResult":
          {
            "reviewAverage": reviewAverage,
            "numberOfReviews": length,
            "reviews": results.data;
          }
      }
```

Now we come to the tricky part...
Note that "reviews" (results.data) contains an array of Review objects. We want the SDK to deliver these objects to our client code as PFObjects. For that to happen, we need to add the `"__metadata"` as seen in the code above to convey the type info to the SDK.

We need to add that type info for any field that is not a simple type (e.g. Object, Collection, Point).

For example if we wanted to add a `"lastReviewer"` field that contains a person object and a  `"lastReviewLocation"` the returned data would look like so:

```javascript
    return {"__cloudCodeResult":{
        "__metadata":{
            fields:{
                "reviews":{"collection":"Review"}
                "lastReviewer":{"object":"Users"}
                "lastReviewLocation":{"type":"point"}
            }},
        "reviewAverage": reviewAverage,
        "numberOfReviews": length,
        "reviews": results.data;
        "lastReviewer":lastRevBy
        "lastReviewLocation":lastRevLoc}}
```


Finally, we only need to add the __metadata for fields that are at the root level of the payload. Data that is deeper in the returned object hierarchy already contains metadata that describes its fields.

If we don't add the metadata, the client code will get arrays and dictionaries. We could modify the client code to create the necessary PFObjects from those dictionaries. That might actually be an easier route to follow.

Hopefully, we can get rid of these complications in the future but for now, those are the options if you need PFCloud to work.
