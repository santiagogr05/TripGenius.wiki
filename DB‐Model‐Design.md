# Trip Genius - Database Model Design

## Overview
This document outlines the database schema for Trip Genius, a travel planning application. The design follows best practices including soft deletes, audit trails, normalization, and scalability considerations.

---

## Design Principles

### 1. **Soft Deletes**
- All major entities include `deleted_at` timestamp (NULL = active)
- Enables data recovery and audit trails
- Queries should filter `WHERE deleted_at IS NULL` by default

### 2. **Audit Trails**
- `created_at`: Timestamp when record was created
- `updated_at`: Timestamp of last modification
- `created_by`: User who created the record (where applicable)
- `updated_by`: User who last modified the record (where applicable)

### 3. **UUID Primary Keys**
- Using UUIDs instead of auto-increment integers for:
  - Better security (no sequential guessing)
  - Easier distributed systems and merging
  - Client-side ID generation capability

### 4. **Indexing Strategy**
- Primary keys (automatic)
- Foreign keys (for joins)
- Soft delete columns (for filtering)
- Frequently queried fields (user_id, trip_id, date fields)

---

## Core Entities

### 1. **users**
Stores user account information and preferences.

```
users
├── id (UUID, PK)
├── email (VARCHAR(255), UNIQUE, NOT NULL)
├── username (VARCHAR(100), UNIQUE)
├── password_hash (VARCHAR(255), NOT NULL)
├── full_name (VARCHAR(200))
├── avatar_url (TEXT)
├── default_preferences (JSONB) - default travel preferences
├── email_verified (BOOLEAN, DEFAULT FALSE)
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- email (unique, for login)
- username (unique, for profile lookup)
- deleted_at (for active user queries)
```

**default_preferences JSONB structure:**
```json
{
  "pace": "moderate",
  "interests": ["culture", "food", "nature"],
  "budget_level": "medium",
  "accessibility_needs": [],
  "preferred_transport": ["walking", "public_transit"]
}
```

---

### 2. **trips**
Main trip entity containing high-level trip information.

```
trips
├── id (UUID, PK)
├── user_id (UUID, FK → users.id, NOT NULL)
├── title (VARCHAR(200), NOT NULL)
├── description (TEXT)
├── destination_city (VARCHAR(100))
├── destination_country (VARCHAR(100))
├── destination_coordinates (GEOGRAPHY(POINT)) - PostGIS type
├── start_date (DATE, NOT NULL)
├── end_date (DATE, NOT NULL)
├── status (VARCHAR(50)) - 'planning', 'confirmed', 'ongoing', 'completed', 'cancelled'
├── mode (VARCHAR(50)) - 'guide', 'manual' (how it was created)
├── is_public (BOOLEAN, DEFAULT FALSE)
├── cover_image_url (TEXT)
├── trip_preferences (JSONB) - specific preferences for this trip
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
├── created_by (UUID, FK → users.id)
├── updated_by (UUID, FK → users.id)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- user_id (for user's trip list)
- start_date, end_date (for date range queries)
- status (for filtering)
- deleted_at
- destination_coordinates (spatial index for location-based queries)

Constraints:
- CHECK (end_date >= start_date)
- CHECK (status IN ('planning', 'confirmed', 'ongoing', 'completed', 'cancelled'))
```

**trip_preferences JSONB structure:**
```json
{
  "pace": "relaxed",
  "interests": ["museums", "restaurants", "parks"],
  "budget_per_day": 150,
  "group_size": 2,
  "special_needs": ["wheelchair_accessible"],
  "accommodation_address": "123 Hotel St",
  "wake_up_time": "08:00",
  "sleep_time": "23:00"
}
```

---

### 3. **trip_days**
Represents each day within a trip's itinerary.

```
trip_days
├── id (UUID, PK)
├── trip_id (UUID, FK → trips.id, NOT NULL, ON DELETE CASCADE)
├── day_number (INTEGER, NOT NULL) - 1, 2, 3, etc.
├── date (DATE, NOT NULL)
├── title (VARCHAR(200)) - e.g., "Exploring Old Town"
├── description (TEXT)
├── notes (TEXT) - user's personal notes
├── weather_info (JSONB) - cached weather data
├── daily_budget (DECIMAL(10,2))
├── actual_spent (DECIMAL(10,2))
├── order_index (INTEGER, NOT NULL) - for custom reordering
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- trip_id, day_number (unique composite for lookups)
- trip_id, order_index (for ordered retrieval)
- trip_id, date (for date-based queries)
- deleted_at

Constraints:
- UNIQUE (trip_id, day_number) WHERE deleted_at IS NULL
- UNIQUE (trip_id, date) WHERE deleted_at IS NULL
- CHECK (day_number > 0)
```

