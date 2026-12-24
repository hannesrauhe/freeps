# The REST API

Freeps has **no hand-written routes**. Every operator that is enabled in the config is
automatically reachable over HTTP, and every function of that operator becomes an endpoint.

Freeps also has **no authentication at all** — this is deliberate, see
[design principles](../design-principles.md#no-authentication-on-purpose).

The URL scheme is always:

```
/<operator>/<function>?arg=value
```

So `POST /store/setSimpleValue?key=foo&value=bar` calls function `setSimpleValue` of operator
`store`. Operator and function names are matched **case-insensitively**.

## Finding out what is available

The operator metadata that drives the UI is available over HTTP as a four level ladder —
one endpoint per level, so a client can walk from operators down to argument details:

```bash
curl 'localhost:8080/flowbuilder/listOperators'                                # [{"Name":"Utils","Description":"collection of utility operations"}, ...]
curl 'localhost:8080/flowbuilder/listFunctions?operator=utils'                 # [{"Name":"Extract","Description":"extracts the value of a given key…"}, ...]
curl 'localhost:8080/flowbuilder/operatorArgs?operator=utils&function=extract' # [{"Name":"Key","Type":"string","Required":true,"Description":"…"}, ...]
curl 'localhost:8080/flowbuilder/argDetails?operator=utils&function=extract'
```

Every level returns objects with a `Name` and a human-readable `Description`: for arguments
it comes from the optional `doc` struct tag, for operators and functions from their Go doc
comments (harvested by `make generate`). Operators or functions without a doc comment simply
have an empty description.

`argDetails` returns one object per argument with name, type, requiredness, description (from
the optional `doc` struct tag) and value suggestions — exactly the drop-down contents the flow
editor shows. It accepts an optional `otherArgs` argument in URL query format (e.g.
`otherArgs=namespace=testing`), which is passed to the suggestion functions so they can return
context sensitive suggestions.

In addition:

- **The flow editor at `/ui/editFlow`** shows, for the selected operation, a button for every
  operator and every function, and the argument names for the selected function. This is the
  quickest way to learn an API interactively.
- **`/ui/flowInfo.html`** lists all flows, `/ui/store.html` the store namespaces,
  `/ui/editconfig.html` the config, `/ui/alerts.html` and `/ui/sensors.html` the current alerts
  and sensor values.
- **`GET /config/getSection?sectionName=http`** returns one config section as JSON.
- The source is the ground truth: an operator's exported methods *are* its endpoints.

Which operators are reachable depends on which are enabled in the config — a section with
`"enabled": false` removes the operator and all of its endpoints.

## Device actions

Operators that control devices (fritz, tuya, pixeldisplay) register *actions* per device, so you can
control a device without knowing the operator functions or raw encodings behind it. Universal
capabilities use the same canonical name on every operator:

| Action | Parameters |
|---|---|
| `turnOn`, `turnOff`, `toggle` | none |
| `setLevel` | `brightness`: int, percent 0-100 |
| `setColor` | `color`: color name (`red`, `green`, ...) or hex string, e.g. `#ff0000` |
| `setColorTemperature` | `temperature`: int, Kelvin |
| `setTargetTemperature` | `temperature`: float, °C, plus `off`/`comfort`/`eco` labels where the device has them |
| `setTargetHumidity` | `humidity`: int, percent |

Capabilities a device kind has on its own keep a descriptive name (`setWorkMode`, `setFanSpeed`,
`drawText`, ...), always with a typed, readable parameter.

Every action takes either no value at all, or exactly one, passed as the optional `value`
argument. The `Param` of an action describes it: the readable name, the type, and the labels a
caller may send. Actions without a parameter are executed by just leaving `value` out.

```bash
curl 'localhost:8080/device/getActionsPerCategory'   # which devices have actions (id + alias)
curl 'localhost:8080/device/getActions?deviceCategory=tuya&deviceName=dehumidifier'
# -> {"setTargetHumidity":{"Param":{"Name":"humidity","Type":"int"}}, "turnOn":..., ...}

curl 'localhost:8080/device/getActionParams?deviceCategory=fritz_dev&deviceName=17&actionName=setTargetTemperature'
curl -X POST 'localhost:8080/device/executeAction?deviceCategory=tuya&deviceName=dehumidifier&actionName=setTargetHumidity&value=60'
curl -X POST 'localhost:8080/device/executeAction?deviceCategory=fritz_dev&deviceName=17&actionName=setTargetTemperature&value=21.5'
```

Values stay readable even when the operator function takes raw ones: the heating action
`setTargetTemperature` takes °C instead of a half-degree code, and `setLevel` percent even
where the device counts 0-255. `setLevel` is the name for any percentage level, so it covers lamp
brightness and blind position alike.

## Arguments

Arguments come from the URL query string. For `POST` requests there are three conventions:

| Request | Result |
|---|---|
| Query string | Always used as arguments |
| `application/x-www-form-urlencoded` body | Form fields become **arguments** (if the query string had none) |
| Raw body with any other content type | Becomes the **input** of the operator |
| Form with fields `input` + `input-content-type` | Those become the input, the rest become arguments |

This matters: a JSON body sent with the default curl content type is treated as a form, not as
input. Send JSON explicitly:

```bash
curl -X POST 'localhost:8080/flowbuilder/createFlow?flowID=myflow' \
  -H 'Content-Type: application/json' \
  --data-binary '{"Operations":[{"Operator":"utils","Function":"noop"}]}'
```

Which of the two a function expects is visible in the UI form: a function that wants a body
(e.g. `createFlow`, `store/set`) reads the *input*, the others read *arguments*.

## Responses

Operators answer with an HTTP status code and a content type of their own choosing, so error
codes are meaningful:

| Code | Meaning |
|---|---|
| 200 | Success |
| 400 | Bad arguments, or a validation error — the body contains the message |
| 404 | Unknown flow / unknown key / unknown operator or function |
| 417 | A previous operation in a flow failed |
| 500 | Internal error |

For an operator whose functions are Go methods, an unknown function is a `404` and an empty
function name is a `400`, each listing the valid names so a typo can be corrected without a
second request. (Operators with dynamic functions — `store`, `mqtt`, `fritz`, `exec` — read the
name themselves and answer with their own errors instead.)

```bash
curl 'localhost:8080/utils/nosuchfn'
# Function "nosuchfn" not found in operator "Utils". Available functions: ConvertFormDataToInput, Echo, ...
curl 'localhost:8080/curl/'
# No function given for operator "Curl". Available functions: Get, Post, PostForm
```

Every response carries an `X-Freeps-ID` header with the request's trace ID, which you can find in
the log.

A `?redirect=<url>` argument turns a *successful but empty* response into a `302`, which is how
the UI chains actions and then shows a page.

## Executing flows

```bash
curl 'localhost:8080/flow/<flowID>?arg=value'      # run one flow
curl 'localhost:8080/flowbytag/<tag>'              # run all flows carrying a tag
```

Note that `GET /flow/` (with an empty flow name) is not a listing — it is a `400` whose body
lists the available flows. For the flow *definitions* see
[flows](flows.md#listing-flows).

## The flowbuilder API

`flowbuilder` is the operator for creating and modifying flows over HTTP. See
[flows](flows.md#creating-flows-programmatically) for the full description and examples.

| Endpoint | Purpose |
|---|---|
| `POST /flowbuilder/createFlow?flowID=…` | Create/replace a flow from a JSON body, directly in the engine |
| `GET /flowbuilder/getFlow?flowID=…` | Read a flow from the engine |
| `GET /flowbuilder/listFlows[?tags=a,b][&kind=k][&details=true]` | List flows (brief by default, full definitions with `details=true`). `kind` is repeatable |
| `POST /flowbuilder/deleteFlow?flowID=…` | Delete a flow (a backup is kept in the store) |
| `POST /flowbuilder/addOperation` | Insert an operation |
| `POST /flowbuilder/setOperation` | Change one operation |
| `POST /flowbuilder/removeOperation` | Delete one operation |
| `POST /flowbuilder/promoteFlow` | Copy a draft from the store into the engine |
| `GET /flowbuilder/executeFlowFromStore?flowName=…` | Run a draft without registering it |
| `GET /flowbuilder/listOperators` | Name and description of all registered operators |
| `GET /flowbuilder/listFunctions?operator=…` | Name and description of the functions of one operator |
| `GET /flowbuilder/operatorArgs?operator=…&function=…` | Name, type, requiredness and description of every argument |
| `GET /flowbuilder/argDetails?operator=…&function=…` | The same, plus the value suggestions for every argument |

## The web UI

| URL | Contents |
|---|---|
| `/ui/` | Flow editor home |
| `/ui/editFlow?flow=<id>` | Edit one flow |
| `/ui/<template>` | Render any bundled or custom template |
| `/ui/simpleTile?header=…&button_On=<flow>&button_Off=<flow>` | A single button tile |

Templates live in `connectors/ui/templates/` and can be overridden per installation by putting a
file of the same name into `<config dir>/templates/`.
