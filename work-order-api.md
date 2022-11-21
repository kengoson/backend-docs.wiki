# Work Order Api

## route /workorder/event/list
Lists all events in chronological order

Returns a of mixed format documents

##### Sample output
```json
{
  "events": [
    {
      "type": "quotation",
      "quote": 777,
      "time_estimate": 1945,
     ...
      "vendor_org": {
        "id": 1,
        "updated_at": "2022-11-17T08:44:07.535996+00:00",
        "created_at": "2022-11-17T08:44:07.520746+00:00",
        "personal_org_user_id": 1
      }
    }
    ...
  ],
  "workorder": {
    "id": 6,
    "selected_quotation_id": null,
    "data": {},
    "updated_at": "2022-11-21T06:37:46.527750+00:00",
    "unit_id": 3,
    ...
    "participants": {
      "tenant": {
        "id": 1,
        "data": {},
        ...
        "refreshed_at": null
      },
      "property_mgr": {
        "id": 1,
        "data": {},
        ...
        "refreshed_at": null
      }
    }
  }
}
```

# Adding a quotation
Entered by vendors to indicate the cost and duration required to complete the work.
A quotation cannot be altered, though a new one can be submitted. Each new entry will be assigned a unique id (scoped to within the work order is sufficient).

proposed route /workorder/event/create_quotation

##### Expected input format
```json
{
    "vendor_org_id": 1028,         // organization ID of the vendor
    "quote": "2000.00",         // amount in USD
    "time_estimate": "48"       // estimated required duration to complete work
}
```

##### Expected output format
When outputted by /workorder/event/list:
```json
{
  "id": "abc",                    // a server assigned id that uniquely identifies this quotation, used for vendor/quotation selection
  "vendor_org": {vendor org data}
  "type": "quotation",
  "quote": "1850.00",             // amount in USD
  "time_estimate": "36",          // estimated required duration to complete work
  "created_at": timestamp
}
```

---

# Vendor/quotation selection

Indicates which quotation & vendor is chosen to actually proceed with the work.

Choosing a quotation implicitly selects a vendor.

Only accepted from property manager or owner/landlord

proposed route /workorder/event/make_selection

##### Expected input
```json
{
    "selected_quotation": "abc" // corresponds to a server assigned quotation id
}
```

##### Expected output format
```json
{
  "type": "quote_selection",
  "approved_by": user_id,
  "selected_quotation": "abc",
  "created_at": timestamp
}
```

---

# Scheduling
Indicates when task is scheduled to begin and/or when the tenant should be present for the work to proceed.

Only accepted from chosen vendor or tenant

proposed route /workorder/event/set_appointment_time

##### Expected input
```json
{
    "scheduled_time": timestamp
}
```

##### Expected output
```json
{
  "type":"scheduled_time",
  "entered_by": user_id,
  "scheduled_time": timestamp,
  "created_at": timestamp
}
```

---

# Rescheduling

Indicates that work could not start on schedule and another time must be agreed upon.

Can only be done by chosen vendor or tenant

proposed route /workorder/event/reschedule

##### Expected input
```json
{
    "reason": "Nobody was on-premise to unlock the doors"

    // No stated scheduled time here, presumably, the vendor and the tenant need
    // additional discussion for a time to be scheduled
}
```

##### Expected output
```json
{
  "type": "reschedule",
  "entered_by": user_id,
  "reason": "Nobody was on-premise to unlock the doors",
  "created_at": timestamp
}
```

---

# Work completion report
 Can only be entered by chosen vendor

proposed route /workorder/event/submit_completion_report

##### Expected input
```json
{
    "summary": "some text description here",
}
```

##### Expected output
```json
{
  "type": "completion_report",
  "summary": "some text description here",
  "files": {attached files reported by file api}
}
```

# List of event types

|event type slug|related routes|description|
| :------------: | :------------: | :------------: |
|quotation|/workorder/event/create_quotation|A quotation event|
|quote_selection|/workorder/event/make_selection|A quote selection event|
|scheduled_time|/workorder/event/set_appointment_time|A time scheduling event|
|reschedule|/workorder/event/reschedule|A time rescheduling event|