**weather_info JSONB structure:**
```json
{
  "temp_high": 25,
  "temp_low": 18,
  "condition": "partly_cloudy",
  "precipitation_chance": 20,
  "wind_speed": 10,
  "cached_at": "2024-02-10T12:00:00Z"
}
```

---

### 4. **places**
Master table for all places/locations (POIs, restaurants, attractions, etc.)

```
places
├── id (UUID, PK)
├── external_id (VARCHAR(200)) - ID from Google Maps/Mapbox etc.
├── external_source (VARCHAR(50)) - 'google_maps', 'mapbox', 'manual'
├── name (VARCHAR(200), NOT NULL)
├── place_type (VARCHAR(50)) - 'restaurant', 'attraction', 'hotel', 'activity', etc.
├── address (TEXT)
├── coordinates (GEOGRAPHY(POINT), NOT NULL)
├── phone (VARCHAR(50))
├── website (TEXT)
├── rating (DECIMAL(3,2)) - e.g., 4.5
├── price_level (INTEGER) - 1-4 scale
├── opening_hours (JSONB)
├── description (TEXT)
├── photos (JSONB) - array of photo URLs
├── metadata (JSONB) - additional data from external APIs
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- external_id, external_source (unique composite)
- coordinates (spatial index)
- place_type (for filtering)
- deleted_at

Constraints:
- UNIQUE (external_id, external_source) WHERE external_id IS NOT NULL
- CHECK (rating >= 0 AND rating <= 5)
- CHECK (price_level BETWEEN 1 AND 4)
```

**opening_hours JSONB structure:**
```json
{
  "monday": [{"open": "09:00", "close": "18:00"}],
  "tuesday": [{"open": "09:00", "close": "18:00"}],
  "wednesday": [{"open": "09:00", "close": "18:00"}],
  "thursday": [{"open": "09:00", "close": "18:00"}],
  "friday": [{"open": "09:00", "close": "20:00"}],
  "saturday": [{"open": "10:00", "close": "20:00"}],
  "sunday": [{"open": "10:00", "close": "16:00"}]
}
```

---

### 5. **itinerary_items**
Individual items/activities within a trip day.

```
itinerary_items
├── id (UUID, PK)
├── trip_day_id (UUID, FK → trip_days.id, NOT NULL, ON DELETE CASCADE)
├── place_id (UUID, FK → places.id, NULL) - NULL for custom items
├── title (VARCHAR(200), NOT NULL)
├── description (TEXT)
├── item_type (VARCHAR(50)) - 'place_visit', 'activity', 'meal', 'transport', 'rest', 'custom'
├── start_time (TIME)
├── end_time (TIME)
├── duration_minutes (INTEGER)
├── order_index (INTEGER, NOT NULL)
├── coordinates (GEOGRAPHY(POINT)) - for items without place_id
├── address (TEXT) - for items without place_id
├── notes (TEXT)
├── cost_estimate (DECIMAL(10,2))
├── actual_cost (DECIMAL(10,2))
├── booking_status (VARCHAR(50)) - 'not_needed', 'needed', 'booked', 'confirmed'
├── booking_reference (VARCHAR(100))
├── is_ai_suggested (BOOLEAN, DEFAULT FALSE)
├── custom_data (JSONB) - flexible field for additional data
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- trip_day_id, order_index (for ordered retrieval)
- place_id (for place-based lookups)
- start_time (for time-based queries)
- deleted_at

Constraints:
- CHECK (duration_minutes > 0)
- CHECK (booking_status IN ('not_needed', 'needed', 'booked', 'confirmed'))
- CHECK (end_time > start_time OR end_time IS NULL)
```

---

### 6. **recommendations**
AI-generated or rule-based recommendations for trip days.

