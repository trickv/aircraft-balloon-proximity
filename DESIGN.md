# Balloon-Aircraft Proximity Analyzer

## Overview
A Python program to detect and report close encounters between high-altitude balloons and aircraft, running daily analysis with a leaderboard of closest encounters.

## Architecture

### 1. Data Collection Layer

#### Balloon Data Sources
**Option A: Sondehub.org API (RECOMMENDED for daily batch)**
- **Pros:**
  - Historical data available via API
  - No need to run 24/7 collection
  - Community-aggregated data from multiple receivers
  - REST API with good documentation
  - Free, no rate limits for reasonable usage
- **Cons:**
  - Dependent on third-party service
  - May have slight delays
- **API Endpoints:**
  - Live: `https://api.v2.sondehub.org/sondes`
  - Historical: `https://api.v2.sondehub.org/sondes/telemetry?duration=24h`

**Option B: Local Receiver**
- **Pros:**
  - Your own data, full control
  - Real-time access
- **Cons:**
  - Need continuous logging
  - Only sees balloons in your receiver range
  - Requires storage infrastructure
  - May miss balloons outside your range

**RECOMMENDATION:** Use Sondehub API for daily batch. Your local receiver likely feeds Sondehub anyway, and you'll get data from other receivers too, giving better coverage.

#### Aircraft Data Sources
**Option A: Local dump1090 + Continuous Logging (RECOMMENDED)**
- **Pros:**
  - Unlimited access to your own data
  - No API rate limits
  - Most accurate for your local area
  - Full ADS-B details
  - Already running 24/7
- **Cons:**
  - Need to implement logging
  - Storage requirements (~50-200MB/day depending on traffic)
  - Only covers your receiver range

**Option B: FlightAware Firehose API**
- **Pros:**
  - Historical data access
  - Global coverage
- **Cons:**
  - Rate limits even with pro account
  - Costs can add up for frequent queries
  - Best for specific tail number lookups, not area sweeps

**Option C: FlightRadar24 API**
- **Cons:**
  - Very restrictive API, even for feeders
  - Not designed for area-based historical queries

**RECOMMENDATION:** Log your local dump1090 data continuously to a database. For daily analysis, you'll query your local historical data. This avoids API limits entirely and gives you the best data for your local area (which is where balloon encounters are most likely).

### 2. Data Storage

#### Schema Design

**Balloon Telemetry Table:**
```sql
CREATE TABLE balloon_telemetry (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    serial TEXT NOT NULL,
    timestamp DATETIME NOT NULL,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    altitude REAL NOT NULL,  -- meters
    ascent_rate REAL,
    ground_speed REAL,
    heading REAL,
    frequency REAL,
    type TEXT,  -- RS41, DFM, etc.
    sonde_type TEXT,
    source TEXT,  -- 'sondehub' or 'local'
    UNIQUE(serial, timestamp)
);
```

**Aircraft Telemetry Table:**
```sql
CREATE TABLE aircraft_telemetry (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    icao TEXT NOT NULL,
    timestamp DATETIME NOT NULL,
    latitude REAL,
    longitude REAL,
    altitude REAL,  -- feet, convert to meters for analysis
    ground_speed REAL,
    track REAL,
    vertical_rate REAL,
    callsign TEXT,
    flight TEXT,
    squawk TEXT,
    category TEXT,
    UNIQUE(icao, timestamp)
);
```

