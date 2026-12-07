A core problem in ML systems is keeping training data in sync with inference data.

I ran into this recently. This was my first time working on the inference side of the model as well as the infrastructure. I had also never had a data problem shaped like this one, where the same feature can mean one thing in a training table and something slightly different in a live request.

The clearest way to understand it is to walk through one example from start to finish.

## The setup: four data feeds predict ER arrivals

Let's say you want to build a model that predicts how many patients will arrive at an emergency room in the next hour or so.

You have four sources of data:

1. **Years of ER video footage.** Cameras over the entrance and waiting room.
2. **Years of ER records.**
3. **Real-time news.** Headlines about flu outbreaks, heat waves, storms, large events and road closures.
4. **911 call data with timestamps.** Each call, when it came in, and its type. A spike in calls usually means a spike in ambulance arrivals an hour or two later.

![Four data feeds go into one model that predicts arrivals](DIAGRAM_1_URL "wide")

**Each feed is processed on its own, then combined into one row per hour that the model reads.**

## Training

After the ML team does its due diligence on the data, it settles on one row per hour. Each row describes what the ER looked like at the start of that hour, and the label is how many patients arrived in the following four hours. The data model can look as follows.

| window_start | hour_of_day | is_holiday | arrivals_last_4h | waiting_room_avg_4h | high_acuity_pct_4h | calls_911_last_2h | flu_news_24h | arrivals_next_4h (label) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025-01-14 14:00 | 14 | 0 | 31 | 18.5 | 0.22 | 9 | 4 | 36 |
| 2025-01-14 15:00 | 15 | 0 | 34 | 21.0 | 0.26 | 12 | 4 | 41 |
| 2025-07-04 20:00 | 20 | 1 | 27 | 14.2 | 0.31 | 15 | 0 | 38 |

A lot of features are also usually made combining multiple raw data sources into one:

| Feature | Built from | How |
| --- | --- | --- |
| waiting_room_avg_4h | Video footage | Average of the hourly people counts over the last 4 hours |
| calls_911_last_2h | 911 calls | Count of medical calls in the last 2 hours |
| incoming_wave | 911 calls + ER records | calls_911_last_2h ÷ arrivals_last_4h: calls rising faster than arrivals means ambulances are on the way |

The model trains on years of these rows.

## Production

Now you want to roll the model out slowly to a few charge nurses and see how it performs. That means it has to run on real-time data. The problem is that the data exists, but it doesn't look the way the model expects it to.

Look at the features we built. Each one assumes its source behaves exactly the way it did in the training data. In production, those sources come from live systems and APIs, and they change without telling the model.

Take `is_holiday`. In training, it came from a holiday calendar someone loaded once, covering every past year. Live, it comes from a holiday API. Say that API only lists federal holidays. On Family Day evening, `is_holiday` comes back 0. The model learned that holiday evenings are busy, so it predicts an ordinary evening, and the ER is short-staffed.

Or take `flu_news_24h`. The training archive tagged stories about rising flu cases as "flu". The live news API tags the same stories "influenza" or "respiratory illness". During an outbreak, the feature drops from 4 to 0, and the model loses one of its earliest warnings.

Every feature in the table can drift the same way:

| Feature | In training | Live |
| --- | --- | --- |
| is_holiday | A fixed holiday calendar | A holiday API that misses provincial holidays or changes its date format |
| flu_news_24h | An archive tagged "flu" by region | A new news API with different tags and city names instead of regions |
| calls_911_last_2h | A complete call log, every call typed | A live feed where many calls have no type yet, so medical calls are undercounted |
| arrivals_last_4h | Final records with the true arrival time | Records entered late during busy shifts |
| incoming_wave | Two correct inputs divided | Any error in either input carries straight through |

![One changed source quietly changes one feature](DIAGRAM_2_URL "wide")

**The column name never changed, so nothing flagged the problem.**

## The fix: one mapping table that both sides use

The fix is simply a mapping table. How you build it can vary, but fundamentally it is a table that reads the real-time data, translates it into the names and shapes the model understands, and only then lets the model predict.

Each feature gets one row with these fields:

| Field | What it holds | Example: waiting_room_avg_4h |
| --- | --- | --- |
| Model feature name | The name the model was trained on | waiting_room_avg_4h |
| Source and field | Where the raw value comes from, per path | Training: archived hourly counts. Live: streaming counts topic |
| Transformation | The exact logic, shared by both paths | Mean of hourly counts in the window |
| Unit and format | What one unit is, and the expected format | People; float |
| Time semantics | Which timestamp counts, and in which timezone | Footage capture time, local time, not processing time |
| Window | The period the feature covers | The 4 complete hours before window_start |
| Freshness limit | How stale the input can be before it is unusable | Newest hour must be under 20 minutes old |
| Missing-data rule | What happens when the window is incomplete | Average what exists and set a `waiting_room_complete` flag; never fill with 0 |
| Version and owner | Which definition is live, and who changes it | v3; ER analytics team |

The most important rule is that training uses the same table. If the training pipeline reads these definitions too, then both sides compute every feature from the same rules, and a changed source shows up as a change to one row of the table instead of a silent shift in the data.

## What happens today

The industry has three standard versions of the mapping table. Each one is a different answer to the same question: where does the single definition live?

**Feature stores.** You define each feature once, and the platform writes it to two places: an offline store with full history for training, and an online store with the latest values for low-latency inference. The training side uses point-in-time joins, so every training row only sees values that existed at that moment. This is the approach behind Feast, Tecton and the Databricks feature store. It is the mapping table, plus storage.

**Log what the model actually saw.** Uber's food recommendation team took a different route, described in Taming the ML Firehose. One of their bugs came from formatting: training data had language codes like `jp_JA` while live requests sent `jp-JA`, so the model was fed a category it had never learned. Instead of trying to make two pipelines agree, they log the exact feature values the model consumed at prediction time, and the next model trains on those logs.

**One pipeline for both.** Streaming vendors such as Confluent argue for computing features once, in a single streaming pipeline, instead of keeping a batch path for training and a separate real-time path for serving.

**All three keep one definition of each feature; they differ in where that definition lives.**

## Monitoring: check that both sides still agree

The strongest check is a parity test. For a sample of live predictions, recompute the features later from the settled data, the way the training pipeline would, and compare them to what the model actually received. If `arrivals_last_4h` was 22 live and 31 the next morning, you have found the gap, and you know its size.

Alongside that, watch for these signals:

- **Distribution shift per feature.** Each live feature looks different from its training data.
- **Freshness per source.** How old the newest record from each feed is.
- **Missing and zero rates.** More empty or zero values than usual.
- **Values the model has never seen.** New categories or codes that weren't in training.
- **Step changes.** A sudden jump on one date, usually from a source change.
- **Errors that track load.** The model is most wrong on the busiest days.

## Conclusion

I had a lot of fun learning this concept and applying it to a real-world problem. Thank you for taking the time to read this post, and I hope you got something out of it.