```
recommendations
├── id (UUID, PK)
├── trip_day_id (UUID, FK → trip_days.id, NOT NULL, ON DELETE CASCADE)
├── recommendation_type (VARCHAR(50)) - 'what_to_bring', 'tip', 'reminder', 'warning', 'weather_advice'
├── title (VARCHAR(200), NOT NULL)
├── content (TEXT, NOT NULL)
├── priority (VARCHAR(20)) - 'low', 'medium', 'high', 'critical'
├── category (VARCHAR(50)) - 'packing', 'safety', 'logistics', 'culture', 'health'
├── icon (VARCHAR(50)) - icon identifier
├── is_dismissed (BOOLEAN, DEFAULT FALSE)
├── dismissed_at (TIMESTAMP)
├── order_index (INTEGER)
├── metadata (JSONB) - additional context
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- trip_day_id, priority (for important recommendations)
- trip_day_id, is_dismissed (for active recommendations)
- deleted_at

Constraints:
- CHECK (priority IN ('low', 'medium', 'high', 'critical'))
```

---

### 7. **documents**
Stores trip-related documents (tickets, reservations, confirmations, etc.)

```
documents
├── id (UUID, PK)
├── trip_id (UUID, FK → trips.id, NOT NULL, ON DELETE CASCADE)
├── trip_day_id (UUID, FK → trip_days.id, NULL) - optional day association
├── itinerary_item_id (UUID, FK → itinerary_items.id, NULL) - optional item association
├── title (VARCHAR(200), NOT NULL)
├── document_type (VARCHAR(50)) - 'ticket', 'reservation', 'voucher', 'insurance', 'id_copy', 'other'
├── file_url (TEXT, NOT NULL)
├── file_name (VARCHAR(255))
├── file_size_bytes (BIGINT)
├── mime_type (VARCHAR(100))
├── description (TEXT)
├── reference_number (VARCHAR(100))
├── valid_from (DATE)
├── valid_until (DATE)
├── metadata (JSONB)
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
├── uploaded_by (UUID, FK → users.id)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- trip_id (for trip's documents)
- trip_day_id (for day's documents)
- itinerary_item_id (for item's documents)
- document_type (for filtering)
- deleted_at
```

---

### 8. **trip_collaborators**
Enables multiple users to collaborate on a trip.

```
trip_collaborators
├── id (UUID, PK)
├── trip_id (UUID, FK → trips.id, NOT NULL, ON DELETE CASCADE)
├── user_id (UUID, FK → users.id, NOT NULL)
├── role (VARCHAR(50)) - 'owner', 'editor', 'viewer'
├── permissions (JSONB) - granular permissions
├── invited_by (UUID, FK → users.id)
├── invitation_status (VARCHAR(50)) - 'pending', 'accepted', 'declined'
├── invited_at (TIMESTAMP)
├── accepted_at (TIMESTAMP)
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- trip_id, user_id (unique composite)
- user_id (for user's collaborations)
- deleted_at

Constraints:
- UNIQUE (trip_id, user_id) WHERE deleted_at IS NULL
- CHECK (role IN ('owner', 'editor', 'viewer'))
- CHECK (invitation_status IN ('pending', 'accepted', 'declined'))
```

**permissions JSONB structure:**
```json
{
  "can_edit_itinerary": true,
  "can_delete_items": false,
  "can_manage_documents": true,
  "can_invite_others": false,
  "can_edit_budget": true
}
```

---

### 9. **saved_places**
User's saved/favorite places for future trip planning.

```
saved_places
├── id (UUID, PK)
├── user_id (UUID, FK → users.id, NOT NULL, ON DELETE CASCADE)
├── place_id (UUID, FK → places.id, NOT NULL)
├── collection_name (VARCHAR(100)) - 'favorites', 'want_to_visit', custom names
├── notes (TEXT)
├── priority (INTEGER) - for ordering
├── saved_at (TIMESTAMP, NOT NULL)
└── deleted_at (TIMESTAMP, NULL)

Indexes:
- user_id, collection_name (for collections)
- user_id, place_id (unique composite)
- deleted_at

Constraints:
- UNIQUE (user_id, place_id, collection_name) WHERE deleted_at IS NULL
```

---

### 10. **activity_log**
Audit trail for important actions (optional but recommended).

