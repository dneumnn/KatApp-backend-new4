# Identity & Access

Identity & Access manages who or what can use KatApp and what each identity is allowed to do.

## Language

**User**:
A person who can authenticate with KatApp.
_Avoid_: Account, operator

**Device User**:
A kind of User representing a device-facing identity used by the mobile app.
_Avoid_: Device, app user, device account

**Activated User**:
A User that is allowed to authenticate and act in KatApp.
_Avoid_: Enabled user, verified user

**Role**:
A named collection of Access Rights assigned within a Tenant.
_Avoid_: Group, permission set

**Role Reference**:
A lightweight pointer to a Role assigned to a User; it does not snapshot Access Rights.
_Avoid_: Role copy, role name, copied role

**Access Right**:
A product-level grant that permits one category of action or application access.
_Avoid_: Permission, scope, endpoint permission

**Authentication Claim**:
An assertion carried by an authentication token that identifies the User.
_Avoid_: Token payload, session data
