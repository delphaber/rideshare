# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview
Rideshare is a Rails API application demonstrating high-performance PostgreSQL patterns for the book "High Performance PostgreSQL for Rails". It simulates a ride-sharing service with drivers, riders, trips, and trip requests.

## Key Commands

### Development Setup
```bash
# Initial setup (custom script, not standard Rails)
sh db/setup.sh
sh db/setup_test_database.sh
bin/rails db:migrate

# Generate sample data
bin/rails data_generators:generate_all
bin/rails data_generators:drivers
bin/rails data_generators:trips_and_requests

# Bulk data loading for performance testing
sh db/scripts/bulk_load.sh
sh db/scripts/bulk_load_extended.sh
```

### Development Server
```bash
bin/rails server  # API runs on port 3000
# Access PgHero UI at http://localhost:3000/pghero
```

### Testing
```bash
bin/rails test  # Run test suite
```

### Code Quality
```bash
rubocop  # Run linting
```

### Database Tasks
```bash
# Custom reset (uses teardown.sh and setup.sh)
bin/rails db:reset

# Database analysis tools
bundle exec rake active_record_doctor:
database_consistency
bin/rails pg_extras:unused_indexes
bin/rails pg_extras:diagnose
```

## Architecture

### Database Design
- **Custom Schema**: Uses `rideshare` schema instead of `public`
- **Multi-user Security**: Three database roles with different privileges:
  - `owner`: Schema and object owner
  - `app`: Read/write access for application
  - `app_readonly`: Read-only access
- **Environment Variables**: 
  - `RIDESHARE_DB_PASSWORD`: Generated password for database users
  - `DATABASE_URL`: Connection string for database access
  - `DB_URL`: Superuser connection for setup scripts

### Key Models
- `User` (base for Driver and Rider via STI)
- `Driver < User`
- `Rider < User`
- `Trip`
- `TripRequest`
- `Vehicle`
- `VehicleReservation`
- `Location`

### Database Views & Functions
- **Views** (managed by Scenic gem):
  - `search_results`: Full-text search results
  - `fast_search_results`: Optimized search results
- **Functions** (managed by Fx gem):
  - `scrub_email`: Email scrubbing for privacy
  - `scrub_text`: Text scrubbing for privacy

### API Structure
- Base path: `/api`
- Authentication: JWT-based via `/auth/login`
- Main endpoints:
  - `/api/trips` - Trip listing and details
  - `/api/trip_requests` - Create and view trip requests

### Performance Features
- Uses `pg_search` for full-text search
- `activerecord-import` for bulk inserts
- `prosopite` for N+1 query detection
- `strong_migrations` for safe migrations
- Custom partitioning with `pgslice`
- Query optimization with `pg_query`

### Testing Approach
- Test database uses `postgres` superuser and `public` schema (simpler than development)
- Setup script: `db/setup_test_database.sh`
- Standard Rails testing with fixtures

## Important Notes
- PostgreSQL 16+ required (uses features like underscore numbers: `10_000`)
- Custom database setup scripts in `db/` directory - do not use standard `rails db:create`
- Password file `~/.pgpass` must be configured with generated password
- Migrations run with `SET role = owner` (see `lib/tasks/migration_hooks.rake`)