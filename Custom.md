* [Generic Graph Requests](#generic-graph-requests)
* [Generic Search](#generic-search)

# Custom API Requests

The Generic Graph Request page can be used to send custom API calls to any API endpoint with a specific access token. This is useful if you want a quick method of sending specific API calls that are not built-in to GraphSpy directly.

The functionality can be used for any API using the `Authorization: Bearer` header for authentication, such as:
* [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-1.0)
* [Azure REST API](https://learn.microsoft.com/en-us/rest/api/azure/)
* [Azure AD Graph API](https://learn.microsoft.com/en-us/previous-versions/azure/ad/graph/api/api-catalog)
* ...

For basic requests, simply define the URI you want to query and an optional body, and GraphSpy will automatically utilize the active access token for authentication when sending out the request.

The response status code and body will be displayed at the bottom of the page. If GraphSpy detects that the Content-Type of the response contains either JSON or XML, then it will also attempt to format/beautify the response body. The body can be quickly copied to your clipboard using the copy button at the top right of the response.

![Custom Requests Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/custom_requests_2.png?raw=true)

For more advanced requests, you can optionally add custom headers, a different body type, or even variables.

The **Body type** defines the content type of the HTTP request body. The following options are currently available:
* Text
  * Default plain text content type
* URL Encode
  * The `Content-Type` request header will be set to `application/x-www-form-urlencoded`
* JSON
  * The body will be parsed as JSON and the `Content-Type` request header will be set to `application/json`
* XML
  * The `Content-Type` request header will be set to `application/xml`

***Note:** Other content types can easily be used as well by just adding the `Content-Type` header. The previous common options are just included for convenience*

The Format JSON and Format XML buttons can be used to format the request body appropriately. This will only work if the body contains valid JSON or XML.

Variables are key-value pairs that will be substituted within the various supported locations of the request. The variable key can be included in the following locations:
* Request URI
* Request Header Name and Value
* Request Body

There is no strict format that variable keys should follow, although you just need to make sure that it is unique enough to prevent unintentionally replacing parts of the request.

![Custom Requests Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/custom_requests.png?raw=true)

## Request Templates

![Custom Requests Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/custom_request_templates.png?raw=true)

# Generic Search

The Generic Search page provides a basic wrapper around the [Microsoft Search API](https://learn.microsoft.com/en-us/graph/api/search-query?view=graph-rest-1.0&tabs=http). The Microsoft Search API is an endpoint on the Microsoft Graph API, which allows to query data from various Microsoft 365 applications through one endpoint.

With a single access token for the MS Graph API (`https://graph.microsoft.com`), the type of entities that can be queried depends on the scopes defined in the access token.

As described in the [Microsoft documentation](https://learn.microsoft.com/en-us/graph/api/resources/search-api-overview?view=graph-rest-1.0#scope-search-based-on-entity-types), the following table provides an overview of the different types of entities that can be searched for and which scope is required for that:

| EntityType  | Permission scope required to access the items                            | Source                  | Comment                                                                                                            |
|-------------|--------------------------------------------------------------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------|
| chatMessage | Chat.Read, Chat.ReadWrite, ChannelMessage.Read.All                       | Teams                   | Teams messages.                                                                                                    |
| message     | Mail.Read, Mail.ReadWrite                                                | Exchange Online         | Email messages.                                                                                                    |
| event       | Calendars.Read, Calendars.ReadWrite                                      | Exchange Online         | Calendar events.                                                                                                   |
| drive       | Files.Read.All, Files.ReadWrite.All, Sites.Read.All, Sites.ReadWrite.All | SharePoint              | Document libraries.                                                                                                |
| driveItem   | Files.Read.All, Files.ReadWrite.All, Sites.Read.All, Sites.ReadWrite.All | SharePoint and OneDrive | Files, folders, pages, and news.                                                                                   |
| list        | Sites.Read.All, Sites.ReadWrite.All                                      | SharePoint and OneDrive | Lists. Note that document libraries are also returned as lists.                                                    |
| listItem    | Sites.Read.All, Sites.ReadWrite.All                                      | SharePoint and OneDrive | List items. Note that files and folders are also returned as list items; listItem is the super class of driveItem. |
| site        | Sites.Read.All, Sites.ReadWrite.All                                      | SharePoint              | Sites in SharePoint.                                                                                               |
| Bookmarks   | Bookmark.Read.All                                                        | Microsoft Search        | Microsoft Search bookmarks in your organization.                                                                   |
| Acronyms    | Acronym.Read.All                                                         | Microsoft Search        | Microsoft Search acronyms in your organization.                                                                    |

![Generic Search Page](https://github.com/RedByte1337/GraphSpy/blob/master/images/graph_search_1.png)

Any search query supported by the search API will work. The simplest type of query is to just enter a keyword you want to search for (e.g. `password`). 

More advanced search queries can be constructed using built-in operators and KQL syntax. (e.g. `(password OR login) AND (filetype:xlsx)`).

The search API is limited to a maximum of 500 results.

GraphSpy will try its best to show an overview of the most relevant information in the columns, although, all entity types return different attributes, making it hard to implement a generic solution. Therefore, the dropdown icon can be used to view the full details of the entity.

The summary column displays the context returned by Microsoft on which it hit this search request. Any specific keywords that were searched for are highlighted in bold. 

The action icon will change depending on the type of entity queried. For instance, a `driveItem` will show a download icon.  

![Generic Search Example](https://github.com/RedByte1337/GraphSpy/blob/master/images/graph_search_2.png)








