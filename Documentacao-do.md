# 📙 NORI Module Manual

## 1. Introduction

* Purpose of the NORI module
* Role within the ns-3 + 5G-LENA + O-RAN stack
* Key features:

  * E2 interface support
  * Compatibility with Near-RT RIC
  * Support for KPM and RAN Control SMs
  * Modular design (no ns-3 core modifications)

---

## 2. Getting Started

* Minimum system requirements
* Dependencies
* How to install and integrate with:

  * ns-3 (v3.42)
  * 5G-LENA
  * E2Sim
* Reference to blueprint if user wants pre-configured setup

---

## 3. Module Structure

* File/folder layout

```text
nori/
├── model/               # Core implementation of E2 agent logic
├── helper/              # Integration with ns-3 helpers
├── test/                # Test cases
├── examples/            # Usage examples
└── README.md
```

* Summary of key classes and their roles

  * `NoriAgentEntity`
  * `E2SmKpmHelper`
  * `E2SmRcControlHelper`

---

## 4. Integration with ns-3 and 5G-LENA


## 5. E2 Protocol Stack

---

## 6. Supported Service Models

### 6.1 KPM (Key Performance Measurement)

### 6.2 RAN Control

---

## 7. How to Use the Module

---

## 8. Developing New Scenarios

---

## 9. Extending the Module

---

## 10. Testing & Logging


---

## 11. References

---