**Encounters Table:**
```sql
CREATE TABLE encounters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    encounter_date DATE NOT NULL,
    balloon_serial TEXT NOT NULL,
    aircraft_icao TEXT NOT NULL,
    aircraft_callsign TEXT,
    min_distance_m REAL NOT NULL,  -- meters
    min_distance_horizontal_m REAL,
    min_distance_vertical_m REAL,
    encounter_timestamp DATETIME NOT NULL,
    balloon_altitude_m REAL,
    aircraft_altitude_m REAL,
    balloon_lat REAL,
    balloon_lon REAL,
    aircraft_lat REAL,
    aircraft_lon REAL,
    relative_velocity_ms REAL,  -- m/s
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**RECOMMENDATION:** Use SQLite for simplicity. Sufficient for this use case, easy to backup, no server needed.

### 3. Core Components

#### 3.1 Data Collectors

**`collectors/sondehub_collector.py`**
- Fetch balloon telemetry from Sondehub API
- Support time range queries (e.g., last 24 hours)
- Handle pagination if needed
- Store to database

**`collectors/dump1090_logger.py`**
- Connect to dump1090 (typically on localhost:30003 for raw data or :30002 for BaseStation format)
- Continuously log aircraft positions
- Run as a service/daemon
- Store to database with deduplication

#### 3.2 Analysis Engine

**`analyzer/proximity_analyzer.py`**
- Load balloon and aircraft data for analysis period
- Implement spatial-temporal proximity detection
- Calculate 3D distances (haversine + altitude)
- Filter for significant encounters (e.g., < 5km)
- Store encounters to database

**Algorithm Approach:**
1. For each balloon position B at time T:
   - Find all aircraft positions within time window (T ± 2 minutes)
   - Calculate 3D distance to each aircraft
   - Track minimum distance over time
2. Filter encounters below threshold
3. Rank by closest distance

**Distance Calculation:**
- Horizontal: Haversine formula
- Vertical: Simple altitude difference
- 3D: sqrt(horizontal^2 + vertical^2)

**Thresholds to consider:**
- Warning: < 3000m (typical balloon-aircraft separation)
- Notable: < 5000m
- Track: < 10000m

#### 3.3 Reporting

**`reporting/leaderboard_generator.py`**
- Query encounters table
- Generate daily/weekly/monthly leaderboards
- Output formats:
  - HTML report
  - JSON for web display
  - CSV for archival
  - Terminal output

**Leaderboard categories:**
- Closest encounters (all time)
- Closest encounters (today/this week)
- Most frequent aircraft near balloons
- Altitude distribution of encounters
- Time-of-day analysis

**`reporting/notification.py`** (optional)
- Send alerts for very close encounters
- Email or webhook support

### 4. Scheduler

**`scheduler/daily_runner.py`**
- Run via cron job or systemd timer
- Steps:
  1. Collect balloon data (last 24h from Sondehub)
  2. Query local aircraft data (last 24h from database)
  3. Run proximity analysis
  4. Generate reports
  5. Send notifications if needed

**Cron example:**
```bash
0 1 * * * /usr/bin/python3 /path/to/scheduler/daily_runner.py
```

### 5. Utilities

**`utils/geo.py`**
- Haversine distance calculation
- Coordinate transformations
- Bounding box calculations

**`utils/database.py`**
- Database connection management
- Common queries
- Schema migrations

**`utils/config.py`**
- Configuration management
- API keys (if using cloud services)
- Thresholds and parameters

## Project Structure

```
aircraft-balloon-proximity/
├── collectors/
│   ├── __init__.py
│   ├── sondehub_collector.py
│   └── dump1090_logger.py
├── analyzer/
│   ├── __init__.py
│   └── proximity_analyzer.py
├── reporting/
│   ├── __init__.py
│   ├── leaderboard_generator.py
│   └── notification.py
├── scheduler/
│   ├── __init__.py
│   └── daily_runner.py
├── utils/
│   ├── __init__.py
│   ├── geo.py
│   ├── database.py
│   └── config.py
├── templates/
│   └── report.html
├── data/
│   └── encounters.db
├── config.yaml
├── requirements.txt
├── README.md
└── setup.py
```

## Dependencies

```
requests          # API calls
sqlite3           # Built-in, but listed for clarity
pyModeS          # ADS-B decoding (if parsing raw)
geopy            # Distance calculations
pyyaml           # Config file parsing
jinja2           # HTML report templating
pandas           # Data analysis
numpy            # Numerical operations
python-dateutil  # Date handling
```

## Implementation Phases

### Phase 1: Infrastructure (Week 1)
- [ ] Set up project structure
- [ ] Create database schema
- [ ] Implement dump1090 continuous logger
- [ ] Test data collection for 24 hours

### Phase 2: Data Collection (Week 1-2)
- [ ] Implement Sondehub collector
- [ ] Test both collectors
- [ ] Verify data quality and storage

### Phase 3: Analysis Engine (Week 2)
- [ ] Implement proximity detection algorithm
- [ ] Test with sample data
- [ ] Optimize for performance
- [ ] Validate distance calculations

### Phase 4: Reporting (Week 3)
- [ ] Create leaderboard generator
- [ ] Design HTML report template
- [ ] Add statistics and visualizations
- [ ] Test report generation

### Phase 5: Automation (Week 3)
- [ ] Create daily scheduler
- [ ] Set up cron job
- [ ] Add error handling and logging
- [ ] Implement notifications

### Phase 6: Enhancement (Ongoing)
- [ ] Add web interface (optional)
- [ ] Historical trend analysis
- [ ] Weather data integration
- [ ] Export to Google Earth/KML

## Key Decisions Summary

1. **Balloon Data:** Sondehub API (daily fetch for last 24h)
2. **Aircraft Data:** Local dump1090 + continuous logging to SQLite
3. **Storage:** SQLite database
4. **Processing:** Daily batch analysis
5. **Language:** Python 3.8+
6. **Reporting:** HTML + JSON + Terminal

## Performance Considerations

- **Expected Data Volume:**
  - Balloons: ~50-200 position reports per day (varies by launch activity)
  - Aircraft: ~10,000-100,000 position reports per day (depends on location)
  - Database size: ~50-100 MB per day

- **Processing Time:**
  - Daily analysis should complete in < 5 minutes
  - Use spatial indexing if dataset grows large

- **Optimization Strategies:**
  - Pre-filter by bounding box before distance calculations
  - Use time windowing to reduce comparisons
  - Consider downsampling aircraft data (e.g., one position per minute per aircraft)

## Safety and Ethical Considerations

- This is for **informational and research purposes only**
- Do not use for real-time collision avoidance
- Be mindful of privacy when sharing specific tail numbers
- Consider aggregating or anonymizing data in public reports
- Follow local regulations regarding aviation data

## Next Steps

1. Review this design and adjust based on your preferences
2. Set up the project structure
3. Start with Phase 1: get dump1090 logging working
4. Build incrementally and test each component
