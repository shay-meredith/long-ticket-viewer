# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML application (ticket_viewer.html) for visualizing incident management ticket data. Users upload a JSON file containing ticket information, and the app displays tickets with filtering capabilities, statistics, and detailed views including Netcool events and journal timelines.

## Development

### Running the Application

```bash
# Serve the file with any HTTP server
python -m http.server 8000
# or
npx serve
```

Then open http://localhost:8000/ticket_viewer.html in a browser.

### No Build Process

This is a vanilla HTML/CSS/JavaScript application with no build step, package manager, or external dependencies beyond Google Fonts. All code is contained in `ticket_viewer.html`.

## Data Structure

The application expects a JSON file with the following structure:

```json
{
  "tickets": [
    {
      "ticket_number": "string",
      "ticket_type": "string",
      "impact": "Service Affecting" | "Non-Service Affecting",
      "region": "string",
      "hours_uno_to_max_at": number,
      "site_id": "string",
      "system": "string",
      "category": "string",
      "type": "string",
      "item": "string",
      "uno_occurrence_date": "string",
      "symptomdevicealias": "string",
      "createdby": "string",
      "assignedtologinname": "string",
      "description": "string",
      "netcool_events": [
        {
          "eventid": "string",
          "alarmcondition": "string",
          "service": "string",
          "netype": "string",
          "alarmsummary": "string",
          "alarmtext": "string"
        }
      ],
      "journal": [
        {
          "journaltype": "string",
          "createdby_1": "string",
          "datecreated": number (epoch seconds),
          "shortdescription": "string",
          "journal_text": "string"
        }
      ]
    }
  ]
}
```

## Architecture

### Single-File Structure

- **CSS** (lines 13-753): Custom properties for theming, component styles, animations
- **HTML** (lines 754-834): Container structure with upload, filters, stats, and ticket display areas
- **JavaScript** (lines 836-1247): All application logic

### Key JavaScript Functions

| Function | Purpose |
|----------|---------|
| `handleFileSelect()` | Parses uploaded JSON file and initializes display |
| `applyFilters()` | Filters tickets based on Service Affecting/Non-Service Affecting age thresholds |
| `displayTickets()` | Renders filtered tickets and statistics |
| `createTicketCard()` | Generates HTML for individual ticket |
| `createNetcoolEvents()` | Renders Netcool events section |
| `createJournalTimeline()` | Renders journal entries as timeline |
| `formatTicketOpenTime()` | Converts `hours_uno_to_max_at` to human-readable format |
| `formatTimestamp()` | Converts epoch seconds to GMT-5 timezone string |
| `escapeHtml()` | Sanitizes user-provided text content |

### Filtering Logic

Tickets are filtered by `hours_uno_to_max_at` (time to reach max severity) based on their `impact` field:
- "Service Affecting" tickets use the SA filter dropdown
- "Non-Service Affecting" tickets use the NSA filter dropdown
- Filter value of 0 means no filter for that impact type

### Navigation

The app includes floating navigation buttons (bottom-right) that appear when tickets are displayed:
- Top button: Scrolls back to filters
- Previous/Next buttons: Navigate between ticket cards

Navigation state is updated based on scroll position using `requestAnimationFrame` for performance.
