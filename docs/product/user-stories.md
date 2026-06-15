# MetaForge User Stories

## Operator Stories

### Onboarding

- As an operator, I want to install MetaForge with Docker Compose so that I can run the panel without manual dependency hunting.
- As an operator, I want to create the first admin account on setup so that the panel is not left open.
- As an operator, I want enrollment tokens for nodes so that agents can join without opening inbound management ports.

### Node Management

- As an operator, I want to see which nodes are online so that I know infrastructure health at a glance.
- As an operator, I want to deploy a config revision to a node so that listener changes go live safely.
- As an operator, I want automatic rollback when health checks fail so that a bad config does not take the node offline permanently.
- As an operator, I want to manually rollback to a previous revision so that I can recover from subtle issues.

### User Management

- As an operator, I want to create client accounts with expiry and traffic limits so that I can sell or allocate access.
- As an operator, I want to rotate a subscription token so that a leaked URL stops working.
- As an operator, I want to revoke a single device so that I do not have to disable the entire user.

### Subscriptions

- As an operator, I want a separate subscription domain so that public traffic never hits admin APIs.
- As an operator, I want to preview generated subscription YAML so that I know what clients receive.

### Security & Compliance

- As an operator, I want an audit log of admin actions so that I can investigate incidents.
- As an operator, I want RBAC so that junior staff cannot change system settings.

### Updates

- As an operator, I want to see available updates with changelog so that I can plan maintenance.
- As an operator, I want admin approval before production updates so that changes are not forced silently.

## End User Stories

### Subscription Access

- As an end user, I want to open my subscription URL and import into Mihomo/Clash so that I can connect without manual config editing.
- As an end user, I want to see my expiry and traffic usage so that I know when to renew.
- As an end user, I want a QR code so that I can import on mobile clients.

### Device Limits

- As an end user, I want my devices auto-registered up to the limit so that setup is frictionless.
- As an end user, I want a clear message when device limit is reached so that I know to revoke an old device or contact support.

### Account States

- As an end user with an expired account, I want a clear expired page without sensitive details so that I understand why config is unavailable.

## System Stories

- As the system, I want to store desired state in the database so that nodes are not the source of truth.
- As the system, I want immutable config revisions so that every deployment is auditable.
- As the node agent, I want to initiate outbound connections so that firewalls do not require inbound management ports.

## Non-Stories (Out of Scope for MVP)

- As an operator, I want Stripe billing — **not MVP**
- As an end user, I want a native mobile app — **not MVP**
- As an operator, I want Kubernetes Helm charts — **not MVP**
