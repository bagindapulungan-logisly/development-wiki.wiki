# WhatsApp Shipper Chat Monitor

## Overview
The WhatsApp Shipper Chat Monitor is an automated feature that listens to a specific WhatsApp group and responds to truck status inquiries. It detects truck numbers, classifies intent (PROBLEM vs UPDATE), and posts a summary plus photos to a configured receiver group.

## Features
- **Automatic Truck Number Detection**: Detects Indonesian license plate numbers (nopol) in various formats
- **Multi-Truck Support**: Can handle multiple truck numbers in a single message
- **Intent-Based Responses**: Uses keyword scoring to decide PROBLEM (all updates) or UPDATE (latest only)
- **Photo + Status Fallback**: Uses shipment photos when available, otherwise falls back to order status updates
- **Staff Detection**: Ignores messages from internal staff/admin users
- **Group Routing**: Reads from a sender group and replies to a receiver group

## How It Works

### 1. Message Detection
The system monitors incoming WhatsApp messages from a configured sender group and extracts truck numbers using pattern recognition with province code validation. Messages starting with `/` are ignored.

**Supported Formats:**
- Standard: `B 9394 BCC`, `BK 1234 AB`, `H 5678 CD`
- Without spaces: `B9394BCC`, `BK1234AB`
- With separators: `B-1234-CD`, `B.5678.AB`, `B/1234/CD`
- Multiple trucks: `Cek B 1234 CD, BK 5678 AB dan B9999XY`
- Mixed formats: `B-1234-CD BK.5678.EF H9999GH`

**Province Code Validation:**
The system validates against Indonesian province codes including:
- Single-letter: `A`, `B`, `D`, `E`, `F`, `G`, `H`, `K`, `L`, `M`, `N`, `P`, `R`, `S`, `T`, `W`, `Z`
- Two-letter: `AB`, `AD`, `AE`, `AG`, `BK`, `BP`, `BH`, `BA`, `BB`, `BD`, `BE`, `BG`, `BL`, `BM`, `BN`

**Smart Normalization:**
- Converts text to uppercase
- Replaces separators (`-`, `.`, `/`, `_`, `,`) with spaces
- Cleans up multiple spaces
- Deduplicates results automatically
- Outputs normalized truck numbers without spaces (example: `B1234CD`)

### 2. Active Order Lookup
The system searches for active orders matching the truck number by:
- Normalizing the truck number (removing spaces)
- Creating spaced versions for database matching (example: `B 1234 CD`)
- Excluding completed and cancelled orders
- Returning the most recent active order

### 3. Shipment Update Collection
The system collects shipment updates based on detected intent:

- **PROBLEM**: returns ALL shipment photos in chronological order. Order status updates (statuses 9, 10, 11, 12, 14) are only used when there are no photos.
- **UPDATE**: returns only the latest photo from each source (driver_app, whatsapp_group, generated). If there are no photos, it falls back to the latest order status update.

### 4. Response Format
The bot sends a formatted message containing:

**Header Information:**
```
*UPDATE PENGIRIMAN*

No. DO: NEK2541261
Nopol: B 1234 TM
Muat: Kota Jakarta Utara
Bongkar: Kabupaten Sumbawa
Tanggal Muat: 09 Des 2025
🟢 *Mode: Quick Status (Latest Only)*

━━━━━━━━━━━━━━━━━━
```

Mode line depends on intent:
```
🟢 *Mode: Quick Status (Latest Only)*
```
```
🔴 *Mode: Comprehensive (All Updates)*
```

**Update History:**
```
*RIWAYAT UPDATE:*

📸 *1. Di Lokasi Muat*
   ⏰ 22 Des 2025, 17:53 WIB
   📝 Jl. Raya Industri No. 123, Jakarta Utara

✅ *2. Dalam Perjalanan*
   ⏰ 23 Des 2025, 08:15 WIB
```

**Emojis:**
- 📸 = Update with photo/image
- ✅ = Text-only update (no image)

### 5. Image Delivery
After sending the summary, the bot sends images with captions and timestamps:

- Sends the first 4 images immediately with a short delay between each send.
- Queues remaining images in batches (4 per batch) using background jobs.
- Posts a short notification when background sending starts.

## Technical Implementation

### Webhook Endpoint
```
POST /v2/whats-app/mqbdxopifiuaomqufnoe
```
Receives AWS SNS notifications containing WhatsApp message data. The handler checks the `x-amz-sns-message-type` header and processes `Notification` messages.

