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
  - Actual payload/response (based on code):
    - Request body:
      ```json
      { "login": "user@example.com", "password": "secret" }
      ```
    - Response (success):
      ```json
      {
        "code": "SUCCESS",
        "msg": "Sukses Login",
        "user": {
          "id": 1,
          "real_name": "John Doe",
          "login": "user@example.com",
          "phone": "",
          "city": "",
          "address": "",
          "email": "",
          "level": "",
          "level_id": 2,
          "reseller": "",
          "reseller_id": 0,
          "state": 1,
          "token": "<jwt>"
        },
        "users": [ { "id": 2, "login": "...", "level_id": 2 } ]
      }
      ```

### Token
- POST `/token/generate`
  - Generate a token for the current authenticated user.
- Request body (partial):
  ```json
  { "expired_date": "2025-12-31 23:59:59", "descr": "for integration", "vehicles": "1,2,3" }
  ```
- Response:
  ```json
  { "code": "SUCCESS", "msg": "Sukses create token", "token": "<jwt>" }
  ```
- POST `/token/create`
- Request body:
  ```json
  { "descr": "<text>", "expired_date": "YYYY-MM-DD HH:MM:SS", "vehicles": "1,2,3" }
  ```
- Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- POST `/token/delete/{id}`
- Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- POST `/token/list`
- Response:
  ```json
  { "code": "SUCCESS", "msg": "Load Tokens Sukses", "rows": [ { "id": 1, "id_user": 10, "token": "...", "descr": "...", "expired_date": "...", "vehicles": "1,2" } ] }
  ```

### Device Members
- POST `/device-members/`
  - Create/link a device member.
  - Request body:
    ```json
    { "id_device": 123, "id_member": 456 }
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- DELETE `/device-members/{id}`
  - Delete/unlink a device member by ID.
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`

### Vehicles
- GET `/vehicles/`
  - List vehicles (filtered by permissions).
  - Response:
    ```json
    { "code": "SUCCESS", "msg": "Success load last positions", "total": 1, "rows": [ { "id": 1, "id_user": 10, "nopol": "B 1234 CD", "imei": "...", "vh_brand": "...", "gps_brand": "...", "user": {"id":10,"real_name":"..."} } ] }
    ```
- GET `/vehicles/all`
  - Admin-only: list all vehicles.
- POST `/vehicles/create`
  - Create a vehicle/GPS device.
  - Example body:
    ```json
    { "imei": "123456789012345", "vehicleNumber": "B 1234 CD" }
    ```
  - Actual body (supported fields):
    ```json
    {"id_user":10,"nopol":"B 1234 CD","drv_name":"John","jenis_muatan":"","imei":"123456789012345","phone":"","object_type":"car","id_gpsbrand":1,"id_vhbrand":1,"max_park":0,"install_date":"YYYY-MM-DD HH:MM:SS","guaranty_date":"YYYY-MM-DD HH:MM:SS","kalibrasi_adc1":0,"kalibrasi_adc2":0,"kalibrasi_temp1":0,"kalibrasi_temp2":0}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- POST `/vehicles/update`
  - Update a vehicle.
  - Request body (any subset):
    ```json
    {"id":1,"nopol":"B 1234 CD","drv_name":"John","jenis_muatan":"","imei":"...","phone":"...","object_type":"car","id_gpsbrand":1,"id_vhbrand":1,"max_ark":0,"kalibrasi_adc1":0,"kalibrasi_adc2":0,"kalibrasi_temp1":0,"kalibrasi_temp2":0}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- POST `/vehicles/delete`
  - Delete a vehicle.
  - Request body:
    ```json
    { "id": 1 }
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- GET `/vehicles/positions/user/{id}`
  - Positions by device-membership for user `{id}`; respects `vehicles` claim filter.
  - Response:
    ```json
    { "code": "SUCCESS", "msg": "Success load last positions", "total": 1, "rows": [ { "id":1, "nopol":"...", "user": {"id":10,"real_name":"..."}, "gps": { "lat": -6.2, "lng": 106.8, "speed": 0, "acc": 0, "address": "..." } } ] }
    ```
- GET `/vehicles/positions`
  - Positions for current user session.
- GET `/vehicles/positions/{id}`
  - Positions for user `{id}`.

### Vehicle Brands
- POST `/vehicle-brands/`
  - Create a vehicle brand.
  - Body: `{ "vh_brand": "Toyota" }`
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/vehicle-brands/{id}`
  - Update a vehicle brand.
  - Body: `{ "id": 1, "vh_brand": "Toyota" }`
