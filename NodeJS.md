# Workshop with NodeJS

## Step 1 :: [Example code](https://github.com/up1/course-contract-testing/tree/main/workshop/nodejs)

package.json
```
"scripts": {
    "consumer-run": "node login-service/",
    "consumer-component-test": "jest --testPathPattern=login-service/tests/component-tests",
    "consumer-contract-test": "jest --testPathPattern=login-service/tests/contract-tests",

    "provider-run": "node user-service/",
    "provider-component-test": "jest --testPathPattern=user-service/tests/component-tests",
    "provider-contract-test": "jest --testTimeout=10000 --testPathPattern=user-service/tests/contract-tests"
  }
```

### API specification for User service

```
GET /users/:id
{
    "user": "somkiat",
    "name": "Somkiat Pui",
    "role": "admin"
}
```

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

## Step 3 :: Contract testing with Pact in Consumer side

```
$npm i -D @pact-foundation/pact
```

### Create contract test from consumer side (Login service)
* Success :: Get user by id
* Failure :: User not found

* See detail of [Pact Matching](https://docs.pact.io/implementation_guides/javascript/docs/matching)

consumer-pact.test.js
```
const UserService = require("../../gateway");
const path = require("path");
const {
  PactV3,
  MatchersV3,
  SpecificationVersion,
} = require("@pact-foundation/pact");
const { eachLike, like } = MatchersV3;

const provider = new PactV3({
  consumer: "login-service",
  provider: "user-service",
  log: path.resolve(process.cwd(), "logs", "pact.log"),
  logLevel: "warn",
  dir: path.resolve(process.cwd(), "pacts"),
  spec: SpecificationVersion.SPECIFICATION_VERSION_V2,
});

test("Success to get user detail", async () => {
  // set up Pact interactions
  await provider.addInteraction({
    states: [{ description: "user exist" }],
    uponReceiving: "get user by id",
    withRequest: {
      method: "GET",
      path: "/users/1",
    },
    willRespondWith: {
      status: 200,
      headers: {
        "Content-Type": "application/json; charset=utf-8",
      },
      body: like({
        user: "somkiat",
        name: "Somkiat Pui",
        role: "admin",
      }),
    },
  });

  await provider.executeTest(async (mockService) => {
    const service = new UserService(mockService.url);
    // make request to Pact mock server
    const user = await service.getUserById(1);
    expect(user).toStrictEqual(
      {
        user: "somkiat",
        name: "Somkiat Pui",
        role: "admin",
      }
    );
  });
});    

```

Run contract test
```
$npm run consumer-contract-test   
```

Result :: PASS
* contract file in folder `pacts`
```
{
  "consumer": {
    "name": "login-service"
  },
  "interactions": [
    {
      "description": "get user by id",
      "providerState": "user exist",
      "request": {
        "method": "GET",
        "path": "/users/1"
      },
      "response": {
        "body": {
          "name": "Somkiat Pui",
          "role": "admin",
          "user": "somkiat"
        },
        "headers": {
          "Content-Type": "application/json; charset=utf-8"
        },
        "matchingRules": {
          "$.body": {
            "match": "type"
          }
        },
        "status": 200
      }
    }
  ],
  "metadata": {
    "pact-js": {
      "version": "10.1.3"
    },
    "pactRust": {
      "ffi": "0.3.11",
      "models": "0.4.5"
    },
    "pactSpecification": {
      "version": "2.0.0"
    }
  },
  "provider": {
    "name": "user-service"
  }
}
```

### Add failure case in contract test
* User not found

```
test("Failure :: User not found", async () => {
  // set up Pact interactions
  await provider.addInteraction({
    states: [{ description: "user not found" }],
    uponReceiving: "get user by id = 2",
    withRequest: {
      method: "GET",
      path: "/users/2",
    },
    willRespondWith: {
      status: 404
    },
  });

  await provider.executeTest(async (mockService) => {
    const service = new UserService(mockService.url);
    // make request to Pact mock server
    const response = await service.getUserById(2);
    expect(response).toStrictEqual(
      {
        code: 404
      }
    );
  });
}); 
```

## Step 4 :: Contract testing with Pact in Provider side
* Try to verify the provider APIs with contract file

user-act.test.js
```
const { Verifier } = require("@pact-foundation/pact");
const { fail } = require("assert");
const path = require("path");
const { server } = require("../../user");

// Setup provider server to verify
const app = server.listen(4000);

test("validates the expectations of user-service", async() => {
  const opts = {
    logLevel: "INFO",
    providerBaseUrl: "http://localhost:4000",
    provider: "user-service",
    pactUrls: [
      path.resolve(__dirname, "../../../pacts/login-service-user-service.json"),
    ],
  };
   await new Verifier(opts).verifyProvider()
    .then((output) => {
      console.log(output);
    })
	.catch(e => {
	  fail(e); 
	})
    .finally(() => {
      app.close();
    });
});

afterEach(async() => {
    await app.close();
});

```

Run to verify API from contract file
```
$npm run provider-contract-test
```

Update user service to handle case 404 :: user not found
```
server.get("/users/:id", (req, res) => {
  if(req.params.id == 1) {
    res.json({
          user: "somkiat",
          name: "Somkiat Pui",
          role: "admin"
        });
  } else {
    res.status(404).send('User not found')
  }
});
```


## Step 5 :: Publish contract file to Pact Broker

### Create docker-compose.yml
* PostgreSQL
* [Pack broker](https://docs.pact.io/pact_broker)
* [Pack broker client](https://github.com/pact-foundation/pact_broker-client)

```
version: "3"

services:
  postgres:
    image: postgres
    healthcheck:
      test: psql postgres --command "select 1" -U postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: postgres

  pact_broker:
    image: pactfoundation/pact-broker
    ports:
      - 9292:9292
    environment:
      PACT_BROKER_BASIC_AUTH_USERNAME: pact_workshop
      PACT_BROKER_BASIC_AUTH_PASSWORD: pact_workshop
      PACT_BROKER_DATABASE_USERNAME: postgres
      PACT_BROKER_DATABASE_PASSWORD: password
      PACT_BROKER_DATABASE_HOST: postgres
      PACT_BROKER_DATABASE_NAME: postgres

  pact_broker_publish:
    image: pactfoundation/pact-cli
    environment:
      PACT_BROKER_BASE_URL: http://pact_broker:9292
      PACT_BROKER_USERNAME: pact_workshop
      PACT_BROKER_PASSWORD: pact_workshop
    command: 'publish /pacts --consumer-app-version 1.0.0'
    volumes:
      - ./pacts:/pacts

  pact_broker_verify:
    image: pactfoundation/pact-cli
    environment:
      PACT_BROKER_BASE_URL: http://pact_broker:9292
      PACT_BROKER_USERNAME: pact_workshop
      PACT_BROKER_PASSWORD: pact_workshop
      PACT_BROKER_PUBLISH_VERIFICATION_RESULTS: true
    command: 'verify  --provider-base-url http://host.docker.internal:4000 --provider user-service --provider-app-version 1.0.0 --wait 10'
    
```

Run container of PostgreSQL
```
$docker compose up -d postgres
$docker compose ps

NAME                          COMMAND                  SERVICE              STATUS              PORTS
nodejs-postgres-1             "docker-entrypoint.s…"   postgres             running (healthy)   0.0.0.0:5432->
```

Run container of Pact broker
```
$docker compose up -d pact_broker
$docker compose ps

NAME                          COMMAND                  SERVICE              STATUS              PORTS
nodejs-pact_broker-1          "sh ./entrypoint.sh …"   pact_broker          running             0.0.0.0:9292->9292/tcp
nodejs-postgres-1             "docker-entrypoint.s…"   postgres             running (healthy)   0.0.0.0:5432->
```

Publish contract from folder `/pacts` to Pact broker
```
$docker compose up pact_broker_publish --remove-orphans

[+] Running 2/0
 ⠿ Container nodejs-pact_broker_client-1   Removed                                                                           0.0s
 ⠿ Container nodejs-pact_broker_publish-1  Created                                                                           0.0s
Attaching to nodejs-pact_broker_publish-1
nodejs-pact_broker_publish-1  | Updated login-service version 1.0.0
nodejs-pact_broker_publish-1  |   Next steps:
nodejs-pact_broker_publish-1  |     Configure the version branch to be the value of your repository branch.
nodejs-pact_broker_publish-1  | Pact successfully republished for login-service version 1.0.0 and provider user-service with no content changes.
nodejs-pact_broker_publish-1  |   View the published pact at http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/version/1.0.0
nodejs-pact_broker_publish-1  |   Events detected: contract_published
nodejs-pact_broker_publish-1  |   Next steps:
nodejs-pact_broker_publish-1  |     * Add Pact verification tests to the user-service build. See https://docs.pact.io/go/provider_verification
nodejs-pact_broker_publish-1  |     * Configure separate user-service pact verification build and webhook to trigger it when the pact content changes. See https://docs.pact.io/go/webhooks
nodejs-pact_broker_publish-1 exited with code 0
```

Publish with [Pact Broker CLI](https://github.com/pact-foundation/pact-ruby-standalone)
```
$./pact-broker publish ../../Consumer1/pacts --consumer-app-version 1.0 --broker-base-url http://188.166.221.225:9292 --broker-username pact_workshop --broker-password pact_workshop
```

Go to Pact broser server = http://localhost:9292/

## Step 6 :: Verify pact
* Start provider (User service)
* Send result from verify the provider API to Packer broker server

Start user service
```
$npm run provider-run
```

Verify the provider APIs
```
$docker compose up pact_broker_verify --remove-orphans

[+] Running 1/0
 ⠿ Container nodejs-pact_broker_verify-1  Created                                                        0.0s
Attaching to nodejs-pact_broker_verify-1
nodejs-pact_broker_verify-1  | INFO: Polling for up to 10 seconds for provider to become available at host.docker.internal:4000...
nodejs-pact_broker_verify-1  | INFO: Provider available, proceeding with verifications
nodejs-pact_broker_verify-1  | INFO: Fetching pacts for user-service from http://pact_broker:9292 with the selection criteria:
nodejs-pact_broker_verify-1  | INFO: Reading pact at http://pact_workshop:*****@pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780/metadata/c1tdW2xdPXRydWUmc1tdW2N2XT05
nodejs-pact_broker_verify-1  | WARN: Please note: we are tracking events anonymously to gather important usage statistics like Pact-Ruby version
nodejs-pact_broker_verify-1  |                 and operating system. To disable tracking, set the 'PACT_DO_NOT_TRACK' environment
nodejs-pact_broker_verify-1  |                 variable to 'true'.
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | DEBUG: The pact at http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780 is being verified because the pact content belongs to the consumer version matching the following criterion:
nodejs-pact_broker_verify-1  |     * latest version of login-service that has a pact with user-service (1.0.0)
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | Verifying a pact between login-service and user-service
nodejs-pact_broker_verify-1  |   Given user exist
nodejs-pact_broker_verify-1  |     get user by id
nodejs-pact_broker_verify-1  |       with GET /users/1
nodejs-pact_broker_verify-1  |         returns a response which
nodejs-pact_broker_verify-1  | WARN: Skipping set up for provider state 'user exist' for consumer 'login-service' as there is no --provider-states-setup-url specified.
nodejs-pact_broker_verify-1  |           has status code 200
nodejs-pact_broker_verify-1  |           has a matching body
nodejs-pact_broker_verify-1  |           includes headers
nodejs-pact_broker_verify-1  |             "Content-Type" which equals "application/json; charset=utf-8"
nodejs-pact_broker_verify-1  |   Given user not found
nodejs-pact_broker_verify-1  |     get user by id = 2
nodejs-pact_broker_verify-1  |       with GET /users/2
nodejs-pact_broker_verify-1  |         returns a response which
nodejs-pact_broker_verify-1  | WARN: Skipping set up for provider state 'user not found' for consumer 'login-service' as there is no --provider-states-setup-url specified.
nodejs-pact_broker_verify-1  |           has status code 404
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | 2 interactions, 0 failures
nodejs-pact_broker_verify-1  | INFO: Verification results published to http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780/verification-results/208
```

Verify with cli
```
$./pact-provider-verifier --provider-base-url https://localhost:7072 --pact-broker-base-url http://188.166.221.225:9292 --broker-username pact_workshop --broker-password pact_workshop --provider ServiceA --wait 10 --publish-verification-resultstrue --provider-app-version 1.0.0 --wait 10 
```

