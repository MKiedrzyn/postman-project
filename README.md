# Reqres API tests in Postman

This [collection](Postman/collections) covers seven requests against [Reqres](https://reqres.in/). It demonstrates status checks, request chaining and a negative registration test.

## Run the collection

1. Import the JSON file from [collections](Postman/collections) into Postman. Import the [globals](Postman/globals) to use the sample workspace values.
2. Review the variables and the API’s current authentication requirements. If a key is required, provide it locally and keep it out of exported files.
3. Run the requests in order. **Create user** stores the returned ID in the collection variable **userId**. Inspect it before running the update and delete requests.
4. Open **Test Results** to compare the responses with the assertions below.

| Request | Expected HTTP status |
| --- | --- |
| List users | 200 |
| Create user | 201 |
| Update user (PUT) | 200 |
| Partially update user (PATCH) | 200 |
| Delete user | 204 |
| Register user | 200 |
| Invalid registration | 400 |

The [DEV, BETA and PROD environments](Postman/environments) illustrate configuration in Postman. They do not represent separate Reqres deployments.

[Original Postman workspace](https://www.postman.com/supply-engineer-6174792-2210625/workspace/micha-kiedrzyn-s-workspace/collection/47197026-210cb8d2-ccc4-4d92-851a-ab7851d5aa05?action=share&creator=47197026)
