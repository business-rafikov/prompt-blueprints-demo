# Time series

Many measured values with a time: sensors, prices, usage, technical metrics. Observation of the own system: `deployment/monitoring`.

## General rules

### Choice

- **Up to some hundred million rows** a normal table in the main database, divided by time, is usually sufficient.
- For technical metrics use the monitoring system, not the database of the product.
- A special database only after a measurement with the expected rows per second, period of keeping and typical queries.

### Data

- Three kinds of columns: **time**, **labels** (device, place, kind: few different values) and **values** with their unit in the name or description.
- **Number of series** is the most frequent cause of failure (*cardinality*): it is the product of all label values. **NEVER** use user, session, request, address or free text as a label. State a limit and an alarm.
- Time in UTC with a stated precision. **Two times** where they can differ: measured and received.
- Values arrive late, twice and in the wrong order. A unique key (series and time) makes repeated sending harmless. State how late data is still accepted.
- **Missing is not zero.** Gaps are stored as gaps and shown as such. Filling them is a decision of the evaluation, not of the storage.
- Amounts of money and invoices are not calculated from rounded or summarized values (`data/transactions`).

### Life of the data

- Raw data has a short period, summaries (minute, hour, day) a longer one, stated in the project file. Old data is deleted by dropping whole time ranges, never row by row.
- Summaries store count, sum, smallest and largest value, because an average of averages is wrong. For percentiles, store a distribution (histogram, sketch).
- Late data must correct finished summaries too, or it is stated that it does not.
- Summaries by day need the time zone of the evaluation, and the days of 23 and 25 hours are tested.

### Writing and reading

- Write in groups, with a buffer that survives a failure of the database, and with a limit for the buffer.
- Every query has a time range and a highest number of points; the server chooses the fitting level of summary for the display.
- Data of a person's devices (energy, movement, health) is personal: `security/data-protection`.

## PostgreSQL, TimescaleDB

- **PostgreSQL alone:** partitions by time (`PARTITION BY RANGE`), created in advance by a job, with an alarm if one is missing. `BRIN` index on time if rows arrive in order.
- **TimescaleDB:** the core is Apache-2.0. Compression, continuous summaries and automatic deletion are under the **Timescale Licence**: it forbids competing database services, and many clouds do not provide these functions. Use only the Apache part, or ask the user for an exception (`business/legal`, *Licenses*).
- Choose the size of a time section (*chunk*) so that the active one with its indexes fits into memory.

## Prometheus and compatible

- For technical metrics only. Use, names, alarms and protection: `deployment/monitoring`, *Prometheus*.
- Local storage is not made for long periods: a second system such as Thanos or VictoriaMetrics (both Apache-2.0), with coarser values for older data.

## InfluxDB

- **The generations differ completely:** version 1 (InfluxQL), 2 (Flux), 3 (SQL and InfluxQL, new storage). Do not mix examples. Flux is not developed further: not for new code.
- Version 3 *Core* (MIT or Apache-2.0) is made for recent data; long periods and high availability belong to the paid edition. Check this before choosing it.
- Tags for searching, fields for values. In version 3 many different tag values are less harmful, in 1 and 2 dangerous.

## ClickHouse

`data/analytical`: good for very large amounts with evaluations over many series.
