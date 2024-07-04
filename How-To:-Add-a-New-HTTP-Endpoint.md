Shows how to add a new HTTP endpoint to Weaviate.

Please feel free to augment/extend this!

<details>
<summary>Weaviate commit/version information</summary>
<pre>
commit ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff (HEAD -> main, origin/main, origin/HEAD)
Date:   Thu Jun 27 17:21:28 2024 +0200
git describe       
v1.25.5-178-gae0d0e7e6
</pre>
</details>

Add a new path to [[openai-specs/schema.json|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/openapi-specs/schema.json#L2218]].

For example, to add `/foo`:
```json
    "/foo": {
      "get": {
        "description": "get foo",
        "operationId": "foo.get",
        "x-serviceIds": [
          "weaviate.foo.get"
        ],
        "responses": {
          "200": {
            "description": "returns bar",
            "schema": {
              "type": "string"
            }
          }
        },
        "summary": "get foo",
        "tags": [
          "foo"
        ]
      }
    }
```

Note, see other paths for examples of how to add things like post/put, parameters, objects, error returns, etc. See the [[OpenAPI spec|https://swagger.io/specification/]] or find a [[tutorial|https://support.smartbear.com/swaggerhub/docs/en/get-started/openapi-3-0-tutorial.html]] for more details on general OpenAPI syntax questions.

After saving your changes to `schema.json`, run:
```sh
./tools/gen-code-from-swagger.sh 
```

Which will generate code you can use in your handler.

Now, we're going to add handler/setup functions. Note, I'm ignoring error responses, metrics, logging, etc for now, see other handler/setup functions for examples of how to use these.

Create a new file `adapters/handlers/rest/handlers_foo.go` with the code below:
```go
package rest

import (
	"github.com/go-openapi/runtime/middleware"
	"github.com/weaviate/weaviate/adapters/handlers/rest/operations/foo"
	"github.com/weaviate/weaviate/entities/models"
)

type fooHandlers struct{}

func (s *fooHandlers) getFoo(params foo.FooGetParams,
	principal *models.Principal,
) middleware.Responder {
	fooResp := "bar"
	return foo.NewFooGetOK().WithPayload(fooResp)
}

func setupFooHandlers(api *operations.WeaviateAPI) {
	h := &fooHandlers{}

	api.FooFooGetHandler = foo.FooGetHandlerFunc(h.getFoo)
}
```

Now, register the handler in [[adapters/handlers/rest.configureAPI|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/adapters/handlers/rest/configure_api.go#L465]]:
```go
func configureAPI(api *operations.WeaviateAPI) http.Handler {
	...
	setupFooHandlers(api)
	...
}
```

Run the server from a terminal (note, you may need to clear any `data*/backups*` directories before running this):
```sh
./tools/dev/run_dev_server.sh local-single-node
```

In a different terminal, query `/foo`
```sh
curl localhost:8080/v1/foo
```

You should see "bar" returned. Success!

You can find the endpoint in the swagger page by opening http://localhost:8080/v1/docs in a browser