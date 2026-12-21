[← Profile](README.en.md)　·　[Português](PORTFOLIO.md)　·　**English**

# DataCore · Engineering and software

These seven examples illustrate how I approach engineering and healthcare problems. They use fictional data and conceptual workflows. They contain no patient records, actual construction data or client information.

## Clinical DataCore

**How can we tell a missing sample from a reading of zero?**

For a bench test, I simulate eight seconds of ECG at 250 samples per second. I remove one full second between seconds 3 and 4 and keep the original timestamps for the remaining samples.

![Illustrative synthetic ECG with a gap between seconds 3 and 4. Coverage is 87.5%.](assets/ecg-en.png)

| Measurement | Calculation | Result |
| --- | --- | --- |
| Expected samples | 8 × 250 | 2,000 |
| Available samples | 2,000 − 250 | 1,750 |
| Coverage | 1,750 ÷ 2,000 × 100 | **87.5%** |

If the device transmits 250 zeros, the samples are present and coverage reaches 100%. That is why I check sustained zeros separately. The chart illustrates a simulated transmission gap. This bench test does not assess a person's health and has no diagnostic purpose.

## ObraDataCore

**Where did the paintable area come from?**

A 5.00 m by 3.00 m wall measures 15.00 m². Subtracting a 0.90 m by 2.10 m door leaves **13.11 m²** on one side. At a fictional rate of BRL 30.00 per m², the total is **BRL 393.30**. Keeping dimensions, deductions and unit prices separate lets the estimator review each input.

## DataCore Care

**How can we compare appointment times without promising an unavailable slot?**

Two facilities offer the same examination. One updated its schedule at 8 a.m. and the other at 11 a.m. The comparison shows the facility, the slot and when the information was last updated. The system checks availability again before confirming the booking.

## DataCore Quality

**How do we know whether maintenance is documented?**

A work order says the technician finished the job. The test report is still pending. Separate entries for the work, the report and the review help the team find the missing document before closing the order.

## DataCore DCOS

**How can we prevent a retry from creating a duplicate work order?**

The app sends a request with an identifier. If the connection drops before a response arrives, the app reuses that identifier. The API checks for an existing order and returns the same record.

```mermaid
flowchart TD
  A[App sends request] --> B{Has the API recorded this identifier?}
  B -->|Yes| C[Look up the existing order]
  B -->|No| D[Create order with a unique identifier]
  C --> E[Return the order number]
  D --> E
```

A uniqueness constraint in storage protects against simultaneous requests. This is one of the patterns I use when discussing system integrations.

## Vivat Energy

**Did the voltage drop last the entire time?**

A meter reports 220 V, then 195 V, then 220 V two minutes later. Without readings in between, the duration of the drop remains unknown. Marking the gap on the chart distinguishes a recorded event from missing telemetry.

## DataCore Labs

**How can a digital twin help investigate a change in voltage?**

Consider a simulated electrical installation. A meter reports 218 V while the digital twin estimates 222 V for the same load and instant. The 4 V difference gives us a starting point. I check the timestamps, the sensor calibration and the load represented in the model before investigating a possible fault.

I keep the measurement, the estimate and the model assumptions separate so the comparison can be repeated.

---

[Back to Edilton Costa’s profile](README.en.md)　·　[Ler em português](PORTFOLIO.md)
