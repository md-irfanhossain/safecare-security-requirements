# SafeCare hospital security requirements

**University group project · Systems analysis and requirements engineering**

SafeCare was a proposed hospital management and monitoring system. It needed to support patient and visitor registration, access checks and emergency procedures while protecting sensitive information.

## My contribution

I worked on systems analysis and defined functional and non-functional requirements for access, privacy, monitoring and resilience. One design question connected these areas. How could staff verify access to a restricted area if the network went down during an emergency?

My work covered the requirements stage. The controls below were proposals, and this summary makes no claim that they were deployed, tested or certified as compliant.

## How operational risks shaped the requirements

| Risk | Proposed requirement | Why it matters |
| --- | --- | --- |
| A visitor enters a restricted area | Verify authorisation at entry and alert staff to unregistered attempts. The group considered RFID badges, QR codes and biometric authentication. | A registration record alone cannot establish which areas a person may enter. |
| Patient or visitor information is disclosed | Restrict access to sensitive records, define consent requirements and protect data with encryption, including TLS in transit. | Staff need access to appropriate information while the hospital meets its privacy obligations. |
| A security incident goes unnoticed | Send real-time alerts to a central monitoring function and limit location tracking to authorised purposes. | Staff need timely information to respond. Monitoring also creates privacy risks that require review. |
| A network or power outage interrupts care | Define backup, offline operation and emergency access requirements for critical functions. | Staff need a way to continue essential procedures during disruption. |

## Design questions for review

These are examples of how I would check the requirements with hospital staff before implementation.

- **Access control** — If a visitor presents a valid QR code at the wrong ward, what should the system record and who should be alerted?
- **Privacy** — Which roles need location information, for what purpose and for how long? How would the hospital demonstrate that the proposed use meets GDPR requirements?
- **Resilience** — Which checks must remain available offline, and how should staff reconcile records when connectivity returns?

## What I learned

Our group selected Structured Systems Analysis and Design (SSAD). Mapping information flows helped me separate what the system should do from the conditions it must meet. For example, verifying a visitor’s identity is one function. Deciding who may see that visitor’s details and how verification works during an outage requires separate privacy and resilience requirements.

This is my individual portfolio summary. The assessed group submission and other team members’ work are excluded.
