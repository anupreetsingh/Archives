# Turfco Landscape Co. – Software Development Engineer (Jan 2023 – Jun 2024)

## Other work (not on this resume)

- Built the quoting platform (React, Express, PostgreSQL). Prices come from rule rows the owners edit in an admin console (e.g. slope +15%), cached in Redis, so a seasonal price change is an admin edit, not a deploy. Quote turnaround went from about 2 days to under a minute.
- Built online booking and payments: Stripe Checkout deposits (25%), idempotent payment webhooks, and Kafka workers for confirmations, customer emails and crew allocation. About 1,100 orders, $600K+ in bookings, no duplicate charges.

    Used for ordering things like mulch, compost, topsoil, pea gravel, river, crushed concrete, leveling sand, flagstone, grass seed, lime.
- Scaled it from one EC2 instance to an autoscaling multi-AZ AWS setup (CloudFront, ALB, RDS) that held 900 req/s at under 120 ms p99 in load tests, sized for the ~10× spring peak.
- Built the React front end with JWT login and owner-only admin pages.
- This platform saved every quote, booking and job record, which is the data the three models below are trained on.

## Weekly demand forecast

> Built a predictive model of weekly job demand per service line (seasonal regression in statsmodels with weather and quote-volume indicators) at 12% MAPE, turning it into crew staffing plans for ∼10× spring peaks.

At Turfco, demand swings about 10 times between a January week and the spring peak, and each service line has its own season. Spring cleanup peaks in March and April, aeration has a spring and a fall season, fertilizing comes in rounds from spring to fall, mowing runs steadily from April to October, and fall cleanup lands in October and November. The owners needed to know how many crews to hire and when, because seasonal workers have to be hired weeks before the rush. I turned the job records into weekly job counts for each service line and fit a separate seasonal regression for each one in statsmodels, because one shared model would blur a March peak and an October peak into a curve that fits neither.

Every model used the same four kinds of features. The first is the shape of the season. A regression can only draw a straight line through a raw week number, and it would treat week 52 and week 1 as far apart, so I turned the week of the year into a sine and a cosine, which places the weeks on a circle where week 52 sits right next to week 1. The model learns one weight for each, and together they draw a smooth yearly wave whose peak can land on any week, at any height. A second sine and cosine pair that repeats twice a year adds a second hump, for lines like aeration. The second feature is a trend, so growth from one year to the next shows up. The third is weather: that week's average temperature and rainfall, since a warm, dry April week pulls jobs forward and a rainy one pushes them back. The fourth is last week's quote requests, because quotes come before bookings, and using last week's number means it's already known when the forecast is made.

I tested it the way it would really be used, training on earlier weeks and forecasting the following ones, and it was off by about 12% on average. Then I added up every line's forecast jobs times the hours each job takes, turned that into the number of crews needed each week, and planned toward the high end of the forecast range, because in peak season a missing crew costs more than an idle one. That gave the owners a staffing plan ahead of the spring peak instead of scrambling once it hit.

Keeping it current needs neither a developer nor a deploy. Every Monday a scheduled job adds last week's actual job counts, refits each line's model in seconds, and writes the new forecasts and crews needed into a table that the owners' dashboard reads. A refit only changes the model's numbers, its coefficients, not the code, so nothing is redeployed, and each version of the coefficients is saved so a bad refit can be rolled back. A person only steps in when an alert fires, such as the job failing or actual demand landing outside the forecast range several weeks in a row.

### How it works

```text
job records (bookings, crew calendar) + quote requests (estimates) + weather history
      ↓
weekly counts per service line
      ↓
features: season shape, trend, that week's weather, last week's quote volume
      ↓
one seasonal regression per service line (statsmodels)
      ↓
rolling time-based backtest → 12% MAPE
      ↓
forecast jobs → crew-hours → crews needed per week, planned to the upper interval
      ↓
staffing plan: hire and schedule seasonal crews before the ~10× spring peak
```

