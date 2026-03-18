# ClockedPay Waitlist API Documentation

**Base URL:** `https://clockedpayerdep-production.up.railway.app/`

---

## Endpoints

### 1. Join Waitlist

**`POST /api/signup`**

Register a new user on the waitlist.

**Request Body (JSON):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | User's email address |
| `wallet` | string | Yes | User's wallet address |
| `role` | string | Yes | User's role (e.g. `"freelancer"`, `"employer"`) |
| `referredBy` | string | No | Referral code of the person who referred them |

**Example Request:**

```json
POST /api/signup
Content-Type: application/json

{
  "email": "user@example.com",
  "wallet": "0x1234567890abcdef1234567890abcdef12345678",
  "role": "freelancer",
  "referredBy": "ABCD1234"
}
```

**Success Response (201):**

```json
{
  "success": true,
  "referralCode": "XYZW5678",
  "message": "Successfully joined the waitlist!"
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| `400` | Missing required fields or invalid email |
| `409` | Email or wallet already registered |
| `429` | Rate limited (max 5 signups per 5 seconds per IP) |
| `500` | Server error |

```json
{
  "success": false,
  "error": "This email is already registered"
}
```

**Notes:**
- Each email and wallet address can only be used once
- If `referredBy` is provided and valid, the referrer earns **+10 points**
- Rate limited to 5 requests per 5 seconds

---

### 2. Get User Stats

**`GET /api/stats/:identifier`**

Lookup a user by **referral code**, **email**, or **wallet address**.

**URL Parameter:**

| Param | Description |
|-------|-------------|
| `identifier` | A referral code, email address, or wallet address |

**Example Requests:**

```
GET /api/stats/ABCD1234
GET /api/stats/user@example.com
GET /api/stats/0x1234567890abcdef1234567890abcdef12345678
```

**Success Response (200):**

```json
{
  "success": true,
  "email": "user@example.com",
  "wallet": "0x1234567890abcdef1234567890abcdef12345678",
  "role": "freelancer",
  "referralCode": "ABCD1234",
  "referredBy": null,
  "referralCount": 3,
  "points": 30,
  "joinedAt": "2026-03-18T12:00:00.000Z",
  "referrals": [
    {
      "email": "friend3@example.com",
      "role": "employer",
      "created_at": "2026-03-18T15:00:00.000Z"
    },
    {
      "email": "friend2@example.com",
      "role": "freelancer",
      "created_at": "2026-03-18T14:00:00.000Z"
    },
    {
      "email": "friend1@example.com",
      "role": "freelancer",
      "created_at": "2026-03-18T13:00:00.000Z"
    }
  ]
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| `404` | User not found |
| `500` | Server error |

**Notes:**
- Points = `referralCount × 10`
- `referrals` array lists everyone who signed up using this user's referral code
- Sorted by most recent first

---

### 3. Leaderboard

**`GET /api/leaderboard`**

Returns the top 50 users ranked by points (highest first).

**Example Request:**

```
GET /api/leaderboard
```

**Success Response (200):**

```json
{
  "leaderboard": [
    {
      "email": "topuser@example.com",
      "wallet_address": "0xabc...",
      "role": "freelancer",
      "referral_code": "TOPREF01",
      "referral_count": 12,
      "points": 120,
      "created_at": "2026-03-15T10:00:00.000Z"
    }
  ]
}
```

**Notes:**
- Ranked by points descending, then earliest signup first (for ties)
- Returns max 50 entries

---

## Error Format

All errors follow the same shape:

```json
{
  "success": false,
  "error": "Description of what went wrong"
}
```

## Rate Limits

| Endpoint | Limit |
|----------|-------|
| `POST /api/signup` | 5 requests per 5 seconds (per IP) |
| All other endpoints | No limit |
