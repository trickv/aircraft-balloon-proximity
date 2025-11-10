# Aircraft-Balloon Proximity Analyzer

A Python application to detect and report close encounters between high-altitude weather balloons and aircraft.

## Quick Summary

This program runs **daily batch analysis** to find close encounters between balloons and aircraft, generating a leaderboard of the closest approaches.

## Recommended Architecture

### Data Sources
- **Balloons:** Sondehub.org API (fetch last 24h daily)
  - Community-aggregated data, no rate limits, historical access
  - Better coverage than local receiver alone

- **Aircraft:** Your local dump1090 receiver + continuous logging
  - Log positions 24/7 to local SQLite database
  - Avoids API rate limits from FlightAware/FR24
  - Best data quality for your local area

### Why This Approach?

**Local Aircraft Logging:**
- Your dump1090 is already running 24/7
- No API rate limits or costs
- Best coverage for your area (where encounters are most likely)
- Full control over data retention

**Sondehub for Balloons:**
- Don't need 24/7 collection - just fetch yesterday's data daily
- Get balloons from all receivers, not just yours
- Free API with no practical limits for this use case
- Already aggregated and cleaned

**Daily Batch vs Real-time:**
- Balloon-aircraft encounters are relatively rare
- Daily analysis is sufficient for reporting
- Much simpler architecture
- Lower resource requirements

## Architecture Components

1. **Data Collectors**
   - `dump1090_logger.py` - Continuously logs aircraft positions (run 24/7)
   - `sondehub_collector.py` - Fetches balloon data (run daily)

2. **Analysis Engine**
   - `proximity_analyzer.py` - Detects close encounters using 3D distance calculations

3. **Reporting**
   - `leaderboard_generator.py` - Creates daily/weekly/all-time leaderboards
   - HTML, JSON, and CSV output formats

4. **Scheduler**
   - `daily_runner.py` - Orchestrates daily analysis (run via cron)

## Data Storage

SQLite database with three main tables:
- `balloon_telemetry` - Position reports from balloons
- `aircraft_telemetry` - Position reports from aircraft
- `encounters` - Detected proximity events

## Getting Started

See [DESIGN.md](DESIGN.md) for detailed architecture, implementation phases, and technical specifications.

## Encounter Detection

The analyzer:
1. Loads balloon positions for the analysis period
2. Loads aircraft positions from local database
3. Calculates 3D distances (horizontal via Haversine + vertical)
4. Identifies minimum distances over time
5. Flags encounters below threshold (e.g., < 5km)

## Typical Output

Daily leaderboard showing:
- Closest encounter of the day
- Top 10 closest approaches
- Aircraft and balloon details
- Time, location, and distance metrics
- Historical comparison

## Dependencies

- Python 3.8+
- requests (API calls)
- sqlite3 (database)
- geopy (distance calculations)
- pandas (data analysis)
- jinja2 (HTML reports)

See `requirements.txt` for full list.

## Project Status

Planning phase - see DESIGN.md for implementation roadmap.