### Main Functions

#### `handleShipperChatMonitor($message)`
Main orchestrator function that:
1. Validates the message sender (skips staff)
2. Extracts truck numbers from message body
3. Detects intent and logs intent analytics
4. Processes each truck number independently
5. Logs the activity

#### `extractTruckNumbers($body)`
Extracts all truck numbers using a sophisticated 3-step approach:

**Step 1: Text Normalization**
```php
// Convert to uppercase
$body = strtoupper($body);
// Replace separators with spaces
$body = preg_replace('/[-\.\/_,]/', ' ', $body);
// Clean up multiple spaces
$body = preg_replace('/\s+/', ' ', $body);
```

**Step 2: Pattern Matching**
```php
// Match: 1-2 letters + 1-5 digits + 0-3 letters (optional)
$pattern = '/\b([A-Z]{1,2})\s*(\d{1,5})\s*([A-Z]{0,3})\b/';
```

**Step 3: Province Prefix Whitelist**
```php
$validPrefixes = [
    'A','AB','AD','AE','AG',
    'B','BK','BP','BH','BA','BB','BD','BE','BG','BL','BM','BN','BP',
    'D','E','F','G','H','K','L','M','N','P','R','S','T','W','Z'
];
```

This approach:
- Handles variations: `B-1234-CD`, `B.1234.CD`, `B/1234/CD`, `B_1234_CD`
- Tolerates typos: 1-5 digit numbers instead of strict 4 digits
- Validates against known Indonesian province codes
- Automatically deduplicates results
- Returns normalized values without spaces (example: `B1234CD`)

#### `findActiveOrderByTruck($truckNumber)`
Searches for active orders by:
- Normalizing truck number format
- Querying `order_assigned` with fleet joins
- Excluding done/cancelled orders

#### `collectShipmentUpdates($orderId, $intentName)`
Collects shipment photos and order status updates based on intent:
```php
// PROBLEM: all photos (order status updates only if no photos exist)

// UPDATE: latest photo from driver_app
$driverAppPhoto = ShipmentPhotos::find()
    ->where(['order_id' => $orderId, 'source' => 'driver_app'])
    ->orderBy(['created_at' => SORT_DESC])
    ->limit(1)
    ->one();

// Last update from WAG
$wagPhoto = ShipmentPhotos::find()
    ->where(['order_id' => $orderId, 'source' => 'whatsapp_group'])
    ->orderBy(['created_at' => SORT_DESC])
    ->limit(1)
    ->one();

// Latest generated update
$generatedPhotos = ShipmentPhotos::find()
    ->where(['order_id' => $orderId, 'source' => 'generated'])
    ->orderBy(['created_at' => SORT_DESC])
    ->limit(1)
    ->all();
```

#### `sendShipmentUpdateSummary($chatId, $orderAssigned, $updates)`
Formats and sends the update summary message with emojis and structured information.

#### `sendMessageViaGateway($chatId, $message)` / `sendImageViaGateway($chatId, $imageUrl, $caption)`
Sends messages directly via WhatsAppBot. Images are sent directly for the first batch, then queued in the background for the rest.

### S3 Image Handling
Images are stored in AWS S3 and accessed via the storage helper:

- If `shipment_photos.url` is present, it is used directly.
- If only `shipment_photos.path` is present, the path is normalized (strip `s3://logisly/*` and env prefixes) and `Yii::$app->storage->getImageSource()` is used to generate a URL.
- If a presigned URL is detected and expired, it is refreshed before sending.

### Database Tables

#### `order_assigned`
- Links orders to transporters and fleets

#### `order_detail`
- Contains pickup/dropoff details
- Links to fleet information

#### `fleet`
- Contains truck_number (often with spaces: `B 9394 BCC`)
- Links to driver information

#### `shipment_photos`
Stores shipment update photos and metadata:
- `order_id`: Foreign key to order
- `url`: Direct URL to image (if available)
- `path`: S3 path to image
- `source`: `driver_app`, `whatsapp_group`, `generated`, or `other`
- `caption`: Short description
- `notes`: Additional details
- `metadata`: JSON with location/time data
- `created_at`: Timestamp for filtering

#### `order_status`
Stores status updates (used when there are no shipment photos available).

#### `chat_intent_logs`
Stores intent detection results (message, scores, detected intent, sender, chatId).

#### `logs`
Activity logs are written through the logger component with `[SHIPPER_CHAT_MONITOR]` prefix.