```
activity_log
├── id (UUID, PK)
├── user_id (UUID, FK → users.id)
├── trip_id (UUID, FK → trips.id)
├── action_type (VARCHAR(100)) - 'trip_created', 'itinerary_modified', 'document_uploaded', etc.
├── entity_type (VARCHAR(50)) - 'trip', 'trip_day', 'itinerary_item', etc.
├── entity_id (UUID)
├── changes (JSONB) - before/after data
├── ip_address (INET)
├── user_agent (TEXT)
├── created_at (TIMESTAMP, NOT NULL)

Indexes:
- user_id, created_at (for user activity history)
- trip_id, created_at (for trip activity history)
- entity_type, entity_id (for entity history)
- created_at (for time-based queries)

Note: This table typically doesn't have soft deletes or updates
```

---

### 11. **survey_responses** (Optional - for Guide Mode)
Stores user responses to the trip planning survey.

```
survey_responses
├── id (UUID, PK)
├── trip_id (UUID, FK → trips.id, NOT NULL, UNIQUE)
├── response_data (JSONB, NOT NULL)
├── created_at (TIMESTAMP, NOT NULL)
├── updated_at (TIMESTAMP, NOT NULL)

Indexes:
- trip_id (unique)
```

**response_data JSONB structure:**
```json
{
  "destination": "Paris, France",
  "dates": {"start": "2024-06-01", "end": "2024-06-07"},
  "group_size": 2,
  "interests": ["art", "food", "history"],
  "pace": "moderate",
  "budget_level": "medium",
  "special_needs": [],
  "accommodation_location": "Le Marais",
  "dietary_restrictions": ["vegetarian"],
  "preferred_activities": {
    "cultural": 5,
    "outdoor": 3,
    "nightlife": 2,
    "shopping": 4
  }
}
```

---

## Relationships Summary

```
users (1) ──── (N) trips
users (1) ──── (N) trip_collaborators
users (1) ──── (N) saved_places
users (1) ──── (N) documents [uploaded_by]

trips (1) ──── (N) trip_days
trips (1) ──── (N) documents
trips (1) ──── (N) trip_collaborators
trips (1) ──── (1) survey_responses

trip_days (1) ──── (N) itinerary_items
trip_days (1) ──── (N) recommendations
trip_days (1) ──── (N) documents

places (1) ──── (N) itinerary_items
places (1) ──── (N) saved_places

itinerary_items (1) ──── (N) documents
```

---

## Advanced Features & Considerations

### 1. **Geospatial Queries with PostGIS**
```sql
-- Find places near a location (within 5km)
SELECT * FROM places
WHERE ST_DWithin(
  coordinates,
  ST_SetSRID(ST_MakePoint(-122.4194, 37.7749), 4326)::geography,
  5000
)
AND deleted_at IS NULL;

-- Calculate distance between two points
SELECT ST_Distance(
  (SELECT coordinates FROM places WHERE id = 'place1_id'),
  (SELECT coordinates FROM places WHERE id = 'place2_id')
) as distance_meters;
```

### 2. **JSONB Query Examples**
```sql
-- Find trips with specific interest
SELECT * FROM trips
WHERE trip_preferences @> '{"interests": ["museums"]}'
AND deleted_at IS NULL;

-- Update nested JSONB
UPDATE trip_days
SET weather_info = jsonb_set(
  weather_info,
  '{temp_high}',
  '28'
)
WHERE id = 'day_id';
```

### 3. **Soft Delete Implementation**
```sql
-- Soft delete function
CREATE OR REPLACE FUNCTION soft_delete_trip(trip_uuid UUID)
RETURNS VOID AS $$
BEGIN
  UPDATE trips
  SET deleted_at = NOW()
  WHERE id = trip_uuid;
  
  -- Cascade to related entities if needed
  UPDATE trip_days
  SET deleted_at = NOW()
  WHERE trip_id = trip_uuid;
END;
$$ LANGUAGE plpgsql;

-- Restore function
CREATE OR REPLACE FUNCTION restore_trip(trip_uuid UUID)
RETURNS VOID AS $$
BEGIN
  UPDATE trips
  SET deleted_at = NULL
  WHERE id = trip_uuid;
  
  UPDATE trip_days
  SET deleted_at = NULL
  WHERE trip_id = trip_uuid;
END;
$$ LANGUAGE plpgsql;
```

