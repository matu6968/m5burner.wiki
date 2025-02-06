# M5Burner (Electron based app) API documentation
### Note: The API documentation was summarized with a help by an AI, so some notes could be inaccurate.
The endpoints in the app have activities such as user authentication, firmware listing and publishing, comment management, firmware sharing, device binding, and media token retrieval. These endpoints are in different URL's depending on the action (typical for social apps, for example firmware CDN is under http://m5burner-api-fc-hk-cdn.m5stack.com, but account server is under https://uiflow2.m5stack.com)

You can use these endpoints from another client (for example, a web client or a standalone script) by sending HTTP requests with the appropriate method, headers, and payload based off the schema below.

---

## 1. Authentication & Account Endpoints

### Login

- **URL:**  
  `POST https://uiflow2.m5stack.com/api/v1/account/login`

- **Payload Example (JSON):**
  ```json
  {
    "email": "your.email@example.com",
    "password": "your_password"
  }
  ```

- **Notes:**  
  On successful login, the server returns a status code of 200 and sets a cookie (named `m5_auth_token`) in the response headers. In subsequent requests, include this cookie for authenticated operations.

### Validate Login (Fetch Device List)

- **URL:**  
  `GET https://uiflow2.m5stack.com/api/v1/device/list`

- **Headers:**
  ```
  Cookie: m5_auth_token=<your_token_here>
  ```

- **Notes:**  
  This endpoint is used to verify that the login is still valid and to retrieve information about the user’s devices.

---

## 2. Firmware Endpoints

### Get Firmware List

- **URL:**  
  `GET http://m5burner-api-fc-hk-cdn.m5stack.com/api/firmware`

- **Notes:**  
  This endpoint returns a list of available firmware packages in JSON format.

### Admin (Publishing & Managing Firmwares)

The base URL for admin-related firmware operations is set using a variable (often referenced as `wn_apiBaseUrl` in the code). Although its value is not hard-coded in the snippet, the path segments follow these patterns:

- **Publish New Firmware (Create):**  
  **URL:**  
  `POST {wn_apiBaseUrl}/api/admin/firmware`

- **Update Existing Firmware:**  
  **URL:**  
  `PUT {wn_apiBaseUrl}/api/admin/firmware/{firmwareId}/version/{version}`

- **Get Own Firmware (by Username):**  
  **URL:**  
  `GET {wn_apiBaseUrl}/api/admin/firmware?username=<your_username>`

- **Remove Firmware:**  
  **URL:**  
  `POST {wn_apiBaseUrl}/api/admin/firmware/remove/{firmwareId}`
  
  **Payload Example:**
  ```json
  {
    "version": "the_version_to_remove"
  }
  ```

- **Publish/Unpublish Firmware:**  
  **Publish:**  
  `PUT {wn_apiBaseUrl}/api/admin/firmware/{firmwareId}/publish/{version}/1`  
  **Unpublish:**  
  `PUT {wn_apiBaseUrl}/api/admin/firmware/{firmwareId}/publish/{version}/0`

- **Get Share Code for a Firmware:**  
  **URL:**  
  `POST {wn_apiBaseUrl}/api/admin/firmware/share/{firmwareId}/{version}`

- **Revoke a Share Code:**  
  **URL:**  
  `PUT {wn_apiBaseUrl}/api/admin/firmware/share/{firmwareId}`

---

## 3. Comment Endpoints

### Get Comments (All Firmwares)

- **URL:**  
  `GET {wn_apiBaseUrl}/api/firmware/comments`

### Get Comments for a Specific Firmware

- **URL:**  
  `GET {wn_apiBaseUrl}/api/firmware/comment/{firmwareId}`

### Post a Comment

- **URL:**  
  `POST {wn_apiBaseUrl}/api/firmware/comment/{firmwareId}`

- **Payload Example:**
  ```json
  {
    "content": "Your comment text",
    "user": "your_username"
  }
  ```

---

## 4. Firmware Share Endpoints

### Retrieve Firmware File Information via Share Code

- **URL:**  
  `GET http://m5burner-api.m5stack.com/api/firmware/share/{shareCode}`

- **Notes:**  
  This endpoint looks up the firmware file associated with a given share code. If the share code is valid, you will receive (typically in JSON) the file name or path.

### Download Firmware File

- **URL Format:**  
  `GET https://m5burner.oss-cn-shenzhen.aliyuncs.com/firmware/{filename}?v={timestamp}`

- **Notes:**  
  The client app downloads the firmware file (if not already present locally) using this URL. The query parameter (`v`) can be used for cache busting.

---

## 5. Device Management Endpoints

