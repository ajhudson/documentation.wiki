## Naming Endpoints

Usually, endpoints should have a simple noun to describe what the resource is, and it should be in plural form. 

Example: `/tickets/123`

However, there is no hard and fast rule, so it's fine to use verbs for actions or calculations.

Examples: `/login` ,`/calc_calorific_value`  and `/tickets/123`.

---

## Casing in Endpoints

For endpoints with more than one word in it, we should prefer snake_case. They should also be lower case, although Swagger is configured to do this for us with this document filter.

---
## Dealing with Relations in Endpoints

When deciding on an endpoint, you can consider using extra route parameters for the identifiers. So suppose you wanted to get the 10th meter reading for a given supply, your endpoint could look like: /supplies/102/meter_readings/10.

---

## HTTP Verbs 

HTTP verbs have a specific purpose for each endpoint and they describe what type of operation is taking place.

| Verb | Description for collection<br />e.g. http://api.co.uk/v1/supplies | Description for item<br />e.g. http://api.co.uk/v1/supplies/101 |
| ----- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| GET | Get a collection of supplies | Gets a single supply |
| POST | Create a new supply | ERROR - cannot create a new supply at an individual resource |
| PUT | Replace the entire collection with a whole list of supplies<br /><br />(Note: This is not mandatory for each resource, and probably not recommended for a large collection) | Replace an individual supply. |
| DELETE | Delete all supplies.<br /><br />(Note: This is not mandatory and probably not recommended for large collections) | Delete an individual supply. |
| PATCH<br /><br /> Note: Usually PUT is used instead because PATCH requires a payload which is slightly more verbose. See https://docs.microsoft.com/en-us/aspnet/core/web-api/jsonpatch?view=aspnetcore-5.0 for more details. | Partially update a collection by only sending the properties that need to be updated rather than the entire object. | Partially update am individual supply by only sending the properties that need to be updated rather than the entire object. |

***

## HTTP Status Codes 


Try to use appropriate status codes in the returning response of the action methods in the API controller. Returning 200 for everything not good practice!

| Code Prefix | Description | Examples | Example in API Controller |
| --- | --- | --- | --- |
| 1xx | Used for information | 100: Continue | N/A |
| 2xx | Success | 200: OK<br />202: Accepted<br />201: Created<br />204: No content (void) | `return Ok(new { results = data });` |
| 3xx | Redirection | 301: Moved Permanently<br />302: Found<br />307: Temporary Redirect<br />308: Permanent Redirect | N/A |
| 4xx | Client Error | 400: Bad Request<br />401: Unauthorized<br />403: Forbidden<br />404: Not Found<br /> | `return BadRequest(new { errorMessage = "Something bad happened" });` |
| 5xx | Server Error | 500: Internal Error<br />502: Bad Gateway<br />503: Service Unavailable | N/A

See https://docs.microsoft.com/en-us/aspnet/core/web-api/action-return-types?view=aspnetcore-6.0 for more information on controller return types. Be sure to return an instance of the ActionResult (or Task<ActionResult> if the method is asynchronous).

Note that when adding a new resource via a POST endpoint, you need to use the `CreatedAtAction` helper method like so:

`return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);`

This will tell the Web API framework to append a location to the HTTP header in the response which will appear something like:

```
POST http://api.co.uk/supplies...

HTTP/1.1 201 Created
Location: http://api.co.uk/v1/supplies/123
```

---