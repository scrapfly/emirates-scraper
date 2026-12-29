<p align="center">
  <a href="https://scrapfly.io/scrapers/emirates"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Emirates Scraper for Python. Flight options and fares." width="100%">
  </picture></a>
</p>

# Emirates Scraper for Python

Use `scrape_flights` with the departure and arrival airports. Change the travel dates to compare offers on the same route.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-emirates-flights) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/emirates-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [emirates.py](emirates.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flights` | `origin`, `destination`, `departure_date` | `return_date`, `locale` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flights '{"origin": "ORIGIN", "destination": "DESTINATION", "departure_date": "DEPARTURE_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

This JSON Schema lists common fields. A page may omit some of them.

### `scrape_flights`

```json
{
  "type": "object",
  "properties": {
    "locale": {"type": "string"},
    "trip_type": {"type": "string"},
    "origin": {"type": "string"},
    "destination": {"type": "string"},
    "route": {"type": "string"},
    "search_date": {"type": "string"},
    "departure_date": {"type": "string"},
    "return_date": {"type": ["string", "null"]},
    "lowest_fare": {"type": "object"},
    "flights": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "airline": {"type": "string"},
          "flight_number": {"type": "string"},
          "departure_time": {"type": "string"},
          "departure_airport": {"type": "string"},
          "arrival_time": {"type": "string"},
          "arrival_airport": {"type": "string"},
          "duration": {"type": ["string", "null"]},
          "stops": {"type": "integer"},
          "layovers": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "airport": {"type": "string"},
                "duration": {"type": ["string", "null"]}
              }
            }
          },
          "price": {
            "type": "object",
            "properties": {"amount": {"type": "number"}, "currency": {"type": "string"}}
          },
          "cabin_class": {"type": "string"},
          "plane_model": {"type": "string"},
          "fare_brand": {"type": "string"},
          "seats_available": {"type": "integer"}
        }
      }
    }
  }
}
```

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/emirates-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
