# sz_search_flask

> **Archived.** This example is for the Senzing® SDK v3. For v4, use
> [sz_search_flask-v4](https://github.com/brianmacy/sz_search_flask-v4).

An example of a scalable search REST service with the Senzing SDK v3 and Flask.

## What it does

`sz_search_flask.py` starts one `G2Engine` and a thread pool, and serves `POST /search` on port 5000. The request body is a
Senzing JSON search document, passed to `searchByAttributesV3`; the response is the engine's JSON result.

Query parameters:

| Parameter | Meaning |
|---|---|
| `flags` | Engine flags separated by `\|` (for example `G2_SEARCH_INCLUDE_FEATURE_SCORES\|G2_ENTITY_INCLUDE_RECORD_DATA`). Default: `G2_SEARCH_BY_ATTRIBUTES_DEFAULT_FLAGS`. |
| `profile` | A search profile name, passed through to the engine. |

## Configuration (environment)

| Variable | Meaning |
|---|---|
| `SENZING_ENGINE_CONFIGURATION_JSON` | Required. The engine configuration JSON. |
| `SENZING_THREADS_PER_PROCESS` | Optional. Worker threads; default is what `ThreadPoolExecutor` chooses. |

## Running

```bash
docker build -t sz_search_flask .
docker run -p 5000:5000 -e SENZING_ENGINE_CONFIGURATION_JSON sz_search_flask
curl -X POST --data '{"NAME_FULL":"Robert Smith"}' http://localhost:5000/search
```

`sz_search_flask_perftest.py FILE -u URL` posts each line of a JSON lines file to the service in parallel and reports throughput and latency.
