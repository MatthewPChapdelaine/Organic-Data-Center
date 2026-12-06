# System architecture (concept)

## Purpose

Describe the proposed service boundary for planning. This is not a design,
vendor specification, or authorization to install biological materials.

## Logical layers

1. **Biological compute layer** — proposed biological-computing units and their
   vendor-provided life-support environment. Exact interface, supported
   workloads, power boundary, service life, and maintenance requirements remain
   to be confirmed.
2. **Laboratory operations layer** — environmental monitoring, authorized
   sample handling, inventory, maintenance records, and approved waste
   handling. Biosafety governance and institutional procedures control this
   layer.
3. **Control and telemetry layer** — local control systems, monitoring,
   time-synchronized logs, alerting, and restricted administrative access.
4. **Research access layer** — authenticated remote access, an approved SDK or
   notebook interface if supported, customer onboarding, usage controls, and
   service support.
5. **Facility layer** — electrical distribution, UPS, generator, HVAC,
   filtration, gas systems if required, fire and life safety, physical access,
   and network service.

The proposed utility, storage, backup, metering, and energy-management
architecture is described in the [Industry 5.0 power system](industry-5.0-power-system.md)
concept. Its experimental algae pathways are not assumed facility supplies.

## Boundary and trust principles

- Keep laboratory control and business/research networks segmented. The
  architecture and vendor support model must be reviewed before connectivity
  is enabled.
- Provide least-privilege access, named accounts, multifactor authentication,
  change logging, and tested backup/restore for administrative systems.
- Do not permit a customer workload to control life-support, safety, building,
  or emergency systems.
- Define permitted data types, retention, ownership, incident notification,
  and deletion before accepting external workloads.
- Use vendor-supported, documented interfaces; do not assume conventional GPU
  compatibility or general-purpose AI acceleration.
- Treat operational telemetry and research data as separate classes with
  distinct access and retention rules.

## Required design evidence

- Vendor interface and support documentation.
- Data-flow diagram, network zones, identity model, and threat review.
- Measured power and thermal envelope for each operating mode.
- Failure modes and safe-state behavior for loss of network, power, cooling,
  or vendor service.
- Service, privacy, security, and research-data terms.
