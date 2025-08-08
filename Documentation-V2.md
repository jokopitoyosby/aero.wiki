## API Routing V2 Documentation

- **Base Path**: `/api/v2`
- **Auth**: Bearer token via `Authorization: Bearer <token>` (except `/login`)
- **Rate limiting**: Most routes are limited (approx. 1 req/sec with small burst). Handle 429 responses accordingly.

### Authentication
- POST `/login`
  - Authenticate and receive a JWT token.
  - Request body:
    ```json
    { "username": "user@example.com", "password": "secret" }
    ```
  - Response (success):
    ```json
    { "code": "SUCCESS", "token": "<jwt>" }
    ```

### Token
- POST `/token/generate`
  - Generate a token for the current authenticated user.
- POST `/token/create`
- POST `/token/delete/{id}`
- POST `/token/list`

### Device Members
- POST `/device-members/`
  - Create/link a device member.
- DELETE `/device-members/{id}`
  - Delete/unlink a device member by ID.

### Vehicles
- GET `/vehicles/`
  - List vehicles (filtered by permissions).
- GET `/vehicles/all`
  - Admin-only: list all vehicles.
- POST `/vehicles/create`
  - Create a vehicle/GPS device.
  - Example body:
    ```json
    { "imei": "123456789012345", "vehicleNumber": "B 1234 CD" }
    ```
- POST `/vehicles/update`
  - Update a vehicle.
- POST `/vehicles/delete`
  - Delete a vehicle.
- GET `/vehicles/positions/user/{id}`
  - Positions by device-membership for user `{id}`; respects `vehicles` claim filter.
- GET `/vehicles/positions`
  - Positions for current user session.
- GET `/vehicles/positions/{id}`
  - Positions for user `{id}`.

### Vehicle Brands
- POST `/vehicle-brands/`
  - Create a vehicle brand.
- PUT `/vehicle-brands/{id}`
  - Update a vehicle brand.
- DELETE `/vehicle-brands/{id}`
  - Delete a vehicle brand.
- GET `/vehicle-brands/`
  - List vehicle brands.

### Users
- POST `/users/`
  - Create user (admin or reseller).
- PUT `/users/{id}`
  - Update user.
- DELETE `/users/{id}`
  - Delete user.
- GET `/users/`
  - List users.
- GET `/users/resellers`
  - List resellers (requires reseller level when applicable).
- POST `/users/updatepassword`
- POST `/users/updateprofile`
- GET `/users/logout`

### Drivers
- POST `/drivers/`
  - Create driver.
- PUT `/drivers/{id}`
  - Update driver.
- DELETE `/drivers/{id}`
  - Delete driver.
- POST `/drivers/list`
  - List drivers.

### Remainders
- POST `/remainders/`
  - Create remainder/reminder.
- PUT `/remainders/{id}`
  - Update remainder.
- DELETE `/remainders/{id}`
  - Delete remainder.
- GET `/remainders/`
  - List remainders for current user.

### Alarms
- DELETE `/alarms/{id}`
  - Delete one alarm by ID.
- DELETE `/alarms/multi/{ids}`
  - Delete multiple alarms by comma-separated `{ids}`.
- DELETE `/alarms/multi`
  - Delete multiple alarms (IDs likely in body).
- GET `/alarms/`
  - List alarms.

### Geofences
- POST `/geofences/`
  - Create geofence.
- PUT `/geofences/{id}`
  - Update geofence.
- DELETE `/geofences/{id}`
  - Delete geofence.
- GET `/geofences/`
  - List geofences for current user.

### POIs
- POST `/pois/`
  - Create POI.
- PUT `/pois/{id}`
  - Update POI.
- DELETE `/pois/{id}`
  - Delete POI.
- GET `/pois/`
  - List POIs (v2 variant).
- GET `/pois/{id}`
  - List POIs for user `{id}`.
- POST `/pois/listall`
  - List all POIs.
- POST `/pois/listgroup`
- POST `/pois/groups`
  - List POI groups.

### Unilever
- POST `/unilever/`
  - Create Unilever setting.
- PUT `/unilever/{id}`
  - Update Unilever setting.
- DELETE `/unilever/{id}`
  - Delete Unilever setting.
- GET `/unilever/`
  - Get current Unilever setting.
- GET `/unilever/list`
  - List current-user Unilever settings.
- GET `/unilever/list/{id}`
  - List Unilever settings by user `{id}`.

### Reports
- POST `/reports/trip`
  - Generate trip report.
- GET `/reports/trip/excel`
  - Download trip report as Excel.
- POST `/reports/fuel`
  - Generate fuel report.
- GET `/reports/fuel/excel`
  - Download fuel report as Excel.

### Rentcars
- POST `/rentcars/`
  - Create rentcar order.
- PUT `/rentcars/{id}`
  - Finish rentcar order.
- DELETE `/rentcars/{id}`
  - Cancel rentcar order.
- GET `/rentcars/report`
  - Download rentcar report.
- POST `/rentcars/edit`
- POST `/rentcars/update`
- POST `/rentcars/updateencrypt`
- POST `/rentcars/delete`
- POST `/rentcars/delete/{id}`
- POST `/rentcars/list/{id_user}`
  - List rentcar orders for user `{id_user}` (admin or owner only).

### Notes
- Most endpoints return a common envelope `{ code, msg, data|rows }`.
- Use `token` query parameter as a fallback when header is unavailable.
- Some endpoints are admin-only (e.g., `/vehicles/all`).