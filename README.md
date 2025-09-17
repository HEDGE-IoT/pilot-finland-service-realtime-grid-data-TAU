## General Information and Purpose

**Service Name/Title:** Capture Real-Time Grid Data  
**Description and Purpose:** Capture real-time grid data necessary for state monitoring.  
**Owner/Contact Information:** TAU  

---

## Functional Requirements

- Receive data from external data sources (e.g., SCADA) through Data Link.  
- Check validity of incoming data as well as anomalies and outliers.  
- Categorize the data for further processing.  
- Store captured data in a rolling memory buffer for averaging.  
- Calculate averages of measured values (e.g., voltage, current).  
- Send processed data to the message bus.  

---

## Non-Functional Requirements

- Incoming data should always be available and valid.  
- **99.9% uptime** for the service.  

---

## Service Interfaces

- **Protocol:** MQTT is used to transfer data within this service.  
- **Topic Naming:** To be defined later.  
- **Scope:** Data transfer occurs **only between ABB and TAU virtual machines** and cannot be accessed by third-party systems.  
- **Data Content:** Voltage and current readings (detailed schema to be refined).  

### Example Data Object (Voltage)

```json
{
  "Magnitude": {
    "Value": 227.6,
    "UnitOfMeasure": "kV"
  },
  "Angle": {
    "Value": 119.5,
    "UnitOfMeasure": "deg"
  },
  "Bus": "loadbus",
  "Node": 2
}
```

---

## Data Model

- **Entities and Relationships:**  
  - Voltage readings  
  - Current readings  
  - Bus and node identifiers  
- **Database Schema:** To be defined based on averaging and rolling memory structure.  

---

## Integration and Dependencies

- **External Dependencies:** Data from SCADA and related grid monitoring systems.  
- **System Dependencies:** Rolling memory storage, message bus.  
- **Third-Party Integrations:** ABB virtual machines.  
- **HEDGE-IoT Integration:** Interface with edge devices for real-time capture.  
- **Integration with App Store:** Optional future deployment.  
- **Integration with Data Space:** Potential harmonized access to shared energy data.  

---

## Security and Privacy

- **Data Sensitivity:** Grid measurement values (voltage, current) are critical infrastructure information.  
- **Access Control:** Restricted to ABB ↔ TAU connections only.  
- **Audit Logs:** Logging of all received, validated, and published data.  

---

## Performance Considerations

- **Stress Testing:** Service must handle large volumes of real-time measurements.  
- **Response Times:** Data capture and forwarding must occur with minimal latency to enable real-time monitoring.  

---

## Deployment and Environment

- **Configuration:** Secure VPN setup between ABB and TAU VMs.  
- **CI/CD:** Automated deployment pipelines.  
- **Monitoring and Logging:** Continuous monitoring of data pipeline, with error handling and logging.  

---

## Testing and Validation

- **Test Cases:** Validation of real-time capture, averaging, and publication.  
- **Automated Testing Tools:** To ensure continuous verification of functionality.  
- **Acceptance Tests:** Ensure compatibility with ABB-TAU environment and message bus.  