### 4. **Automatic Timestamp Updates**
```sql
-- Trigger function for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at
CREATE TRIGGER update_trips_updated_at
  BEFORE UPDATE ON trips
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### 5. **Row Level Security (RLS) with Supabase**
```sql
-- Enable RLS
ALTER TABLE trips ENABLE ROW LEVEL SECURITY;

-- Policy: Users can see their own trips
CREATE POLICY "Users can view own trips"
  ON trips FOR SELECT
  USING (
    user_id = auth.uid()
    OR id IN (
      SELECT trip_id FROM trip_collaborators
      WHERE user_id = auth.uid()
      AND invitation_status = 'accepted'
      AND deleted_at IS NULL
    )
  );

-- Policy: Users can update their own trips
CREATE POLICY "Users can update own trips"
  ON trips FOR UPDATE
  USING (
    user_id = auth.uid()
    OR id IN (
      SELECT trip_id FROM trip_collaborators
      WHERE user_id = auth.uid()
      AND role IN ('owner', 'editor')
      AND invitation_status = 'accepted'
      AND deleted_at IS NULL
    )
  );
```

---

## Performance Optimization Tips

### 1. **Composite Indexes**
```sql
-- For frequently queried combinations
CREATE INDEX idx_trip_days_trip_date ON trip_days(trip_id, date) WHERE deleted_at IS NULL;
CREATE INDEX idx_itinerary_trip_day_order ON itinerary_items(trip_day_id, order_index) WHERE deleted_at IS NULL;
```

### 2. **Partial Indexes**
```sql
-- Index only active records
CREATE INDEX idx_active_trips ON trips(user_id, start_date) WHERE deleted_at IS NULL;
```

### 3. **JSONB Indexes**
```sql
-- GIN index for JSONB queries
CREATE INDEX idx_trip_preferences ON trips USING GIN (trip_preferences);
CREATE INDEX idx_place_metadata ON places USING GIN (metadata);
```

### 4. **Query Optimization**
- Always include `deleted_at IS NULL` in WHERE clauses
- Use `EXPLAIN ANALYZE` to identify slow queries
- Consider materialized views for complex reports
- Implement connection pooling (pgBouncer)

---

## Data Integrity Considerations

### 1. **Validation at Database Level**
- Use CHECK constraints for enum-like values
- Use NOT NULL for required fields
- Use UNIQUE constraints appropriately
- Use foreign key constraints with appropriate ON DELETE actions

### 2. **Cascading Deletes**
- trip_days: CASCADE (days are meaningless without trip)
- itinerary_items: CASCADE (items are part of days)
- documents: CASCADE (trip-specific documents)
- trip_collaborators: CASCADE (access is trip-specific)

### 3. **Transaction Management**
- Use transactions for multi-table operations
- Implement proper error handling
- Consider using savepoints for complex operations

---

## Migration Strategy

### Phase 1: Core Tables
1. users
2. trips
3. trip_days
4. places

### Phase 2: Itinerary System
5. itinerary_items
6. recommendations

### Phase 3: Supporting Features
7. documents
8. trip_collaborators
9. saved_places

### Phase 4: Analytics & Audit
10. activity_log
11. survey_responses

---

## Security Considerations

1. **Never store sensitive data unencrypted**
   - Passwords: Use bcrypt/argon2
   - Payment info: Use external services (Stripe, PayPal)

2. **Implement rate limiting** on API endpoints

3. **Use prepared statements** to prevent SQL injection

4. **Implement proper authentication & authorization**
   - JWT tokens with Supabase Auth
   - Row Level Security policies

5. **Encrypt file uploads** if they contain sensitive data

6. **Regular backups** with point-in-time recovery

---

## Scalability Considerations

### 1. **Horizontal Scaling**
- Use read replicas for read-heavy operations
- Implement caching layer (Redis) for frequently accessed data

### 2. **Data Partitioning**
- Consider partitioning `activity_log` by date
- Consider partitioning `trips` by created_at if volume is very high

### 3. **Archive Strategy**
- Move completed trips older than X years to archive tables
- Keep hot data in main tables

### 4. **File Storage**
- Use external blob storage (Supabase Storage, S3)
- Store only references/URLs in database

