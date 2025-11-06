# SoilSense - Decentralized Agricultural Soil Monitoring Network

## Overview

SoilSense is a blockchain-powered soil health monitoring platform that enables decentralized tracking of agricultural soil conditions. The system connects independent soil sensors to create a verifiable, transparent network for monitoring nutrient levels, moisture content, pH balance, and other critical soil parameters across farmlands.

## Features

- **Distributed Sensor Network**: Multiple independent sensors contribute soil health data
- **Farmland Tracking**: Monitor soil conditions across different agricultural plots
- **Stake-Based Trust**: Sensors stake STX tokens to ensure data quality and reliability
- **Smart Validation**: Automatic detection of anomalous readings and data corruption
- **Aggregated Intelligence**: Combines data from multiple sensors for accurate soil analytics
- **Real-Time Monitoring**: Ensures data freshness with automatic obsolescence detection

## Key Concepts

### Soil Sensors
Independent monitoring devices that collect and submit soil health data. Each sensor must:
- Stake a minimum of 1 STX to join the network
- Maintain active status for data submission
- Submit readings within acceptable deviation ranges
- Build trustworthiness through consistent reporting

### Farmlands
Agricultural plots or fields identified by unique codes. Administrators manage which farmlands are registered for monitoring.

### Data Analytics
Soil health information including:
- Nutrient levels, moisture, pH, etc.
- Accuracy/precision metrics
- Timestamp and measurement frequency
- Trust scores based on multiple sensor inputs

## Contract Functions

### Public Functions

#### `register-sensor()`
Join the SoilSense network as a soil monitoring sensor.

**Requirements:**
- Minimum 1 STX balance for staking
- Must not be already registered
- Network must be enabled

#### `unregister-sensor()`
Leave the network and withdraw your staked tokens.

**Requirements:**
- Must be a registered active sensor
- Network must be enabled

#### `submit-data(farmland, data-value, accuracy)`
Submit soil health data for a specific farmland.

**Parameters:**
- `farmland`: Unique farmland identifier (max 32 characters)
- `data-value`: The soil measurement value
- `accuracy`: Number of significant digits for precision

**Requirements:**
- Must be an active registered sensor
- Farmland must be valid and registered
- Data value must be within acceptable range
- Cannot deviate more than 20% from previous measurement

### Read-Only Functions

#### `get-sensor-info(sensor)`
Retrieve detailed information about a specific sensor.

#### `get-soil-data(farmland)`
Get the latest soil data for a farmland.

#### `get-aggregated-analytics(farmland)`
Get comprehensive analytics including median, average, min, and max values.

#### `get-latest-analytics(farmland)`
Get the most recent analytics with freshness validation.

**Returns:**
- Data value and accuracy
- Timestamp
- Trust score
- Or error if data is obsolete/unavailable

#### `is-network-enabled()`
Check if the SoilSense network is currently operational.

#### `get-total-sensors()`
Get the count of registered sensors in the network.

#### `is-valid-sensor(sensor)`
Verify if a sensor is active and properly staked.

### Administrative Functions

#### `add-registered-farmland(farmland)`
Add a new farmland to the monitoring registry (Administrator only).

#### `remove-registered-farmland(farmland)`
Remove a farmland from monitoring (Administrator only).

## Error Codes

- `ERR-PERMISSION-DENIED (u400)`: Unauthorized operation
- `ERR-SENSOR-DUPLICATE (u401)`: Sensor already registered
- `ERR-SENSOR-UNAVAILABLE (u402)`: Sensor not found or disabled
- `ERR-DATA-CORRUPTED (u403)`: Invalid data value
- `ERR-OBSOLETE-DATA (u404)`: Data is stale (>24 hours)
- `ERR-STAKE-INSUFFICIENT (u405)`: Insufficient stake amount
- `ERR-SENSOR-SLEEPING (u406)`: Sensor is not active
- `ERR-DEVIATION-EXCESSIVE (u407)`: Data deviation exceeds 20%
- `ERR-FARMLAND-UNKNOWN (u408)`: Invalid farmland identifier
- `ERR-ACCURACY-INVALID (u409)`: Invalid accuracy specification

## Usage Examples

### Registering as a Sensor

```clarity
(contract-call? .soilsense register-sensor)
```

### Submitting Soil Data

```clarity
;; Submit nitrogen level of 125 ppm for Field A1
(contract-call? .soilsense submit-data "FIELD-A1" u12500 u2)
```

### Checking Soil Analytics

```clarity
;; Get latest analytics for a farmland
(contract-call? .soilsense get-latest-analytics "FIELD-A1")
```

### Viewing Sensor Performance

```clarity
;; Check sensor information
(contract-call? .soilsense get-sensor-info 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## Security & Trust Features

1. **Economic Security**: Stake-based participation discourages bad actors
2. **Deviation Detection**: Flags suspicious measurements automatically
3. **Freshness Validation**: Rejects outdated data (>24 hours old)
4. **Access Control**: Administrators manage farmland registry
5. **Input Validation**: Comprehensive parameter validation on all submissions

## Data Quality Assurance

SoilSense maintains high data quality through:
- Maximum data age of ~24 hours (144 blocks)
- 20% maximum deviation between consecutive readings
- Trustworthiness ratings for each sensor
- Multi-sensor aggregation for reliability
- Continuous monitoring of sensor activity

## Agricultural Applications

SoilSense supports various agricultural use cases:
- **Precision Farming**: Real-time soil condition monitoring
- **Nutrient Management**: Track NPK levels and adjust fertilization
- **Irrigation Optimization**: Monitor soil moisture for efficient water use
- **pH Monitoring**: Ensure optimal soil acidity for crop growth
- **Historical Tracking**: Build long-term soil health databases
- **Crop Planning**: Make data-driven planting decisions

## Integration Potential

The contract can integrate with:
- IoT soil sensors and probes
- Agricultural management systems
- Weather data oracles
- Crop yield prediction models
- Supply chain verification systems
- Carbon credit programs

## Technical Specifications

- **Blockchain**: Stacks (Bitcoin layer)
- **Language**: Clarity smart contract
- **Stake Requirement**: 1 STX minimum
- **Data Freshness**: 24-hour window
- **Precision**: Up to 18 decimal places
- **Deviation Tolerance**: 20% maximum

## Future Development

Planned enhancements include:
- Multi-parameter soil analysis (NPK, pH, moisture simultaneously)
- Reputation-based weighting for sensor data
- Seasonal analytics and trend detection
- Integration with satellite imagery
- Automated alerts for critical soil conditions
- Machine learning for anomaly detection
