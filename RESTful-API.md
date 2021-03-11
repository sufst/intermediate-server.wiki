# 1. What is RESTful
(Introduction to what RESTful is and provide some background links).
(Introduce what WebSockets are and provide some background links).

# 2. The RESTful API
### 2.1. Requests
- `GET` - All `GET` requests are returned in the following JSON format:
```
{
    "status": <code>,
    "results":
    {
        <group>: 
        {
            <sensor>: [{"time": <epoch>, "value": <value>}, ...],
            ...
        },
        ...
    }
}
```
### 2.2. Datasets
 - `/sensors` - Returns all sensors in their corresponding groups.
 - `/sensors/<sensor>` - Return just a single sensor.

### 2.3. Filters
 - `amount=<n>` - The maximum number of sensor data points to return per sensor returned.
 - `timesince=<epoch>` - Only return sensor data points since the given epoch time.

### 2.4. Status Codes
 - `200` - Status OK.
 - `400` - Invalid syntax in the request.
 - `404` - The request dataset was not found.
 - `500` - There has been a system error (e.g. database read error) and the server needs to be looked at.
 - `501` - The request is not implemented (e.g. trying a `PUT` request currently).

### 2.4 Examples
 - `GET /sensors?amount=50&timesince=1615475128` - Get all sensor data up to the last 50 data points since Thursday, 11 March 2021 15:05:28.