Each line has its own season, so each gets its own model:

```text
spring cleanup   Mar – Apr
aeration         Apr – May, and again Sep – Oct
fertilizing      in rounds, spring to fall
mowing           Apr – Oct, steady
fall cleanup     Oct – Nov
```

One shared model would learn a single season shape and blur a March peak and an October peak together. Every line uses the same formula and features, fit only on its own weekly counts. The lines are added back together only at the staffing step.

### Features

1. Season shape from the sine and cosine of the week number (Fourier terms). A regression multiplies each input by one weight, so a raw week number can only draw a straight line across the year, and it treats week 52 and week 1 as far apart. sin(2π·week/52) and cos(2π·week/52) place every week on a circle:

   ```text
   week    sin     cos
   1       0.12    0.99
   13      1.00    0.00     late March
   26      0.00   −1.00     late June
   39     −1.00    0.00     late September
   52      0.00    1.00     next to week 1
   ```

   The model learns a weight for each, and a·sin + b·cos is a smooth yearly wave. a = 1, b = 0 peaks at week 13; a = 0, b = −1 peaks at week 26; any mix puts the peak on any week, at any height. A second pair, sin(4π·week/52) and cos(4π·week/52), repeats twice a year and adds a second hump, for lines like aeration with a spring and a fall season. That's 4 parameters instead of 51 week-of-year dummies, which matters with only a couple of seasons of data.
2. Trend: a week counter, so year-over-year growth shows up.
3. Weather: weekly mean temperature and total rainfall. A warm, dry April week pulls jobs forward; a rainy one pushes them back.
4. Quote volume, lagged one week. Quotes come before bookings, so last week's quote requests are a leading indicator, a number that moves before the thing you forecast. Because it's lagged, it's already known when the forecast is made, so there's no leakage.

### Model

A seasonal regression is a linear regression whose inputs include the season terms. It's fit on log(jobs), so effects multiply: the spring peak multiplies demand, and a warm week adds a percentage rather than a fixed number of jobs.

`smf.ols(formula, data).fit()` fits it, and `results.get_prediction(new_data).summary_frame(alpha)` gives the forecast with a prediction interval.

```python
for k in (1, 2):                                            # 1 = yearly wave, 2 = two humps
    weekly[f"s{k}"] = np.sin(2 * np.pi * k * weekly.week_of_year / 52)
    weekly[f"c{k}"] = np.cos(2 * np.pi * k * weekly.week_of_year / 52)

model = smf.ols("np.log1p(jobs) ~ s1 + c1 + s2 + c2 + t + temp + rain_mm + quotes_lag1",
                data=train).fit()
pred = model.get_prediction(test).summary_frame(alpha=0.2)  # 80% interval
forecast = np.expm1(pred["mean"])
staff_to = np.expm1(pred["obs_ci_upper"])                   # plan crews to the upper end
```

- Reading it: on the log scale, a temperature coefficient of 0.04 means each degree warmer adds about 4% more jobs. Owners can follow that.
- Why not LightGBM: trees can't extrapolate a trend, a couple of years of weekly data is too little for them, and the regression gives readable coefficients and prediction intervals.
- Residual check: `model.summary()` reports Durbin-Watson. If errors are correlated week to week, add last week's jobs as a feature.

### Evaluation

```text
train on weeks 1..w  →  forecast w+1 .. w+h  →  slide w forward, repeat
```

