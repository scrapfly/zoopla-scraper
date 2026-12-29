<p align="center">
  <a href="https://scrapfly.io/scrapers/zoopla"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Zoopla Scraper for Python. Property listings and search." width="100%">
  </picture></a>
</p>

# Zoopla Scraper for Python

Set the location slug and query type in `scrape_search`. Use the page limit to control how many results pages you request.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-zoopla) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/zoopla-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [zoopla.py](zoopla.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `scrape_all_pages`, `location_slug` | `max_scrape_pages`, `query_type` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"scrape_all_pages": false, "location_slug": "LOCATION_SLUG", "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "price": {"type": ["integer", "null"]},
      "priceCurrency": {"type": "string"},
      "url": {"type": ["string", "null"]},
      "image": {"type": ["string", "null"]},
      "address": {"type": ["string", "null"]},
      "squareFt": {"type": ["integer", "null"]},
      "numBathrooms": {"type": ["integer", "null"]},
      "numBedrooms": {"type": ["integer", "null"]},
      "numLivingRoom": {"type": ["integer", "null"]},
      "description": {"type": ["string", "null"]},
      "justAdded": {"type": ["boolean", "null"]},
      "agency": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · id, url, title, address</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["integer", "null"]},
      "url": {"type": ["string", "null"]},
      "title": {"type": ["string", "null"]},
      "address": {"type": ["string", "null"]},
      "price": {
        "type": "object",
        "properties": {
          "amount": {"type": ["integer", "null"]},
          "currency": {"type": "string"}
        }
      },
      "gallery": {"type": "array", "items": {"type": "string"}},
      "floorArea": {"type": ["string", "null"]},
      "numOfReceptions": {"type": ["integer", "null"]},
      "numOfBathrooms": {"type": ["integer", "null"]},
      "numOfBedrooms": {"type": ["integer", "null"]},
      "propertyTags": {"type": "array", "items": {"type": "string"}},
      "propertyInfo": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "label": {"type": ["string", "null"]},
            "value": {"type": ["string", "null"]}
          }
        }
      },
      "propertyDescription": {"type": "array", "items": {"type": "string"}},
      "coordinates": {
        "type": "object",
        "properties": {
          "googleMapeSource": {"type": ["string", "null"]},
          "latitude": {"type": ["number", "null"]},
          "longitude": {"type": ["number", "null"]}
        }
      },
      "nearby": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "title": {"type": ["string", "null"]},
            "distance": {"type": ["number", "null"]},
            "unit": {"type": ["string", "null"]}
          }
        }
      },
      "agent": {
        "type": "object",
        "properties": {
          "name": {"type": ["string", "null"]},
          "logo": {"type": ["string", "null"]},
          "url": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/zoopla-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
