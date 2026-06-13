# Enterprise Identity & Access Management (IAM) Security Lab

## 📌 Project Overview
This hands-on technical project demonstrates the implementation of a Zero-Trust identity framework using **Microsoft Entra ID (Azure AD)**. The environment mimics a real-world enterprise infrastructure by separating testing directories, managing administrative user lifecycles, establishing strict Role-Based Access Control (RBAC), and deploying fine-grained Conditional Access Policies to protect privileged groups.

---

## 🛠️ Infrastructure Core Components
* **Dedicated Corporate Tenant:** Provisioned an isolated enterprise tenant environment (`EmmanuelTech7`) to act as the corporate identity perimeter.
* **Privileged Security Groups:** Configured and populated the `IT Support Tier1` security group to handle targeted administration.
* **Granular RBAC Mapping:** Assigned delegated `Helpdesk Administrator` directory roles to technical personnel accounts to enforce the principle of least privilege.
* **Zero-Trust Token Interception:** Designed and enforced a rigid Conditional Access Policy requiring modern Multi-Factor Authentication (MFA) for administrative tiers.

---

## 🚦 Phase-by-Phase Verification & Screenshots

### Phase 1: User Lifecycle & Directory Structure
* **Action:** Onboarded technical staff (`Joe James`) into the directory and systematically mapped them to the core IT security group. 
* **Role Assignment:** Configured privileged group authorization properties.
* **Proof of Deployment:**
  > <img width="956" height="444" alt="image" src="https://github.com/user-attachments/assets/a3da4138-5ff7-4483-af78-ed1a1eff8bf6" />
  <img width="470" height="440" alt="image" src="https://github.com/user-attachments/assets/0eb0cf3b-0384-4378-9884-0c4fe5fe646e" />



### Phase 2: Disabling Default Security Configurations
* **Action:** Deactivated global Azure Security Defaults to unlock granular enterprise control layers, clearing the directory baseline for customized access logic.
* **Proof of Deployment:**
  > <img width="952" height="470" alt="image" src="https://github.com/user-attachments/assets/46621f31-e39c-4c64-ae7c-43bf3e38ee2b" />


### Phase 3: Conditional Access & SSPR Enforcement
* **Action:** Configured Self-Service Password Reset (SSPR) protections and built the `Enforce-MFA-For-IT-Support` policy. The policy logic intercepts authorization token requests across **All Cloud Resources** for target group members.
* **Proof of Deployment:**
  > <img width="953" height="440" alt="image" src="https://github.com/user-attachments/assets/26958c57-4b4d-4da2-8d66-1819c5ba3bd7" />


### Phase 4: Final Security Gateway Validation (Success)
* **Action:** Executed an end-to-end authentication test via an isolated incognito browser session using the managed user identity.
* **Outcome:** The Entra ID security gateway successfully intercepted the login, enforced the custom MFA challenge, and flagged the verified session with an official security padlock token overlay.
* **Proof of Deployment:**
  > <img width="950" height="468" alt="image" src="https://github.com/user-attachments/assets/1b5b3000-2a35-4aa6-afa0-5df4f9943b2e" />

