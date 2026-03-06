## 1. Get Current Questions Configuration

**Endpoint:** `GET /v1/pf/precheck/questions`

**Headers:**
```
Authorization: Bearer {token}
Content-Type: application/json
```

**Success Response (200):**
```json
{
  "status": "success",
  "data": {
    "version": 1,
    "updated_at": "2024-01-15 10:00:00",
    "updated_by": {
      "id": 1,
      "name": "Admin User"
    },
    "questions": [
      {
        "id": "can_pickup",
        "type": "radio",
        "label": "Apakah Anda bisa pickup?",
        "label_en": "Can you pickup?",
        "required": true,
        "options": [
          {
            "value": "yes",
            "label": "Ya, bisa pickup",
            "triggers": ["eta_question"]
          },
          {
            "value": "no",
            "label": "Tidak bisa pickup",
            "triggers": ["reason_question"]
          }
        ]
      }
    ]
  }
}
```

---

## 2. Update Questions Configuration

**Endpoint:** `PUT /v1/pf/precheck/questions`

**Headers:**
```
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "questions": [
    {
      "id": "can_pickup",
      "type": "radio",
      "label": "Apakah Anda bisa pickup?",
      "label_en": "Can you pickup?",
      "required": true,
      "options": [
        {
          "value": "yes",
          "label": "Ya, bisa pickup",
          "triggers": ["eta_question"]
        },
        {
          "value": "no",
          "label": "Tidak bisa pickup",
          "triggers": ["reason_question"]
        }
      ]
    }
  ],
  "publish": true
}
```

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Questions updated successfully",
  "data": {
    "version": 2,
    "updated_at": "2024-01-15 11:00:00"
  }
}
```

---

## 3. Get Question Version History

**Endpoint:** `GET /v1/pf/precheck/questions/history`

**Headers:**
```
Authorization: Bearer {token}
```

**Success Response (200):**
```json
{
  "status": "success",
  "data": {
    "versions": [
      {
        "version": 2,
        "updated_at": "2024-01-15 11:00:00",
        "updated_by": "Admin User",
        "changes_summary": "Added new question for driver location"
      },
      {
        "version": 1,
        "updated_at": "2024-01-15 10:00:00",
        "updated_by": "System",
        "changes_summary": "Initial configuration"
      }
    ]
  }
}
```

---

## 4. Rollback to Previous Version

**Endpoint:** `POST /v1/pf/precheck/questions/rollback`

**Request Body:**
```json
{
  "version": 1
}
```

**Success Response (200):**
```json
{
  "status": "success",
  "message": "Rolled back to version 1",
  "data": {
    "version": 3,
    "note": "Version 3 is a copy of version 1"
  }
}
```