## Configuration

### Logger Setup
In `common/config/main-local.php`:
```php
'logger' => [
    'class' => '\common\components\MyLog',
],
```

### WhatsApp Bot
Uses `WhatsAppBot` component with Ultramsg API:
- `sendMessageDirect()`: Synchronous message sending
- `sendImageDirect()`: Synchronous image sending with caption

### Group Routing
Configured via `Yii::$app->config`:
- `shopee_monitor_group_id_sender`: source group where messages are read
- `shopee_monitor_group_id_receiver`: target group where responses are posted

## Usage Examples

### Single Truck Query
**User message:**
```
Update B 9394 BCC
```

**Bot response:**
- Finds active order for truck B 9394 BCC
- Sends summary with DO number, route, date
- Sends update history with photos
- Sends individual images with captions

### Multiple Truck Query
**User message:**
```
tolong update B 1234 CD, BK 5678 AB dan H-9999-XY
```

**Bot response:**
- Processes each truck number independently
- Sends 3 separate update summaries (one per truck)
- Each summary includes its own photos and history

### Keyword Variations
All these formats work due to smart normalization:
```
B 1234 CD
B-1234-CD
B.1234.CD
B/1234/CD
B_1234_CD
b 1234 cd (converted to uppercase)
BK 9999 XY
H 5555 EF
cek B 1234 TM, BK 5678 AB
update H-5555-EF
```

## Logging

All activity is logged with the prefix `[SHIPPER_CHAT_MONITOR]`:

```php
\Yii::$app->logger->information(\common\models\Logs::STATUS_INFO, 
    "[SHIPPER_CHAT_MONITOR] Found truck numbers: {trucks}", 
    ['trucks' => implode(', ', $truckNumbers)]
);
```

**Log Categories:**
- Truck number extraction
- Order lookup results
- Intent detection scores
- Message sending status
- Image delivery status
- Error handling

**Note:** Emojis are stripped from log messages using `MyFormatter::removeEmoji()` to prevent MySQL encoding errors.

## Error Handling

### No Active Order Found
If no active order exists for the truck number, the system logs it and notifies the receiver group with the list of missing trucks:
```
[SHIPPER_CHAT_MONITOR] No active order found for truck B 1234 CD
```

### S3 URL Generation Failure
If image URL generation fails, the error is logged but processing continues:
```
[SHIPPER_CHAT_MONITOR] Failed to generate S3 URL: {error}
```

### Staff Message Detection
Messages from staff are automatically skipped:
```
[SHIPPER_CHAT_MONITOR] Skipping staff message from {author}
```

## Best Practices

1. **Multi-Truck Messages**: The system handles multiple truck numbers efficiently by processing each independently
2. **Photo Filtering**: UPDATE mode sends the latest updates only; PROBLEM mode sends full history
3. **Emoji Handling**: Emojis are removed from database logs but preserved in WhatsApp messages
4. **Direct Sending**: Text is sent immediately; image batches after the first few are queued
5. **Error Resilience**: Continues processing even if individual images fail to load

## Maintenance

### Adjusting Update Scope
To adjust the update scope, modify the `collectShipmentUpdates()` function:
```php
// Example: return more than the latest generated update
$generatedPhotos = ShipmentPhotos::find()
    ->where(['order_id' => $orderId, 'source' => 'generated'])
    ->orderBy(['created_at' => SORT_DESC])
    ->limit(3)
    ->all();
```

### Adding New Patterns
To support additional province codes, add them to the whitelist in `extractTruckNumbers()`:
```php
$validPrefixes = [
    // ... existing codes ...
    'XX', // Add new province code here
];
```

To adjust digit tolerance, modify the regex pattern:
```php
// Change from 1-5 digits to 1-6 digits
$pattern = '/\b([A-Z]{1,2})\s*(\d{1,6})\s*([A-Z]{0,3})\b/';
```

## Related Files

- `api/modules/v2/controllers/WhatsAppController.php` - Main implementation
- `common/models/ShipmentPhotos.php` - Photo model
- `common/components/WhatsAppBot.php` - WhatsApp API wrapper
- `common/components/MyLog.php` - Logging component
- `common/config/main-local.php` - Logger configuration

## See Also

- [API Documentation Hub](API-Documentation-Hub.md)
- [Development Guideline](Development-Guideline-v0.1.3.md)
- [Coding Standards](Coding-Standards.md)
