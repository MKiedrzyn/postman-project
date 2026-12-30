# Reqres API tests in Postman

I use this [Postman collection](Postman/collections) to test the [Reqres API](https://reqres.in/). The seven requests cover user management and registration, including one case where registration should fail.

## Run the collection

1. Import the JSON file from [collections](Postman/collections) into Postman. Import the [globals](Postman/globals) to use the sample workspace values.
2. Review the variables and the API’s current authentication requirements. If a key is required, provide it locally and keep it out of exported files.
3. Run the requests in order. **Create user** saves the new ID as `userId`. The PUT, PATCH and DELETE requests use that ID.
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

The [DEV, BETA and PROD environments](Postman/environments) show how to set up variables in Postman. The names are examples. They do not refer to separate Reqres servers.

[Original Postman workspace](https://www.postman.com/supply-engineer-6174792-2210625/workspace/micha-kiedrzyn-s-workspace/collection/47197026-210cb8d2-ccc4-4d92-851a-ab7851d5aa05?action=share&creator=47197026)
