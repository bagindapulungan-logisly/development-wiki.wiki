
# Driver Precheck Notification

This document describes the Driver Precheck feature end-to-end: purpose, flow, template rules, API contracts, and testing notes.

---

## Overview

Driver Precheck is a scheduled prompt sent to the driver before pickup to confirm readiness and collect quick responses. It is designed to:

- Confirm the driver recognizes the order.
- Capture readiness/constraints early (e.g., ETA and readiness).
- Provide a structured, auditable response history.

The system creates a precheck summary per eligible order and serves active precheck data to the driver app. The driver app submits answers back to the API, which updates the summary status.

---

## Eligibility Rules (Order Selection)

An order becomes eligible for precheck when:

- Status is Pickup Scheduled.
- Pickup datetime exists and is within the configured window from the job (default: now + 4h to now + 24h).
- Driver (main driver) is assigned and has a valid phone.

Eligible orders are processed by the console job to create precheck records.

---

## Data Model Summary

- **DriverPrecheckSummary**: single summary per order, stores status, responded_at, reminder info, and last context id.
- **DriverPrecheckContext**: per notification/interaction context (channel + payload). Supports app and WhatsApp flows.
- **DriverPrecheckAnswer**: normalized answers submitted by driver.
- **PrecheckTemplate**: template metadata (title, code, active flag).
- **PrecheckQuestion**: ordered questions for a template.

---

## Notification Flow

1. **Create phase**
	- The console job `driver-precheck-app/create` scans eligible orders.
	- For each eligible order, it creates/updates the precheck summary and context.
	- A notification payload is prepared and stored in context (channel + raw payload).
	- The driver app receives a push notification and then calls the active precheck API.

2. **Reminder phase**
	- `driver-precheck-app/reminder` re-sends a notification for pending prechecks.
	- Reminder sets status to `no_response` and increments reminder count.
	- Reminders stop once the driver submits answers and status becomes confirmed.

3. **Escalation phase**
	- `driver-precheck-app/escalate` marks unanswered items as `potential_late`.
	- A monitoring note is added to the order when escalation happens.

4. **Driver response**
	- Driver submits answers via `/driver/v2/precheck/{id}/submit`.
	- Summary status updates to `confirmed`, and further reminders/escalations are halted.

---

## Notification Payload (FCM)

The backend queues a driver notification with both **notification** and **data** payloads. Android should read the **data** fields (not only display fields).

**Common fields:**

- `title`: notification title
- `body`: notification body
- `type`: `PRECHECK`
- `notification_type`: one of:
	- `PRECHECK_INITIAL`
	- `PRECHECK_REMINDER`
	- `PRECHECK_POTENTIAL_LATE`
- `precheck_id`: string (context id)
- `order_id`: string

**Example data payload:**

```
{
	"data": {
		"title": "Precheck Driver",
		"body": "Mohon konfirmasi kesiapan sebelum berangkat.",
		"type": "PRECHECK",
		"notification_type": "PRECHECK_INITIAL",
		"precheck_id": "12345",
		"order_id": "262806",
		"time_limit": "600"
	}
}
```

Android should route the user to the Precheck screen and then call `/driver/v2/precheck/active` to fetch the latest active precheck.

---

## Template Selection Rules

The system always uses the **latest template with status active**.

**Why only active templates?**

- Ensures a single source of truth for the driver app.
- Avoids ambiguity when multiple templates exist.
- Makes rollout deterministic: the latest active template is treated as the current live form.
- Inactive templates remain stored for audit/history without affecting current behavior.

If multiple templates are marked active, the system uses the newest by `updated_at`, then `id`.

---

## Question Placeholders

Questions support placeholders that are rendered when sent to the driver app:

- `{{order_number}}`
- `{{pickup_datetime}}`
- `{{truck_number}}`
- `{{driver_phone}}`
- `{{loading_location}}`

Example:
"Sudah tau ada order {{order_number}}?"

---

## API Contracts (Driver App v2)

All endpoints require:

- `Authorization: Bearer {token}`
- `Content-Type: application/json`

### 1) Get Active Precheck

**GET** `/driver/v2/precheck/active`

