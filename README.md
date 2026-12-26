# 108 TRACK — Website Version 2

A responsive front-end prototype with three portals: User, Admin and Driver.

## Included
- Six-digit Emergency ID creation and tracking.
- Incident address and captured GPS stored separately.
- Admin request queue, priority display, location-verification field and ambulance allocation.
- Sample fleet with BLS, ALS, Neonatal, Cardiac, MICU and Patient Transport categories.
- Prevents assigning a vehicle already marked busy in this browser demo.
- Driver journey status sequence and browser GPS watch during an active demo job.
- Activity log and demo SOS record.
- Responsive red/white interface.

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run: `python -m http.server 8000`
4. Open `http://localhost:8000` in your browser.

GPS requires browser permission and a secure context (localhost or HTTPS).

## Important prototype limitations
This is **not production-ready** and must not be used to handle real emergencies.
- Data uses browser `localStorage`. It is shared only inside the same browser profile/device. It is not a shared server database.
- The portal tabs are not secure authentication. Anyone opening the page can switch portals.
- GPS is browser-device GPS. It is not connected to an official ambulance GPS unit or a server.
- ETA / route calculation is not implemented; no route-aware ETA is claimed.
- SOS only creates a local demo record. It does not send SMS, call family, police, or ambulance services.
- No official 108, police, hospital, SMS, WhatsApp, maps-routing or dispatch integration is present.
- The fleet, drivers and requests are sample/demo records.
- The location-verification field is an admin checklist, not automatic address validation.

## Before any real-world pilot
Build a backend and shared database; implement secure role-based authentication and server-side permissions; use HTTPS; add audit logging and data-retention controls; use consent-based location sharing; validate GPS and address with trusted mapping/geocoding; implement route-aware ETA; integrate only with authorised emergency-service providers; add delivery/acknowledgement receipts; conduct privacy, security, reliability and field testing. Obtain institutional and relevant authority approval.

Use fictional data during demonstrations. Do not enter real patient details in this prototype.
