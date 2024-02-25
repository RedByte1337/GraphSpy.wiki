* [Generic Graph Requests](#generic-graph-requests)
* [Generic Search](#generic-search)

# Generic Graph Requests

The Generic Graph Request page can be used to send custom API calls to resources with a specific access token. This is useful if you want a quick method of sending specific API calls that are not built-in to GraphSpy directly.

The functionality was initially built for the [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-1.0), although it can be used for any other APIs using the `Authorization: Bearer` header for authentication.

Simply define the URI you want to query and an optional body, and GraphSpy will automatically utilize the active access token for authentication when sending out the request.

The raw response body will be displayed on the page.

![Generic Graph Requests Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/generic_graph_requests.png)

# Generic Search


![Generic Search Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/graph_search_1.png)


![Generic Search Example](https://github.com/RedByte1337/GraphSpy/blob/master/images/generic_graph_requests.png)