# Practice Task: Build a "Travel Buddy" MCP Assistant

## Goal

You've already built an MCP setup with math tools, note tools, and a
weather tool (the last one using a real, live API). Now you'll practice
the exact same pattern again, but with **3 brand-new tools** — and this
time, every API is **completely free and needs NO signup, NO API key,
and NO login**. That means you can focus 100% on the MCP pattern
without worrying about keys or accounts.

You're going to build a small AI agent called **"Travel Buddy"** that
can help someone plan a trip by:

1. Looking up basic info about a country
2. Giving a random bit of advice (a fun little extra for the trip!)
3. Converting money between currencies

## Why these 3 APIs?

| Tool | API | Needs a key? | Transport to use |
|---|---|---|---|
| Country info | [APICountries](https://apicountries.com) | No | `stdio` |
| Random advice | [Advice Slip API](https://api.adviceslip.com) | No | `stdio` |
| Currency conversion | [Frankfurter](https://www.frankfurter.app) | No | `streamable-http` |

Notice we're deliberately mixing transports again, just like before
(math/notes = `stdio`, weather = `streamable-http`) — this is good
practice for recognizing when to use each one.

---

## Before you start

- Reuse your existing project folder / `requirements.txt` — you already
  have `mcp`, `requests`, `langchain-mcp-adapters`, `langchain-groq`,
  `langgraph`, and `python-dotenv` installed. **No new packages needed**
  for this task, since none of these 3 APIs need an SDK.
- No `.env` changes needed either — none of these APIs need a key at all.
- Test each API URL directly in your browser FIRST, before writing any
  Python. If it works in the browser, it'll work in `requests` too.

---

## Tool 1: Country Info (`country_server.py`) — `stdio`

**API used:** APICountries — no key needed.

> **A note on this API:** the well-known "REST Countries" API
> (`restcountries.com`) used to be the standard free choice here, but
> it has since been shut down for free use — its new v5 requires a
> paid API key. **APICountries** (`apicountries.com`) is a separate,
> still-free, no-key API built as a replacement, with the same kind
> of data and a very similar shape. This is a good real-world lesson:
> free APIs sometimes change their rules, and part of working with
> APIs is knowing how to find an alternative when that happens.

**Try this URL in your browser right now:**
```
https://www.apicountries.com/name/japan
```

You'll get back a JSON list (yes, a *list*, even though we searched for
one country — always use the **first item**, `data[0]`). This API keeps
its fields nice and flat — useful fields inside that first item:

- `name` — a plain string, e.g. `"Japan"`
- `capital` — a plain string, e.g. `"Tokyo"`
- `region` — e.g. `"Asia"`
- `population` — e.g. `125836021`
- `currencies` — a **list** of small objects, e.g.
  `[{"code": "JPY", "name": "Japanese yen", "symbol": "¥"}]`
- `languages` — also a **list** of small objects, e.g.
  `[{"name": "Japanese", "iso639_1": "ja", ...}]`

**What to build:**

```python
# country_server.py  (STARTER — fill in the TODOs)
import requests
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("CountryInfo")

@mcp.tool()
def get_country_info(country_name: str) -> str:
    """Get basic travel info about a country: capital, region,
    population, currency and main language(s).

    Args:
        country_name: The name of the country, e.g. "Japan".
    """
    url = f"https://www.apicountries.com/name/{country_name}"

    try:
        # TODO 1: make the GET request (remember: response = requests.get(url, timeout=10))
        # TODO 2: call response.raise_for_status()
        # TODO 3: turn the response into Python with response.json()
        #         remember this API returns a LIST — use data[0]
        # TODO 4: pull out name.common, capital[0], region, population,
        #         and the first key+value in the currencies dict
        # TODO 5: return one clear, friendly sentence with all that info
        pass
    except requests.exceptions.HTTPError:
        return f"Sorry, I couldn't find a country called '{country_name}'."
    except Exception as e:
        return f"Something went wrong: {e}"

if __name__ == "__main__":
    # TODO 6: which transport should this use? (check the table above)
    mcp.run(transport="___")
```

**Hint for TODO 4 (currencies is a list of dicts, so this trips people up):**
```python
currencies = data[0]["currencies"]   # [{"code": "JPY", "name": "Japanese yen", "symbol": "¥"}]
currency_code = currencies[0]["code"]  # "JPY"
currency_name = currencies[0]["name"]  # "Japanese yen"
```

Same idea for `languages` — it's a list too:
```python
languages = data[0]["languages"]  # [{"name": "Japanese", ...}]
language_list = ", ".join(lang["name"] for lang in languages)
```

---

## Tool 2: Travel Advice (`advice_server.py`) — `stdio`

**API used:** Advice Slip — no key needed.

**Try this URL in your browser:**
```
https://api.adviceslip.com/advice
```

Every time you refresh, you get a different random piece of advice!
The JSON shape looks like:
```json
{"slip": {"id": 123, "advice": "Always trust your gut feeling."}}
```

**What to build:**

```python
# advice_server.py  (STARTER — fill in the TODOs)
import requests
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("TravelAdvice")

@mcp.tool()
def get_travel_advice() -> str:
    """Get a random, fun piece of life advice to accompany trip planning."""
    url = "https://api.adviceslip.com/advice"

    try:
        # TODO 1: make the GET request
        # TODO 2: raise_for_status()
        # TODO 3: convert to a Python dict with .json()
        # TODO 4: dig into data["slip"]["advice"] to get the actual text
        # TODO 5: return a friendly sentence including that advice text
        pass
    except Exception as e:
        return f"Couldn't fetch advice right now: {e}"

if __name__ == "__main__":
    mcp.run(transport="___")  # TODO 6: same question as before — check the table
```

This tool takes **no arguments at all** — notice the function signature
is just `def get_travel_advice() -> str:` with nothing inside the
parentheses. That's a perfectly normal, valid MCP tool.

---

## Tool 3: Currency Conversion (`currency_server.py`) — `streamable-http`

**API used:** Frankfurter — no key needed.

**Try this URL in your browser:**
```
https://api.frankfurter.app/latest?amount=100&from=USD&to=INR
```

Response shape:
```json
{"amount": 100, "base": "USD", "date": "2026-08-29", "rates": {"INR": 8312.4}}
```

**What to build:**

```python
# currency_server.py  (STARTER — fill in the TODOs)
import requests
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("CurrencyConverter")

@mcp.tool()
def convert_currency(amount: float, from_currency: str, to_currency: str) -> str:
    """Convert an amount of money from one currency to another.

    Args:
        amount: How much money to convert, e.g. 100.
        from_currency: 3-letter currency code to convert FROM, e.g. "USD".
        to_currency: 3-letter currency code to convert TO, e.g. "INR".
    """
    url = "https://api.frankfurter.app/latest"
    params = {
        "amount": amount,
        "from": from_currency,
        "to": to_currency,
    }

    try:
        # TODO 1: make the GET request, passing params=params
        # TODO 2: raise_for_status()
        # TODO 3: convert to a Python dict with .json()
        # TODO 4: get the converted value out of data["rates"][to_currency]
        # TODO 5: return a friendly sentence, e.g.
        #         "100 USD is approximately 8312.4 INR."
        pass
    except requests.exceptions.HTTPError:
        return "Sorry, one of those currency codes doesn't look right."
    except Exception as e:
        return f"Something went wrong: {e}"

if __name__ == "__main__":
    # Remember: this is the ONE tool in this task that runs as a
    # web server instead of stdio, so start it in ITS OWN terminal
    # before you run the client — exactly like weather.py before.
    mcp.run(transport="___")  # TODO 6
```

---

## Wiring it into the client (`client_travel_buddy.py`)

You already know this part from before! Update your
`MultiServerMCPClient` dictionary to include all three new servers.
Structure it like this (fill in the transport values):

```python
client = MultiServerMCPClient(
    {
        "country": {
            "command": "python",
            "args": ["country_server.py"],
            "transport": "___",       # TODO
        },
        "advice": {
            "command": "python",
            "args": ["advice_server.py"],
            "transport": "___",       # TODO
        },
        "currency": {
            "url": "http://localhost:8000/mcp",
            "transport": "___",       # TODO
        },
    }
)
```

Everything else — `client.get_tools()`, creating the `ChatGroq` model,
`create_agent(model, tools)`, and calling `agent.ainvoke(...)` — works
**exactly the same way** as your weather/math/notes project. That's
the whole point of MCP: once you know the pattern, adding a new tool
is just "write a function, add a docstring, add it to the dictionary."

---

## How to test it

1. Start `currency_server.py` first, in its own terminal (it's the
   `streamable-http` one, so it needs to be running before the client
   connects).
2. In a second terminal, run `client_travel_buddy.py`.
3. Try asking your agent things like:
   - *"Tell me about Japan"* → should trigger `get_country_info`
   - *"Give me some travel advice"* → should trigger `get_travel_advice`
   - *"Convert 100 USD to INR"* → should trigger `convert_currency`
   - *"I'm planning a trip to Japan — tell me about the country, give
     me some advice, and convert 200 USD to Japanese yen"* → this one
     is fun because the agent has to figure out it needs to call
     **all three tools** to fully answer!

## Checklist before you consider it done

- [ ] All three servers run without errors on their own
      (`python country_server.py`, etc. — for the stdio ones, they'll
      just sit there waiting, which is normal and expected)
- [ ] `currency_server.py` responds when you visit
      `http://localhost:8000/mcp` while it's running
- [ ] The agent correctly picks the right tool for each kind of question
- [ ] The agent can chain multiple tools together in one answer
- [ ] Every function has a clear docstring (the agent depends on it!)

If you get stuck, the fully working solution files are provided
separately (`country_server.py`, `advice_server.py`,
`currency_server.py`, `client_travel_buddy.py` in the `solutions`
files) — but try to fill in the TODOs yourself first. That's where the
actual learning happens!
