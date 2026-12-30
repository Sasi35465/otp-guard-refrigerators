# otp-guard-refrigerators
Offline fail-open hardware security gate &amp; 2D WebCrypto simulation protecting commercial refrigerators, freezers, and cold rooms from remote attacks (v0.4).
# OTP Guard — Hardware Security Gate for Refrigeration Controllers

**Version:** Proposal, SRS & Interactive Simulation v0.4 (Draft for Review)  
**Author:** Sasindu Suneth Peiris ([GitHub: Sasi35465](https://github.com/Sasi35465))  
**Status:** Open for architectural review, prototyping, and feedback  
**Standards Reference:** IEC 62443, NIST SP 800-82r3, GDP/GMP (where applicable)

---

## 1. Executive Summary

Commercial freezers, cold rooms, and pharmaceutical storage units increasingly rely on networked monitoring for temperature tracking and compliance. However, connecting refrigeration controllers to IT networks or cloud dashboards exposes them to **remote attacks**—including unauthorized setpoint changes, alarm suppression, defrost/compressor tampering, and persistent control.

**OTP Guard** is an offline, fail-safe hardware security gate placed between refrigeration controllers and network-facing monitoring infrastructure. It operates on one core principle: **assume the cloud, dashboard, and network will be compromised**. Protection comes from architecture—removing the remote write path entirely—rather than relying solely on passwords or VPNs.

---

## 2. Live Interactive Simulation (v0.4)

This repository includes a self-contained browser simulation (`index.html`) powered by **WebCrypto** and **Anime.js** demonstrating the full security model across three units (`WC-1` Walk-in freezer, `CR-2` Cold room chiller, and `RF-3` Large reach-in fridge).

> **Important:** Because the simulation uses `WebCrypto` (`crypto.subtle`), host it on **GitHub Pages** (`https://`) or run it on `localhost` rather than opening it directly via `file://`.

### What the Simulation Demonstrates
* **One-Way Telemetry vs. Blocked Cloud Writes:** Read-only temperature frames travel across a hardware data diode boundary; remote `+10 °C` write attempts bounce off the diode even when the cloud session is compromised.
* **Per-Unit Isolation:** Each unit maintains its own key, monotonic counter (`devCtr`), allowed temperature range (`min`–`max`), failure count, and lockout state.
* **Command-Bound Challenge-Response (`HMAC-SHA256`):** Dynamic truncation (RFC 4226) generates 6-digit codes bound to `unit.id | counter | action | value`. Replayed codes and bind-swap attacks are rejected.
* **Fail-Open Cooling & Thermal Physics:** Compressor hysteresis, door-open heat leak, and high-temperature alarms continue operating even if OTP Guard loses power.
* **Exponential Backoff & Lockout:** Failed attempts trigger increasing backoff delays (`2^fails`, capped at 300 s); 10 consecutive failures trigger a non-volatile lockout requiring local administrator reset.
* **Tamper-Evident Audit Log (`SHA-256`):** Serialized hash-chained log entries detect any in-place modification immediately upon verification.

---

## 3. Problem Statement & Threat Model

| ID | Threat Actor | Capability | Primary Target |
| :--- | :--- | :--- | :--- |
| **T1** | External attacker | Internet scanning, exploiting public services | Remote access endpoints, VPN, cloud dashboard |
| **T2** | IT network foothold | Lateral movement, ARP/DNS spoofing, credential reuse | Monitoring gateway, controller network |
| **T3** | Compromised cloud account | Valid session tokens, API abuse | Write commands sent via monitoring path |
| **T4** | Malicious/compromised insider | Valid remote credentials | Setpoint changes, alarm suppression |
| **T5** | Malware on workstation | Replays or forges commands | Controller configuration |
| **T6** | Replay attacker | Captures valid traffic or codes | Re-sending old authorizations or commands |
| **T7** | Supply-chain attacker | Malicious firmware or hardware implant | OTP Guard device itself |

**Key Assumption:** Threats T1–T6 are assumed to reach the monitoring network. No inbound network traffic is ever trusted to write to a controller.

---

## 4. Architecture & Physical Wiring (Fail-Open Topology)

```text
[ Refrigeration Units: WC-1 / CR-2 / RF-3 ]
       │  (Independent Fail-Open Cooling & High-Temp Alarms)
       │  (Compressor, Thermostat, Overload & Pressure Interlocks stay untouched)
       │
       ├──► RS-485 (Modbus RTU) / Ethernet (Modbus TCP) / Sensor Read-Tap
       │
       ▼
[ OTP Guard Core ] ◄── Physical Local Interface (Keypad / Display)
       │               • Per-unit key (Slave ID 1, 2, 3...)
       │               • Monotonic counter & lockout state
       │               • Command-bound HMAC-SHA256 & SHA-256 audit log
       ▼
  ═══[ 1-Way Hardware Data Diode ]═══ (Blocks all reverse write traffic)
       │
       ▼
[ Monitoring Relay ] ──► Outbound TLS 1.3 (Cert Pinning) / Alerts
       │
       ▼
[ Cloud / Dashboard ] (Treated as Untrusted — Read-Only)
```

### Physical Installation & Unit Assignment
1. **Compatible Equipment:** Designed for **digital/PLC/Modbus/IoT commercial refrigeration controllers** (walk-in freezers, cold rooms, pharma fridges)—not mechanical-thermostat household fridges.
2. **Fail-Open Wiring:** OTP Guard never switches compressor power. Existing safety interlocks and alarms remain directly in the controller.
3. **Read-Only Tap:** Telemetry is read via RS-485/Ethernet/sensor tap and pushed through a hardware data diode (or unidirectional optical isolator / RS-485 receiver with `DE/RE` disabled).
4. **Local Gated Control:** Setpoint/alarm changes occur only after local command-bound OTP verification via a short-lived gated write line.
5. **Multi-Unit Addressing:** Each controller gets a unique bus address (e.g., `WC-1` = Slave ID 1, `CR-2` = Slave ID 2, `RF-3` = Slave ID 3), its own unique key, counter, and safe temperature bounds (`min`–`max`).
6. **Pre-Handover Tests:**
   * **Power-Off Test:** Cut power to OTP Guard and verify cooling and alarms continue uninterrupted.
   * **Manual Bypass:** Maintain a mechanical/manual override path for emergencies.
   * **Enclosure:** Use an IP65 sealed enclosure with tamper switch in damp cold-room environments.

---

## 5. Scope

### In Scope
* Hardware gate between refrigeration controllers and network-facing components.
* Read-only remote monitoring (temperature, setpoints, alarms, security events).
* Local offline, command-bound authorization with strict input range validation.
* Tamper-evident `SHA-256` hash-chained audit logging.
* Deployment-level physical protections (enclosure tamper switch, disabled debug ports, signed firmware).

### Out of Scope
* Replacement of the refrigeration PLC or controller.
* Safety interlocks, pressure relief, or emergency shutdown logic (retained in existing equipment).
* Cloud dashboard security (treated as untrusted).
* Invasive laboratory attacks (IC decapping, side-channel power analysis, microprobing, fault injection).

---

## 6. Core Security & Safety Requirements

### Network & Access Control
* **SR-01:** Hardware-enforced unidirectional monitoring output from OTP Guard core to the monitoring relay.
* **SR-02:** No network protocol, port, or message can write to a controller register, setpoint, or configuration.
* **SR-03:** Default-closed posture; no inbound TCP/UDP connections accepted on the OTP Guard core.
* **SR-04 / SR-05:** Monitoring and control networks segmented by VLAN/firewall; outbound telemetry from the monitoring relay uses TLS 1.3 with certificate pinning.

### Local Authorization & Anti-Replay
* **SR-10 / SR-15:** Every privileged operation (`SET_SETPOINT`, `SET_ALARM`) requires physical local authorization. Remote authorization is prohibited.
* **SR-11 / SR-13:** Challenge-response / command-bound MAC (`HMAC-SHA256`) bound to unit ID, counter, action, and value. Out-of-range values are rejected even with a valid code.
* **SR-12:** Single-use enforcement; consumed codes and stale counters are permanently rejected.
* **SR-14:** Exponential backoff on repeated failures; hard lockout after **10 consecutive failed attempts** until local administrator reset.
* **SR-30 / SR-31 / SR-32:** Monotonic non-volatile counters survive power loss. RTC (`DS3231`) is used only for log timestamping, never for authorization validity.

### Safety (Fail-Safe)
* **SF-01 / SF-01a:** Cooling and existing alarms continue normally if OTP Guard fails, reboots, loses power, or is removed.
* **SF-02 / SF-03 / SF-04:** Cooling never depends on OTP authentication.
* **SF-05:** Emergency local override remains mechanical or independently certified—never a software bypass.

---

## 7. Target Hardware Baseline (v1 Pilot)

| Component | Target Specification / Baseline |
| :--- | :--- |
| **MCU** | Industrial-temp MCU (`-30 °C to +50 °C`) with secure boot & flash encryption |
| **Secure Element** | ATECC608B or OPTIGA Trust M (non-extractable keys, hardware RNG, monotonic counter) |
| **RTC** | DS3231 (battery-backed, log timestamping only) |
| **Local Interface** | Sealed physical keypad / optional NFC reader (user ID only) + local confirmation display |
| **Capacity** | 1–4 refrigeration controllers per OTP Guard unit (v1 default) |

---

## 8. Disclaimer (Teaching Simulation)

The included browser simulation (`index.html`) is strictly for **educational and architectural review purposes**. Demo keys are visible in the client-side source code, so authorization inside the browser protects nothing and this is **not** a certified production device. Real deployments must store keys in a hardware secure element, protect logs in tamper-evident storage, and undergo independent refrigeration safety (FMEA) and penetration testing.

---

## 9. Roadmap

- [ ] **Phase 1 — Review & FMEA:** Validate threat model and fail-safe wiring with a refrigeration engineer.
- [ ] **Phase 2 — Hardware Selection:** Finalize MCU and secure element confirming SR-21 through SR-53 support.
- [ ] **Phase 3 — Embedded PoC:** Port per-unit command-bound MAC authorization, monotonic counters, and hash-chained logs to target hardware.
- [ ] **Phase 4 — Security Testing:** Penetration test the monitoring relay/diode boundary and verify power-cut resilience before any field pilot.

---

## 10. License & Intellectual Property

Copyright © 2026 **Sasindu Suneth Peiris**. All rights reserved.  
This repository contains an architectural proposal, requirements specification, and browser simulation shared for review and discussion. Commercial deployment, reproduction, or derivative hardware designs require written permission.
