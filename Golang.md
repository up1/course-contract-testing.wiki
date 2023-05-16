# Workshop with Golang

## Step 1 :: [Example code](https://github.com/up1/course-contract-testing/tree/main/workshop/golang)

### API specification for User service

```
GET /users/:id
{
    "user": "somkiat",
    "name": "Somkiat Pui",
    "role": "admin"
}
```

## Step 2 :: Contract testing with Pact in Consumer side

First :: Install [Pact mock service](https://github.com/pact-foundation/pact-mock_service)

Second create the contract from test
```
$go test ./... -count=1  -tags=consumer -v
```

### Create contract test from consumer side (Login service)
* Success :: Get user by id
* Failure :: User not found

* See detail of [Pact Go](https://docs.pact.io/implementation_guides/go)

consumer_pact_test.go
```
func TestClientPact_GetUserById(t *testing.T) {
	t.Run("user exists", func(t *testing.T) {
		pact.
			AddInteraction().
			Given("User somkiat exists").
			UponReceiving("A request to get user id = 1 as Somkiat").
			WithRequest(request{
				Method: "GET",
				Path:   term("/users/1", "/users/[0-9]+"),
			}).
			WillRespondWith(dsl.Response{
				Status:  200,
				Body:    dsl.Match(login_service.User{}),
				Headers: commonHeaders,
			})
		id := 1
		err := pact.Verify(func() error {
			user, err := client.GetUser(id)

			// Assert basic fact
			if user.User != "somkiat" {
				return fmt.Errorf("wanted user somkiat but got %v", user.User)
			}

			return err
		})

		if err != nil {
			t.Fatalf("Error on Verify: %v", err)
		}
	})

	t.Run("the user does not exist", func(t *testing.T) {
		pact.
			AddInteraction().
			Given("User does not exist").
			UponReceiving("A request to get user id = 2").
			WithRequest(request{
				Method: "GET",
				Path:   term("/users/2", "/users/[0-9]+"),
			}).
			WillRespondWith(dsl.Response{
				Status:  404,
			})

		err := pact.Verify(func() error {
			_, err := client.GetUser(2)

			return err
		})

		assert.Equal(t, login_service.ErrNotFound, err)
	})

}
```

Run contract test
```
$go test ./... -count=1  -tags=consumer -v
```

Result :: PASS
* contract file in folder `pacts`

## Step 3 :: Contract testing with Pact in Provider side
* Try to verify the provider APIs with contract file

First :: Install [Pact provider verifier](https://github.com/pact-foundation/pact-provider-verifier)

user_pact_test.go
```
func TestPactProvider(t *testing.T) {
	go startInstrumentedProvider()

	pact := createPact()

	// Verify the Provider - Tag-based Published Pacts for any known consumers
	_, err := pact.VerifyProvider(t, types.VerifyRequest{
		ProviderBaseURL: fmt.Sprintf("http://127.0.0.1:%d", port),
		Tags:            []string{"master"},
		PactURLs:        []string{filepath.FromSlash(fmt.Sprintf("%s/login-service-user-service.json", pactDir))},
		ProviderVersion: "1.0.0",
	})

	if err != nil {
		t.Error(err)
	}
}
```

Run to verify API from contract file
```
$go test ./... -count=1  -tags=provider -v
```


## Step 4 :: Publish contract file to Pact Broker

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
      - 8000:9292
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
nodejs-pact_broker-1          "sh ./entrypoint.sh …"   pact_broker          running             0.0.0.0:8000->9292/tcp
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

Go to Pact broser server = http://localhost:8000/

## Step 5 :: Verify pact
* Start provider (User service)
* Send result from verify the provider API to Packer broker server

Start user service
```
$go run cmd/user/main.go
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