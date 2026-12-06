# Security plan (planning baseline)

Security controls must be designed for the selected vendor, site, services,
research data, and applicable contracts. This baseline does not claim
certification or regulatory compliance.

## Security zones

1. **Facility safety and control:** building systems and any equipment
   functions whose availability affects safe operation. No customer access.
2. **Laboratory operations:** authorized operational systems and records.
3. **Administrative:** identity, finance, grants, HR, and document systems.
4. **Research service:** customer-facing access and workload interfaces.
5. **Guest / training:** internet-restricted access with no privileged routes.

Implement separation using vendor-supported controls and verify permitted
flows. Do not connect a safety-critical controller to the public internet
without a documented engineering and security review.

## Minimum controls to design

- Named accounts, multifactor authentication, least privilege, periodic
  access recertification, and timely offboarding.
- Managed, supported endpoints; encryption; patching; and configuration
  inventory.
- Centralized time-synchronized logs with protected retention.
- Approved remote access, session recording where appropriate, and emergency
  revocation.
- Tested backup, restore, and incident communications.
- Vendor security review and documented vulnerability/notification terms.
- Customer separation, data deletion evidence, and acceptable-use enforcement.

## Governance

Assign a security owner and escalation authority before any customer data or
remote access is enabled. Reassess after significant architecture, vendor, or
service changes.