All device-related endpoints (except the old device registry) use the same host defined in the authentication section.

### Check Device Binding (New Format)

- **URL:**  
  `GET https://uiflow2.m5stack.com/api/v1/device/{mac}/binding`

- **Notes:**  
  Replace `{mac}` with the device’s MAC address.

### Check Old Device Binding

- **URL:**  
  `GET https://uiflow2.m5stack.com/m5stack/api/v2/device/getDeviceType?mac={mac}`

- **Headers:**  
  ```
  Cookie: token=<ssoToken>
  ```

### Register an Old Device

- **URL:**  
  `POST https://m5stack-factory-tool.m5stack.com/record/old`

- **Headers:**
  ```
  Authorization: Basic bTVzdGFjay5tNWJ1cm5lcjpyZWdpc3RyeQ==
  Content-Type: application/x-www-form-urlencoded
  ```

- **Payload Example (URL Encoded):**
  ```
  mac=<mac_address>&type=<device_type>
  ```

### Bind a Device

- **URL:**  
  `POST https://uiflow2.m5stack.com/api/v1/device/register`

- **Headers:**
  ```
  Cookie: m5_auth_token=<your_token_here>
  ```

- **Payload Example (JSON):**
  ```json
  {
    "name": "Device Name",
    "mac": "DEVICE_MAC_ADDRESS",
    "public": true
  }
  ```

### Unbind a Device

- **URL:**  
  `POST https://uiflow2.m5stack.com/api/v1/device/unregister`

- **Headers:**
  ```
  Cookie: m5_auth_token=<your_token_here>
  ```

- **Payload Example:**
  ```json
  {
    "mac": "DEVICE_MAC_ADDRESS"
  }
  ```

### Update a Device

- **URL:**  
  `POST https://uiflow2.m5stack.com/api/v1/device/update`

- **Headers:**
  ```
  Cookie: m5_auth_token=<your_token_here>
  ```

- **Payload Example:**
  ```json
  {
    "name": "New Device Name",
    "mac": "DEVICE_MAC_ADDRESS",
    "public": false
  }
  ```

---

## 6. Media Token Endpoint

### Request a Media Token

- **URL:**  
  `POST http://flow.m5stack.com:5003/token`

- **Payload Example (JSON):**
  ```json
  {
    "mac": "DEVICE_MAC_ADDRESS"
  }
  ```

- **Notes:**  
  This endpoint is used within the media token functionality of the app. It sends a device MAC to retrieve an associated token.

---

## Example Usage with curl

### Logging In
```bash
curl -X POST "https://uiflow2.m5stack.com/api/v1/account/login" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your.email@example.com",
    "password": "your_password"
  }' -c cookies.txt
```
*This command saves the cookie to “cookies.txt” for future requests.*

### Fetching the Firmware List
```bash
curl -X GET "http://m5burner-api-fc-hk-cdn.m5stack.com/api/firmware"
```

### Posting a Comment
```bash
curl -X POST "http://{wn_apiBaseUrl}/api/firmware/comment/12345" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Great firmware update!",
    "user": "your_username"
  }'
```

### Checking Device Binding
```bash
curl -X GET "https://uiflow2.m5stack.com/api/v1/device/AA11BB22CC33/binding"
```

### Requesting a Media Token
```bash
curl -X POST "http://flow.m5stack.com:5003/token" \
  -H "Content-Type: application/json" \
  -d '{
    "mac": "AA11BB22CC33"
  }'
```

---

## Tips when using these endpoints in another client

When integrating these API calls into another client (for example, in a Node.js application using Axios or in a web client using `fetch`), follow these guidelines:

1. **Authentication:**  
   – Send the login request and capture the returned authentication token (usually via cookies).  
   – For subsequent requests (like device binding or publishing firmware), include the cookie header (`m5_auth_token`) or any token provided.

2. **Headers and Content-Type:**  
   – Use `Content-Type: application/json` for JSON payloads.  
   – For form-encoded requests (like registering an old device), set `Content-Type: application/x-www-form-urlencoded`.

3. **Base URLs:**  
   – Note that some endpoints use a fixed URL (for example, the firmware list or share endpoints), whereas admin-related firmware endpoints use a base URL variable (denoted as `{wn_apiBaseUrl}`). Ensure this value is set correctly in your client application.

4. **Error Handling:**  
   – Check for status codes (e.g., 200 for success).  
   – Parse error messages from the response if the status is not as expected.

5. **Caching and Versioning:**  
   – Notice the use of timestamp query parameters in file download URLs (e.g., `...?v=timestamp`) to bypass caches during downloads.

---