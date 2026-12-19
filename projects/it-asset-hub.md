# IT Asset Hub

**Status:** Local development prototype  
**Purpose:** Demonstrate practical asset-management workflows for IT operations.

## Overview

IT Asset Hub is a bilingual application concept for registering IT equipment and recording its lifecycle: identification, assignment, return, storage, inspection, maintenance, and movement history.

## Demonstrated capabilities

- Asset registration and persistent asset identification.
- QR scanning through supported browser capabilities or USB keyboard-mode scanners.
- Manual lookup and search/filtering.
- Employee register and custody lookup.
- Assignment, return, warehouse movement, and maintenance workflows.
- Device condition and lifecycle status tracking.
- XLSX export with operational summary sheets.
- Arabic right-to-left and English left-to-right interface support.
- Local data storage with automatic local snapshots before writes.

## Technology

C#, .NET 10, ASP.NET Core, JavaScript, browser APIs, and XLSX generation.

## Current boundaries

This is a local development prototype and is not approved for production, company-network, or internet deployment. It does not currently provide centralized SQL storage, enterprise identity integration, granular production authorization, or a complete multi-site deployment model. The application should remain bound to loopback unless a separate approved security and deployment implementation is completed.

## Skills demonstrated

Application architecture, CRUD-oriented data workflows, QR-based identification, data integrity considerations, local persistence and backups, export/report generation, bilingual UI development, and automated regression testing.

## Privacy

This public case study intentionally omits internal asset identifiers, employee records, serial numbers, company-specific naming conventions, deployment scripts, network paths, and operational details. The original source repository remains private.
