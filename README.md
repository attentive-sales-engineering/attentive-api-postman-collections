# attentive-api-postman-collections
 
This repo contains Attentive API Postman Collections in json format.

- Attentive Rest API
- Attentive GraphQL API

## Instructions for using in Postman

1. Download and import the Postman Collections by clicking the following links:
   - [Attentive REST API](/Attentive%20REST%20API.postman_collection.json)
   - [Attentive GraphQL API](/Attentive%20GraphQL%20API.postman_collection.json)
2. In Postman, click on the Environments tab in the left sidebar and create environment variables to use for testing:
   1. `phone` - Your mobile phone number in E.164 format (e.g. `+12065551212`). Required for most API calls.
   2. `email` - Your email address. Optional for most API calls.
   3. `signUpSourceId` - Required for using the [Subscribers API](https://docs.attentive.com/openapi/reference/tag/Subscribers/#tag/Subscribers/operation/addSubscriptions).
   4. `clientUserId` - an optional external identifier for various APIs.
