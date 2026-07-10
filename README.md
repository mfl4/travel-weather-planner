# travel-weather-planner

A lightweight Python tool that determines whether a journey is feasible or not, taking into account the distance to the destination, the weather and the available transport options. This tool returns a simple Boolean value: `True` if the journey can proceed, `False` if not, based on a set of simple travel rules.

## Contents

| File           | Description                                                     |
| -------------- | --------------------------------------------------------------- |
| `main.py`      | The program that evaluates trip feasibility and prints a result.|
| `LICENSE`      | CC0 1.0 Universal public domain dedication.                     |
| `.gitignore`   | Standard Python ignore rules for version control.               |

## Getting started

1. Make sure you have Python 3 installed.
2. Run the program from the project folder:

   ```bash
   python main.py
   ```

## How it works

The script reads a few inputs — the trip `distance_mi`, the `is_raining` flag,
and which transport options are available (`has_bike`, `has_car`,
`has_ride_share_app`) — then chooses a branch by distance band:

```python
distance_mi = 5
is_raining = False
has_bike = True
has_car = False
has_ride_share_app = False

if not distance_mi:
    print(False)

elif distance_mi <= 1:
    if not is_raining:
        print(True)
    else:
        print(False)

elif distance_mi <= 6:
    if has_bike and not is_raining:
        print(True)
    else:
        print(False)

else:
    if has_car or has_ride_share_app:
        print(True)
    else:
        print(False)
```

### Rules explained

- **Zero distance** (`not distance_mi`): a trip of 0 miles is not considered a
  real trip, so the result is `False`.
- **Very close** (`<= 1` mile): you can walk — allowed only when it is **not**
  raining.
- **Short distance** (`<= 6` miles): a bike works, but only when it is **not**
  raining (`has_bike and not is_raining`).
- **Long distance** (`> 6` miles): you need a car or a ride-share app
  (`has_car or has_ride_share_app`) — a bike is no longer enough.

### Configuration

Adjust the variables at the top of `main.py` to model a different trip:

- `distance_mi` — distance to the destination in miles.
- `is_raining` — `True`/`False` weather flag.
- `has_bike`, `has_car`, `has_ride_share_app` — which transport you have.

## Expected output

With the default values above (`distance_mi = 5`, not raining, bike available):

```
True
```

## Key concepts

- Use `if` / `elif` / `else` to pick one branch from several cases.
- Combine conditions with `and`, `or`, and `not`.
- Nest conditions inside a branch (e.g. weather checks inside a distance band).
- Return a single boolean decision from a small rule set.

## License

Released under [CC0 1.0](LICENSE), placing the work in the public domain.