**Response (200):**
```
{
	"status": 200,
	"message": "success",
	"data": {
		"precheck_id": 1,
		"status": "pending",
		"order": {
			"order_id": 262806,
			"order_number": "PGH241959",
			"pickup_datetime": "2026-02-05 14:30:00",
			"loading_location": "Gudang Cakung"
		},
		"template": {
			"id": 1,
			"code": "precheck-1",
			"title": "Uji coba precheck 1"
		},
		"questions": [
			{
				"id": 1,
				"question_text": "Sudah tau ada order PGH241959 ?",
				"input_type": "boolean",
				"options": [],
				"is_required": 1,
				"order_index": 1
			},
			{
				"id": 2,
				"question_text": "Estimasi tiba kapan?",
				"input_type": "datetime",
				"options": {
					"datetime_mode": "quick",
					"quick_options": [0, 30, 60, 120]
				},
				"datetime_mode": "quick",
				"quick_options": [0, 30, 60, 120],
				"min_datetime": "2026-02-09 14:30:00",
				"max_datetime": "2026-02-10 10:30:00",
				"allowed_days": ["today", "tomorrow"],
				"allowed_dates": ["2026-02-09", "2026-02-10"],
				"is_required": 1,
				"order_index": 2
			},
			{
				"id": 3,
				"question_text": "Alasan keterlambatan",
				"input_type": "text",
				"options": {
					"show_when": "late"
				},
				"show_when": "late",
				"is_required": 1,
				"order_index": 3
			}
		],
		"summary": {
			"eta": null,
			"truck_number": "B 2233 VBD",
			"is_ready": 0,
			"responded_at": null
		}
	}
}
```

**Datetime question notes:**

- `datetime_mode`: `quick` shows “today/tomorrow + time”, `picker` opens free calendar/time picker.
- `quick_options`: optional minute shortcuts (legacy).
- `allowed_days`: list of allowed day choices (`today`, `tomorrow`).
- `allowed_dates`: list of allowed date strings (YYYY-MM-DD).
- `min_datetime` / `max_datetime`: derived from allowed day range, with `max_datetime` capped at pickup time.

**Late reason rule (client-side):**

- If the selected datetime is **after pickup time**, the driver app should show the late-reason question.
- Questions with `show_when = "late"` are intended to be shown only when late and treated as required by the client.

**Response (204):**
```
{
	"status": 204,
	"message": "Tidak ada precheck aktif",
	"data": null
}
```

### 2) Submit Precheck Answers

**POST** `/driver/v2/precheck/{id}/submit`

Body:
```
{
	"answers": [
		{ "question_id": 1, "value": true }
	]
}
```

**Response (200):**
```
{
	"status": 200,
	"message": "success",
	"data": {
		"precheck_id": 1,
		"order_id": 262806,
		"status": "confirmed",
		"responded_at": "2026-02-05 13:05:01"
	}
}
```

**Errors:**
- 104: answers missing
- 401: bearer token invalid

---

## Internal Summary Endpoint (WhatsApp Module)

**GET** `/whatsapp/precheck/summary?order_id={id}`

Optional: `order_detail_id` can be provided instead of `order_id`.

Returns the latest summary data from `driver_precheck_summary` (or generates a summary if missing). Intended for internal or QA usage.

---

## Console Jobs

Create and maintain precheck records via console:

- `php yii driver-precheck-app/create`
- `php yii driver-precheck-app/reminder`
- `php yii driver-precheck-app/escalate`

Default parameters and behavior:

- `create` uses `--window-start-hours=24 --window-end-hours=4` and selects pickup times between now + 4h and now + 24h.
- `reminder` uses `--hours-before-pickup=2 --min-interval-minutes=30` and only sends within $[pickup - 2h, pickup - 1h)$.
- `escalate` uses `--window-end-hours=1` and marks as potential late when $scheduled\_loading\_time \le now + 1h$.

Suggested schedule:

- `create` runs frequently (e.g., every 10 minutes)
- `reminder` runs on a longer interval (e.g., every 30–60 minutes)
- `escalate` runs hourly

---

## Status Flow

1. **pending**: created and waiting for driver response
2. **no_response**: reminder sent, still no driver response
3. **potential_late**: escalated when still no response near pickup time
4. **confirmed**: driver submitted answers (driver app or WhatsApp)

Once confirmed, reminder/escalation will stop for that order.

---

## Testing Checklist

1. Ensure order is in Pickup Scheduled status with pickup time within the window.
2. Ensure driver is assigned and has a phone number.
3. Run `php yii driver-precheck-app/create`.
4. Call `/driver/v2/precheck/active` with Bearer token.
5. Submit answers with `/driver/v2/precheck/{id}/submit`.
6. Verify summary status using the internal endpoint or DB.

---

## Deprecation Notes

Legacy driver endpoints under `/driver/precheck/*` are deprecated and return 410. Use v2 endpoints instead.