- DELETE `/vehicle-brands/{id}`
  - Delete a vehicle brand.
  - Body: `{ "id": 1 }`
- GET `/vehicle-brands/`
  - List vehicle brands.
  - Response:
    ```json
    { "total": 1, "rows": [ { "id": 1, "vh_brand": "Toyota" } ] }
    ```

### Users
- POST `/users/`
  - Create user (admin or reseller).
  - Body (important fields):
    ```json
    {"login":"jane","real_name":"Jane","phone":"","email":"","address":"","level_id":2,"reseller_id":0,"password":"secret"}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/users/{id}`
  - Update user.
  - Body (subset allowed): same as create; password optional.
- DELETE `/users/{id}`
  - Delete user.
  - Body:
    ```json
    { "id": 10, "login": "jane" }
    ```
- GET `/users/`
  - List users.
  - Response:
    ```json
    { "code":"SUCCESS","msg":"Load User Success","total":2, "rows":[ {"id":1,"login":"admin","level_id":1}, {"id":10,"login":"jane","level_id":2} ] }
    ```
- GET `/users/resellers`
  - List resellers (requires reseller level when applicable).
- POST `/users/updatepassword`
  - Body: `{ "password": "newPass" }`
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- POST `/users/updateprofile`
- GET `/users/logout`

### Drivers
- POST `/drivers/`
  - Create driver.
  - Body:
    ```json
    {"nama":"John","alamat":"","kota":"","phone":"","descr":"","status":1}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/drivers/{id}`
  - Update driver.
- DELETE `/drivers/{id}`
  - Delete driver.
- POST `/drivers/list`
  - List drivers.
  - Response:
    ```json
    { "code": "SUCCESS", "msg": "Load Driver Success", "total": 1, "rows": [ { "id": 1, "id_user": 10, "nama": "John" } ] }
    ```

### Remainders
- POST `/remainders/`
  - Create remainder/reminder.
  - Body:
    ```json
    {"vh_id":1,"imei":"","service_name":"Oli","service_date":"2025-01-01","service_odo":10000,"interval_remainder":0,"interval_timecat":""}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/remainders/{id}`
  - Update remainder.
- DELETE `/remainders/{id}`
  - Delete remainder.
- GET `/remainders/`
  - List remainders for current user.
  - Response:
    ```json
    { "total": 1, "rows": [ { "id":1, "vh_id":1, "service_name":"Oli", "service_date":"2025-01-01", "service_odo":10000, "odo":12000, "due_date":0, "due_odo":0 } ] }
    ```

### Alarms
- DELETE `/alarms/{id}`
  - Delete one alarm by ID.
- DELETE `/alarms/multi/{ids}`
  - Delete multiple alarms by comma-separated `{ids}`.
- DELETE `/alarms/multi`
  - Delete multiple alarms (IDs likely in body).
- GET `/alarms/`
  - List alarms.
  - Request body (required): `{ "id": <user_id> }`
  - Response:
    ```json
    { "code":"SUCCESS","msg":"Success load data","rows":[ {"id":1,"vh_id":2,"nopol":"...","alarm":1,"tdate":"...","lat":-6.2,"lng":106.8,"address":"..."} ] }
    ```

### Geofences
- POST `/geofences/`
  - Create geofence.
  - Body:
    ```json
    {"name":"Office","descr":"HQ","points":[{"lat":-6.2,"lng":106.8},{"lat":-6.2005,"lng":106.8005}]}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/geofences/{id}`
  - Update geofence.
