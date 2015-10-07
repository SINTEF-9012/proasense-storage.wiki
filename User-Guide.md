## Storage Reader Service

The Storage Reader Service supports a request/response interaction though a REST API. Specific REST methods can be designed for easy access to specific data resources required by the ProaSense system components. For the 1st release of the reader service we have defined a simple API for the standard queries described above.
To use the API you invoke an HTTP GET method on the Web resource 

* [storage_reader_url]/query/[event_type]/[operation_type]

indicating the event type (i.e., simple, derived, predicted, anomaly, recommendation and feedback) and the operation type (i.e., default, average, minimum and maximum). The query parameters vary slightly depending on the event type. The table below describes the API in more details. The response type for all query methods are JSON.

<html>
<body>
<table>
<tr>
<td><b>Method</b></td> 
<td><b>Resource</b></td> 
<td><b>Description</b></td>
</tr>
<tr>
<td>GET</td>
<td>/query/simple/default</td>
<td>Lists the simple events for the specified time period.
  <ul>
    <li>Query parameters:
    <ul>
      <li>sensorId – The sensor ID.
      <li>startTime – The start of the time period.
      <li>endTime – The end of the time period.
    </ul>
    <li>Output: List of simple events.
  </ul>
</td>
</tr>
<tr>
<td>GET</td>
<td>/query/simple/average<br>
/query/simple/minimum<br>
/query/simple/maximum
</td>
<td>Calculates the average, minum or maximum value over the specified time period for the specified property.
  <ul>
    <li>Query parameters:
    <ul>
      <li>sensorId – The sensor ID.
      <li>startTime – The start of the time period.
      <li>endTime – The end of the time period.
      <li>propertyKey – The property for which to calculate.
    </ul>
    <li>Output: The calculated value.
  </ul>
</td>
</tr>
</table>
</body>
</html>
