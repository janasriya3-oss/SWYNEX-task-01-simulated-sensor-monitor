# 🔧 TASK 1 – DEFINE INTERFACES: SIMULATED SENSOR MONITOR

**Swynex Technologies | Embedded Systems Internship**

---

## 📌 PROJECT OVERVIEW

The Simulated Sensor Monitor is an interface definition project developed as part of Task 1 of my Embedded Systems Internship at Swynex Technologies.

The main objective of this project is to define and document interfaces for a simulated sensor monitoring system. It focuses on identifying sensor types, specifying data fields, defining measurement units, and establishing input validation rules to ensure structured and consistent sensor data.

This project uses sample sensor datasets to understand how sensor information can be represented, organized, and validated before being used in a monitoring application.

---

## 🎯 PROJECT OBJECTIVES

The primary objectives of this task are:

- Define interfaces for virtual sensors.
- Identify and document sensor data fields.
- Specify appropriate data types and measurement units.
- Establish input validation rules.
- Identify missing and invalid sensor records.
- Prepare interface specification documentation.
- Validate sample inputs using test cases.
- Maintain organized and reproducible project files.

---

## 📡 SENSOR INTERFACES

This project covers three virtual sensor types.

### 1. Voltage Sensor

- **Sensor Name:** Voltage
- **Data Type:** Numeric
- **Unit:** Volts (V)
- **Purpose:** Represents simulated voltage measurements.

### 2. Current Sensor

- **Sensor Name:** Current
- **Data Type:** Numeric
- **Unit:** Amperes (A)
- **Purpose:** Represents simulated current measurements.

### 3. Temperature Sensor

- **Sensor Name:** Temperature
- **Data Type:** Numeric
- **Unit:** Degrees Celsius (°C)
- **Purpose:** Represents simulated temperature measurements.

**Note:** The measurement units above are documented interface assumptions. They are not confirmed physical sensor specifications.

---

## 📊 INPUT DATASET

The project uses a sample CSV dataset named **"practice-data.csv".**

The dataset contains 24 sample records and six data fields.

| Field | Description |
|---|---|
| sample_id | Unique sample identification |
| timestamp | Date and time of the sample |
| sensor | Sensor category |
| value | Sensor measurement |
| threshold | Comparison threshold |
| status | Record status |

The dataset provides sample records for voltage, current, and temperature sensors.

---

## ⚙️ INTERFACE DEFINITION

The interface specification defines how sensor records should be represented.

Each sensor record contains:

1. Sample identification
2. Timestamp
3. Sensor category
4. Measurement value
5. Threshold value
6. Record status

The interface uses structured fields to maintain consistency between input data and the monitoring system.

---

## ✅ DATA VALIDATION

Input validation is an important part of this project.

The following validation rules are defined:

- Sample ID must not be empty.
- Timestamp must follow the documented date-time format.
- Sensor type must be supported.
- Measurement value must be numeric.
- Threshold must be numeric.
- Measurement values and thresholds must be non-negative.
- Status must follow the allowed status values.

Invalid or incomplete records should be identified instead of silently modifying the original data.

---

## 🧪 VALIDATION TEST CASES

Three validation scenarios are defined for checking the interface.

### TEST CASE 01 – NORMAL INPUT

**Objective:** Verify that a valid sensor record is accepted.

**Expected Result:** The record should pass the defined validation checks.

### TEST CASE 02 – MISSING INPUT

**Objective:** Verify that missing required information is detected.

**Expected Result:** The record should be flagged as invalid due to missing information.

### TEST CASE 03 – INVALID SENSOR TYPE

**Objective:** Verify that unsupported sensor categories are rejected.

**Expected Result:** The record should fail validation because the sensor type is not supported.

The validation template is used to document the test cases and their observed results.

---

## 🔄 PROJECT WORKFLOW

The project follows the workflow below:

1. Collect the provided sample input files.
2. Examine the sensor dataset and data dictionary.
3. Identify the available sensor categories.
4. Define sensor interface fields and data types.
5. Document measurement units and assumptions.
6. Establish input validation rules.
7. Prepare the working dataset.
8. Define and perform validation test cases.
9. Record validation outcomes.
10. Prepare the final interface specification and project documentation.

---

## 🛠️ TOOLS AND TECHNOLOGIES

- **Microsoft Excel** – Dataset inspection and CSV handling.
- **CSV** – Structured sensor data storage.
- **JSON** – Sample structured input.
- **Markdown** – Project documentation.
- **GitHub** – Version control and project submission.

---

## 📋 INTERFACE SPECIFICATION SUMMARY

The following table summarizes the interface requirements defined for the simulated sensor monitoring system.

| Sensor Type | Data Type | Measurement Unit | Purpose |
|---|---|---|---|
| Voltage | Numeric | Volts (V) | Voltage measurement |
| Current | Numeric | Amperes (A) | Current measurement |
| Temperature | Numeric | Degrees Celsius (°C) | Temperature measurement |

**Common Interface Fields:**

- Sample ID – Identifies each sensor record.
- Timestamp – Stores the date and time of measurement.
- Sensor – Identifies the sensor category.
- Value – Stores the measured value.
- Threshold – Defines the comparison value.
- Status – Represents the record status.

The interface specification ensures that all sensor records follow a consistent data representation format.

---

## 📈 EXPECTED PROJECT OUTCOMES

After completing this task, the project provides:

- A documented interface specification for three virtual sensor types.
- Structured sensor data field definitions.
- Documented measurement units and assumptions.
- Input validation rules.
- Three defined validation scenarios.
- Organized working files and supporting documentation.

---

## ⚠️ LIMITATIONS

- This project uses simulated sensor data.
- No physical hardware sensors are connected.
- No real-time sensor measurements are collected.
- Physical operating limits are not established by the provided sample data.
- The documented units are interface assumptions.

---

## 🚀 CONCLUSION

Task 1 helped me understand the importance of defining structured interfaces in an embedded systems environment.

Through this project, I worked on sensor data representation, interface documentation, measurement unit mapping, and input validation.

This task provided practical exposure to organizing sensor information and establishing validation requirements for a simulated sensor monitoring application.

---

## 👨‍💻 INTERNSHIP INFORMATION

**Organization:** Swynex Technologies

**Internship Domain:** Embedded Systems

**Task:** Task 1 – Define Interfaces

**Project:** Simulated Sensor Monitor

**Status:** Project Documentation Prepared

---

**Developed as part of my Embedded Systems Internship at Swynex Technologies.**