- DELETE `/geofences/{id}`
  - Delete geofence.
- GET `/geofences/`
  - List geofences for current user.
  - Response:
    ```json
    { "code":"SUCCESS","msg":"Load data sukses","rows":[ { "id":1, "name":"Office", "descr":"HQ", "vehicles":"1,2", "points":"POLYGON((...))" } ] }
    ```

### POIs
- POST `/pois/`
  - Create POI.
  - Body:
    ```json
    {"poi":"Warehouse","descr":"","lat":-6.2,"lng":106.8}
    ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
- PUT `/pois/{id}`
  - Update POI.
- DELETE `/pois/{id}`
  - Delete POI.
- GET `/pois/`
  - List POIs (v2 variant).
  - Response:
    ```json
    { "code":"SUCCESS","msg":"Sukses Load POI","total":1, "rows":[ {"id":1,"poi":"Warehouse","descr":"","lat":-6.2,"lng":106.8} ] }
    ```
- GET `/pois/{id}`
  - List POIs for user `{id}`.
- POST `/pois/listall`
  - List all POIs.
- POST `/pois/listgroup`
- POST `/pois/groups`
  - List POI groups.
  - Response (groups):
    ```json
    { "total": 1, "rows": [ { "id": 1, "group": "Default" } ], "code": "SUCCESS", "msg": "Sukses Load POI" }
    ```

### Unilever
- POST `/unilever/`
  - Create Unilever setting.
  - Body:
    ```json
    {"id_user":10,"vendor_id":"VND01","transporter_name":"Company","password":"secret","token":""}
    ```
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
  - Response (list):
    ```json
    { "code": "SUCCESS", "msg": "Sukses Loading Data Setting", "rows": [ { "id":1, "id_user":10, "vendor_id":"VND01", "transporter_name":"Company", "real_name":"John" } ] }
    ```

### Reports
- POST `/reports/trip`
  - Generate trip report.
  - Body:
    ```json
    { "id": 1, "fdate": "2025-01-01 00:00:00", "tdate": "2025-01-01 23:59:59" }
    ```
  - Response (summary fields omitted for brevity):
    ```json
    { "code":"SUCCESS","total":123,"rows":[ {"tdate":"...","lat":-6.2,"lng":106.8,"speed":0,"acc":0} ], "detils":[ ... ] }
    ```
- GET `/reports/trip/excel`
  - Download trip report as Excel.
- POST `/reports/fuel`
  - Generate fuel report.
  - Body:
    ```json
    { "id": 1, "fdate": "2025-01-01 00:00:00", "tdate": "2025-01-01 23:59:59", "distance_per_liter": 10, "price_per_liter": 10000 }
    ```
- GET `/reports/fuel/excel`
  - Download fuel report as Excel.

### Rentcars
- POST `/rentcars/`
  - Create rentcar order.
  - Content-Type: multipart/form-data
  - Fields:
    - `foto`: file (optional)
    - JSON body fields:
      ```json
      {"id_user":10,"id_customer":1,"vh_id":1,"nopol":"B 1234 CD","customer":"Alice","address":"","phone":"","email":"","jenis_identitas":"KTP","identitas":"...","tgl_sewa":"2025-01-02","tgl_kembali":"2025-01-03"}
      ```
  - Response: `{ "code": "SUCCESS" | "ERROR", "msg": "..." }`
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
  - Response:
    ```json
    { "code":"SUCCESS","msg":"Success load order","rows":[ {"id":1,"id_user":10,"nopol":"B 1234 CD","customer":"Alice","status":1} ] }
    ```

### Notes
- Most endpoints return a common envelope `{ code, msg, data|rows }`.
- Use `token` query parameter as a fallback when header is unavailable.
- Some endpoints are admin-only (e.g., `/vehicles/all`).
 - DateTime format used by the server: `YYYY-MM-DD HH:MM:SS`.