MAPE is the average of |actual − forecast| / actual × 100. Example: 100 actual jobs forecast as 88 is a 12% error that week (see [Regression](Concepts.md#regression)).

- Near-zero weeks: MAPE explodes in quiet winter weeks (2 jobs forecast as 4 is 100% error), so report it over in-season weeks, or use WAPE (Σ|error| / Σactual).
- Weather caveat: the backtest used the weather that actually happened. In real use you have a weather forecast for 1–2 weeks and seasonal normals beyond that, so live error is somewhat higher. Say this before they do.
- Baseline: seasonal naive, the same week last year. "12% vs X% for last year's week" is stronger than 12% alone.

### From forecast to staffing

```text
forecast jobs × average hours per job   = crew-hours that week
crew-hours ÷ hours one crew covers/week = crews needed

e.g. 120 cleanups × 3 h + 80 aerations × 1 h = 440 crew-hours → 440 ÷ 45 ≈ 10 crews (vs about 1 in January)
```

Plan to the upper end of the 80% interval: in peak season a missing crew costs more than an idle one. The forecast horizon has to cover the hiring lead time, a few weeks out.

### Keeping it current

```text
scheduler fires every Monday (e.g. EventBridge Scheduler or cron)
  ↓ Python job: read last week's bookings from Postgres
  ↓ refit each service line's model
  ↓ save the coefficients as a new version; write forecasts and crews needed to a forecasts table
  ↓ checks: did the job succeed? did last week's actuals land inside the interval?
       ├─ yes → the owners' dashboard just shows the new rows
       └─ no  → alert a person
```

- No deploy: a refit changes the model's numbers (the coefficients and intercept, about nine per line), not the code. A deploy is only needed when code changes: a new feature, a new formula, a bug fix.
- Batch prediction: the weekly job loads the model and writes the forecasts; the dashboard only reads stored numbers. Loading a model at request time is only needed when a model scores on demand, for example if the quote page showed each quote's P(book) live. The quote-to-booking model below runs offline instead, to choose the multipliers.
- Keep the previous version, so a bad refit can be rolled back.
- Someone still has to own the alerts after handover.

### If asked

- Little history? A compact season shape (Fourier terms) plus drivers (weather, quotes) that explain variation within a season.
- Why not ARIMA or Prophet? Small data, a trend to extrapolate, readable coefficients and prediction intervals were what the owners needed.
- Isn't quote volume leakage? No, it's lagged one week.
- FS link: banks staff call centers the same way, forecasting weekly call volume with seasonality and drivers, then converting it to agents per shift. Also ATM cash demand and transaction volumes; stress testing regresses losses on macro drivers.

### Have ready

- Where the job data came from and how many weeks or years. Online bookings alone are too few for weekly counts per line, so this is probably all job records, including phone bookings.
- How the 12% was computed (in-season or all weeks, which horizon) and the baseline's number.
- Hours per job and crew capacity used in the staffing conversion.

## Quote-to-booking model and pricing optimization

> Modeled quote-to-booking odds in LightGBM on price, service, lot size, and pricing rules, then optimized rule multipliers to maximize expected revenue above the owners' margin floor, lifting conversion from 31% to 38%.

Turfco's quotes came from the rule engine I built. Each service has a base rate, and rules the owners edit multiply it up or down. A multiplier is how a rule adjusts the price for something that changes the job or the demand. For example, a large lot gets a volume discount of ×0.95, a steep slope takes longer to work so it's ×1.15, a spring peak week is ×1.10 because crews are in short supply, and a biweekly plan gets a lower per-visit rate for committing to the season. So a 9,000 sq ft aeration on a steep slope in April starts at $225 and ends up at about $270. The owners used to set those multipliers on instinct each season, and nobody knew which ones were costing them bookings.

Every quote was saved with its inputs, the rules that fired and the final price, so I joined quotes to bookings to see which ones turned into jobs; about 31% did. I trained a LightGBM model on that history to predict the chance a quote gets booked, from the price, the service, the lot size, the rules that fired and the season. Because the owners repriced every season, similar jobs had been quoted at different prices, and that is what let the model learn how much a higher price lowers the odds. I also constrained it so a higher price could never make a booking more likely, because otherwise noise could create a price range where it looked that way, and the optimizer would chase it.

That turned the owners' trade-off into numbers. A higher price earns more per job, but fewer people book, so a quote's expected revenue is its price times the chance it gets booked: $500 at a 35% chance is worth $175, more than $550 at 28%. Then I ran what-if replays over past quotes. I changed one rule's multiplier, say the slope rule from 1.15 to 1.10, re-priced every past quote with the rule engine, let the model predict the new booking chances, and added up the expected revenue. I tried each rule's multiplier in small steps between 0.85 and 1.15, the range the data had actually seen, kept the best one, and repeated until nothing changed. A hard floor kept every quote above the owners' minimum margin, so the search couldn't buy bookings by giving away profit. The model only ran offline for this search. The owners typed the winning multipliers into the admin console, new quotes used them with no code change, and the share of quotes that turned into bookings rose from 31% to 38%, because some segments had been priced above the point where they earned the most.

### How it works

```text
every quote saved: inputs (service, lot size, frequency, property flags), fired rules, price
      ↓
join to bookings → label = booked within N days of the quote
      ↓
LightGBM classifier → P(book | price, service, lot size, rules, season)
      ↓
time-based split; AUC, log loss, calibration check
      ↓
expected revenue per quote = P(book) × price
      ↓
search rule multipliers to maximize total expected revenue, price never below the margin floor
      ↓
owners enter the new multipliers in the admin console → conversion 31% → 38%
```

### How a quote is priced

A base rate is multiplied by every rule whose condition matches the quote:

```text
aeration, 9,000 sq ft lot, steep slope, booked in a spring peak week

base:   $0.025/sq ft × 9,000          = $225.00
rule:   lot > 8,000 sq ft  → ×0.95    = $213.75
rule:   steep slope        → ×1.15    = $245.81
rule:   spring peak week   → ×1.10    = $270.39  ← quoted price
```

What each kind of multiplier is for:

```text
rule type        example                     why it exists
lot size         > 8,000 sq ft → ×0.95       volume discount: setup and travel are spread over more area
difficulty       steep slope → ×1.15         the job takes longer and is harder on equipment
season           spring peak week → ×1.10    crews are scarce and demand is high
frequency        biweekly plan → ×0.90       lower per-visit rate for committing to the season
property flags   gated yard, pets → ×1.05    extra time on site
```

These multipliers are the knobs the optimization turns.

### The model

- Label: 1 if the quote turned into a booking within N days (e.g. 14), else 0. About 31% were 1, so no imbalance handling was needed.
- Features: price, service, lot size, visit frequency, which rules fired and their multipliers, week of year, and days between the quote and the requested date.
- Where the price signal comes from: the owners repriced every season, so similar jobs were quoted at different prices over time. That variation is what lets the model learn how price moves booking odds, with service and lot size held fixed.
- Monotone constraint: without it, noise can make the model believe a higher price raises booking odds in some range, and the optimizer would exploit exactly that.

`monotone_constraints` takes one value per feature: −1 means the prediction can only go down as that feature goes up.

```python
mono = [-1 if c == "price" else 0 for c in X_tr.columns]   # higher price never raises P(book)
clf = lgb.LGBMClassifier(n_estimators=1000, learning_rate=0.03, monotone_constraints=mono)
clf.fit(X_tr, y_tr, eval_set=[(X_va, y_va)], callbacks=[lgb.early_stopping(100)])
```

- Calibration matters here because the probability is used as a number: P(book) × price. If the model says 0.40 when the true rate is 0.30, expected revenue is overstated (see [Calibration](Concepts.md#calibration)).

### The optimization

Expected revenue for one quote, with cost $330 and a 25% margin floor (price ≥ $412):

```text
price   P(book)   expected revenue
$550    0.28      $154
$500    0.35      $175   ← best
$450    0.38      $171
$400    0.40      —      below the margin floor, not allowed
```

The optimizer tunes the rule multipliers, not individual prices, because the platform prices from rules the owners can edit. The output has to be something they can type into the admin console.

```python
def expected_revenue(mults):
    price = np.maximum(reprice(quotes, mults), quotes.cost * (1 + MARGIN_FLOOR))  # rerun rules, enforce floor
    p_book = clf.predict_proba(features(quotes, price))[:, 1]
    return (p_book * price).sum()

grid = np.arange(0.85, 1.16, 0.05)              # stay within the range the data has seen
for _ in range(3):                               # coordinate search: one rule at a time
    for rule in mults:
        mults[rule] = max(grid, key=lambda m: expected_revenue({**mults, rule: m}))
```

One replay step, e.g. the slope rule from 1.15 to 1.10: every past steep-slope quote drops about 4%, the model's P(book) for those quotes rises, and the total Σ P(book) × price either goes up (keep 1.10) or down (go back to 1.15).

- Offline only: the model is used to choose the multipliers. The live quote form only runs the rule engine with the new values. Rerun the search whenever the owners plan a seasonal repricing.
- Why a grid and not gradients: a tree model's output is a step function of price, so gradients are zero almost everywhere. With a handful of rules, searching one multiplier at a time is fast.
- Why bounded: the model only knows prices close to ones it has seen. Far outside that range its predictions are guesses.
- Why conversion rose: on some segments prices were above the revenue-maximizing point, so lowering those multipliers earned more in total while more customers booked.

### If asked

- Conversion went up, but did revenue? The objective was expected revenue above the margin floor; conversion is the headline. Know the revenue-per-quote change.
- Isn't the price effect confounded, since bigger jobs cost more? The model also sees service and lot size, so the price effect is learned with those held fixed.
- How was 31% → 38% measured? Comparing comparable periods, ideally the same season year over year, because a raw before/after mixes in the season. An A/B test would be cleaner.
- FS link: this is price-response modeling, the same idea banks use to set loan and deposit rates (P(accept | rate) × margin), under constraints like a minimum margin.

### Have ready

- The label window N, the number of quotes, which rules were tuned, and the margin floor.
- How and over what period 31% → 38% was measured, and the revenue impact.

## Add-on recommender and A/B test

> Built an add-on recommender for the quote page that suggests services from co-booking patterns, A/B tested it against fixed suggestions, and presented the lift to the owners, raising add-on attach rate from 14% to 18%.

On the quote page, every customer used to see the same fixed add-on suggestions, whatever they were booking. I built a recommender that suggests add-ons from co-booking patterns, the services past customers booked together in the same order. For aeration, for example, 90 of 200 bookings also included overseeding: a 45% rate, against 8% across all orders, so overseeding is booked more than five times as often with aeration as without it. That makes sense, because aeration opens up the soil, so it's the natural moment to seed. Fertilizing, by contrast, came with 30% of aeration bookings but also with 30% of all orders, so it's popular with everyone and says nothing specific about aeration. So for each service I ranked add-ons by how often they came with it, kept only those booked with it more often than usual and with enough examples to trust, about 20 or more, and stored the top three in a table the quote page looks up. Services with too few orders fall back to the fixed list.

To know whether it actually helped, I ran an A/B test. Each visitor was assigned to one version by hashing their ID, so a returning visitor always saw the same one. Half saw the fixed suggestions and half saw the new ones, in the same weeks, so the season, weather and prices affected both groups equally. I compared the share of bookings that included at least one add-on, and also tracked overall bookings and order value to make sure the new suggestions didn't distract people from booking the main service. The share rose from 14% to 18%. When I presented it to the owners, I didn't lead with statistics. I said that out of every hundred bookings, four more now include an add-on, and that because both versions ran at the same time, the season couldn't explain it. They switched it on for everyone.

### How it works

```text
past bookings → which services were booked together (same order)
      ↓
for each service A, score every other service B: support, confidence, lift
      ↓
on the quote page for A: top 3 B by confidence, lift > 1, enough support, not already in the quote
      ↓   (too few examples → fall back to the fixed list)
A/B test: visitors split at random → control: fixed suggestions, treatment: co-booking suggestions
      ↓
metric: attach rate = bookings with ≥ 1 add-on / bookings
      ↓
14% → 18%, significance test → presented to the owners → rolled out
```

### Co-booking scores

```text
support(A, B)    = bookings with both A and B                        e.g. 90
confidence(A→B)  = bookings with both / bookings with A = P(B | A)    e.g. 90 / 200 = 0.45
lift(A→B)        = P(B | A) / P(B)                                    e.g. 0.45 / 0.08 = 5.6
```

- Confidence ranks the suggestions: how often people booking A also take B.
- Lift filters out products that are popular with everyone. Lift > 1 means B is more likely with A than without it.
- Minimum support (e.g. at least 20 co-bookings) keeps one-off coincidences out.

Co-booking means services in the same order:

```text
order 1: aeration, overseeding
order 2: aeration, fertilizing
order 3: spring cleanup, gutter cleaning
order 4: aeration, overseeding, fertilizing
order 5: mowing
```

Scored for A = aeration (200 bookings):

```text
add-on         booked with aeration   P(B | A)   P(B) overall   lift
overseeding    90 / 200               0.45       0.08           5.6   ← show
fertilizing    60 / 200               0.30       0.30           1.0   ← popular with everyone, no specific link
gutter clean   10 / 200               0.05       0.12           0.4   ← less likely than usual with aeration
```

This is market-basket analysis, the same idea as "frequently bought together." Unlike the Santander ranker, it uses no customer features; it needs only what's in the current quote.

### How it's served

No model runs when the page loads. The scores are computed offline from order history and stored, e.g. as `addon_suggestions(service, addon, confidence, lift)`, refreshed weekly or monthly. The quote page looks up the selected service and drops any add-on already in the quote. This is batch prediction, the same idea as the forecast.

### The A/B test

- Unit: the visitor, not the page view. `hash(visitor_id) % 2` picks the arm, so a returning visitor always sees the same version.
- Why A/B and not before/after: both arms run in the same weeks, so season, weather and prices affect them equally. The difference is the recommender.
- Primary metric: attach rate. Guardrails: overall conversion and average order value, to check the new suggestions didn't distract people from booking.
- Run whole weeks (weekday and weekend behavior differ), decide the duration up front, and don't stop the moment it looks significant.

Sample size to detect 14% → 18% at 5% significance and 80% power:

```text
n per arm ≈ (1.96 + 0.84)² × (0.14 × 0.86 + 0.18 × 0.82) / 0.04² ≈ 1,300 bookings
```

`proportions_ztest(count, nobs)` returns the z statistic and p-value for two proportions.

```python
from statsmodels.stats.proportion import proportions_ztest
z, p = proportions_ztest(count=[attached_treat, attached_ctrl], nobs=[bookings_treat, bookings_ctrl])
```

With the observed 4-point lift, about 650 bookings per arm is the minimum for p < 0.05. A worked example with made-up counts:

```text
control:    112 of 800 bookings with an add-on = 14%
treatment:  144 of 800 bookings with an add-on = 18%

pooled rate p̄ = 256 / 1,600 = 0.16
standard error = √(0.16 × 0.84 × (1/800 + 1/800)) ≈ 0.0183
z = (0.18 − 0.14) / 0.0183 ≈ 2.18  →  p ≈ 0.03, significant at 5%
```

### If asked

- Why lift and not just counts? Counts favor services everyone books anyway; lift shows what A specifically adds.
- What about rare services? Below the support threshold, show the fixed list.
- How did you present it? Attach rate 14% → 18% means 4 more add-ons per 100 bookings, times the average add-on price, in revenue the owners can picture.
- FS link: the same as cross-sell and next-best-offer in retail banking, and banks A/B test offer placement in their apps the same way.

### Have ready

- How many bookings were in each arm, the p-value, and how long the test ran. With fewer than about 650 per arm, a 14% → 18% difference isn't significant at 5%.
- Whether co-booking meant the same order or the same customer within a season.
