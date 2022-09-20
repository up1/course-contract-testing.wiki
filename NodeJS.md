# Workshop with NodeJS

## Step 1 :: [Example code](https://github.com/up1/course-contract-testing/tree/main/workshop/nodejs)

## Step 2 :: Component testing 
* [Nock](https://www.npmjs.com/package/nock)
* [Super test](https://www.npmjs.com/package/supertest)
* [Jest](https://jestjs.io/)

```
$npm i -D jest nock supertest
```

### Login service

component.test.js
```
const UserService = require("../gateway");
const nock = require("nock");

const URL = "http://127.0.0.1:4000";

test("Success to get user by id from user server", async () => {
  const mockedUser = {
    user: "somkiat",
    name: "Somkiat Pui",
    role: "admin",
  };
  nock(URL).get("/users/1").reply(200, mockedUser);
  const service = new UserService(URL);
  const response = await service.getUserById(1);
  expect(response).toEqual(mockedUser);
});

test("Failure to get user by id from user server :: user not found", async () => {
  const expectedError = {code: 404};
  nock(URL).get("/users/2").reply(404);
  const service = new UserService(URL);
  const response = await service.getUserById(2);
  expect(response).toEqual(expectedError);
});

```

Run test
```
$npm run consumer-component-test
```

Update gateway.js
```
const axios = require("axios");

function UserService(api_server_url) {
  this.AXIOS = axios.create({ baseURL: api_server_url });
  this.getUserById = (id) => {
    return this.AXIOS.get(`/users/${id}`)
      .then((res) => res.data)
      .catch((error) => {
        return { code: 404 }
      });
  };
}
module.exports = UserService;
```

### User service

provider.test.js
```


const request = require("supertest");
const { server } = require("../user");

const expectedUser = {
    user: "somkiat",
    name: "Somkiat Pui",
    role: "admin",
  };

test("should return 200", async () => {
  await request(server)
    .get("/users/1")
    .expect("Content-Type", /json/)
    .expect(200)
    .then((response) => {
      expect(response.body).toStrictEqual(expectedUser);
    });
});
```

Run test
```
$npm run provider-component-test
```

## Step 3 :: Contract testing with Pact