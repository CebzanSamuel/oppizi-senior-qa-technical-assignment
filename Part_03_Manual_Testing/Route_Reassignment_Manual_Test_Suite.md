# Route Conflict Detection and Reassignment Auditing – Manual Test Suite

## 1. Objective

The objective of this test suite is to verify that route reassignment works correctly and respects the business rules defined in the technical assignment.

The testing covers:

- Reassignment eligibility before a campaign starts.
- Detection of overlapping routes.
- Compatibility between route location types and agent eligibility.
- Audit logging of successful reassignments.
- Confirmation emails sent to both agents.
- The 24-hour lock applied after a successful reassignment.
- User permissions and authorization.
- Data integrity, persistence, and concurrent reassignment attempts.
- Error handling when audit or email services are unavailable.

The test cases include functional, negative, boundary, permission, and data-integrity scenarios.

---

## 2. Assumptions and Open Questions

The following assumptions are used because some implementation details are not specified in the requirements.

| ID | Assumption / Open Question |
|---|---|
| A-01 | A route can only be reassigned before the campaign's official start date and time. |
| A-02 | A route ending exactly when another route begins is not considered an overlap. |
| A-03 | A route starting exactly when another route ends is not considered an overlap. |
| A-04 | Indoor routes can only be assigned to agents eligible for indoor activities, and outdoor routes to agents eligible for outdoor activities. |
| A-05 | The 24-hour lock starts immediately after a successful reassignment. |
| A-06 | Once the 24-hour lock expires, the route can be modified again if all other business rules are satisfied. |
| A-07 | A successful reassignment must create an audit record containing the route ID, previous agent, new agent, acting user, timestamp, and reassignment result. |
| A-08 | Both the previous and the new agent should receive a confirmation email after a successful reassignment. |
| A-09 | If email delivery fails, the reassignment should remain successful, while the notification failure should be identifiable and retryable. |
| A-10 | If audit logging fails, a reassignment should not be considered fully successful unless a reliable alternative mechanism guarantees that the audit event will be recorded. |
| A-11 | The exact timezone and cutoff rules for the campaign start date should be confirmed. |
| A-12 | Agent inactivity or unavailability should prevent reassignment, assuming the application supports agent status validation. |
| A-13 | Reassigning a route to the agent who is already assigned should not create an unnecessary duplicate assignment or audit event. The expected UI response should be confirmed. |

---

## 3. Functional Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| TC-01 | Successfully reassign a route to an eligible agent before the campaign starts. | Reassignment succeeds and the new agent becomes assigned to the route. |
| TC-02 | Reassign a route to an agent who has no overlapping routes. | Reassignment succeeds and the receiving agent has the route assigned. |
| TC-03 | Reassign an indoor route to an agent eligible for indoor activities. | Reassignment succeeds. |
| TC-04 | Reassign an outdoor route to an agent eligible for outdoor activities. | Reassignment succeeds. |
| TC-05 | Reassign a route to an agent whose existing route ends 15 minutes before the new route begins. | Reassignment succeeds because there is no overlapping schedule. |
| TC-06 | Verify the audit record after a successful reassignment. | An audit record is created with the correct route ID, previous agent, new agent, acting user, timestamp, and result. |
| TC-07 | Verify confirmation emails after a successful reassignment. | Both the previous and the new agent receive a confirmation email containing the correct reassignment details. |
| TC-08 | Attempt to modify a reassigned route during the 24-hour lock period. | The modification is rejected and the existing assignment remains unchanged. |
| TC-09 | Modify a reassigned route after the 24-hour lock expires. | The modification is allowed if all other business rules are satisfied. |

---

## 4. Negative Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| TC-10 | Attempt to reassign a route after the campaign has started. | Reassignment is rejected and the original assignment remains unchanged. |
| TC-11 | Attempt to reassign a route on the campaign start date after the official start time. | Reassignment is rejected. |
| TC-12 | Reassign a route to an agent who already has an overlapping route in another campaign. | Reassignment is rejected and the original assignment remains unchanged. |
| TC-13 | Reassign an indoor route to an agent eligible only for outdoor activities. | Reassignment is rejected due to location-type incompatibility. |
| TC-14 | Reassign an outdoor route to an agent eligible only for indoor activities. | Reassignment is rejected due to location-type incompatibility. |
| TC-15 | Attempt another reassignment while the route is under the 24-hour lock. | The reassignment is rejected and the existing assignment remains unchanged. |
| TC-16 | Attempt to reassign a route using a user without the required permissions. | Access is denied and no reassignment is performed. |
| TC-17 | Attempt to reassign a route to an inactive or unavailable agent. | Reassignment is rejected, assuming agent status is a business-rule restriction. |
| TC-18 | Attempt to reassign a route to the agent who is already assigned to it. | No duplicate assignment or unnecessary audit event is created. The application should display an appropriate message or handle the request as a no-op. |

---

## 5. Boundary and Edge Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| TC-19 | The receiving agent has an existing route that ends exactly when the reassigned route begins. | Reassignment succeeds because the schedules do not overlap. |
| TC-20 | The receiving agent has an existing route that starts exactly when the reassigned route ends. | Reassignment succeeds because the schedules do not overlap. |
| TC-21 | The receiving agent has an existing route that overlaps the reassigned route by one minute. | Reassignment is rejected. |
| TC-22 | Attempt to reassign a route one second before the campaign officially starts. | Reassignment succeeds if all other business rules are satisfied. |
| TC-23 | Attempt to reassign a route at the exact campaign start timestamp. | Reassignment is rejected. |
| TC-24 | Attempt to modify a reassigned route exactly 24 hours after the successful reassignment. | The lock has expired and modification is allowed if all other business rules are satisfied. |
| TC-25 | Two authorized administrators attempt to reassign the same route to different agents at approximately the same time. | Only one reassignment succeeds. The system prevents conflicting assignments and preserves data consistency. |

---

## 6. Audit and Notification Failure Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| TC-26 | Attempt a reassignment while the audit service is unavailable. | The system does not report a fully successful reassignment without a durable audit record. The operation is rejected or safely rolled back, unless a reliable retry mechanism guarantees audit persistence. |
| TC-27 | The email service becomes unavailable after a successful reassignment. | The reassignment and audit record remain intact. The email delivery failure is identifiable and can be retried. |
| TC-28 | Only one of the two confirmation emails is delivered. | The successful reassignment remains unchanged. The missing notification is identifiable and can be retried without creating another reassignment. |
| TC-29 | A reassignment attempt is rejected because of an overlapping route. | No successful-reassignment audit event or confirmation emails are generated. A separate failed-attempt or security log may be recorded if supported. |

---

## 7. Data Integrity and Persistence Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| TC-30 | Refresh the application after a successful reassignment. | The new agent remains assigned to the route and the assignment is correctly displayed. |
| TC-31 | Open the same route in a second browser session after reassignment. | The second session displays the updated assignment and the 24-hour lock status. |
| TC-32 | Submit the same reassignment request twice, for example through a repeated submission or duplicate request. | The system does not create duplicate assignments or duplicate successful-reassignment audit records. |
| TC-33 | Attempt reassignment using missing or invalid route or agent information. | The application returns an appropriate validation error and no data is modified. |

---

## 8. Test Data

### 8.1 Test Data Definitions

The following test data is proposed to cover the main reassignment scenarios. The names and IDs are illustrative and should be replaced with actual test-environment data.

| Test Data ID | Campaign | Route ID | Current Agent | Receiving Agent | Schedule | Location Type | Additional Conditions |
|---|---|---|---|---|---|---|---|
| TD-01 | Campaign Alpha | R-1001 | Agent A | Agent B | 10:00–12:00 | Indoor | Agent B has no overlapping routes and is eligible for indoor activities. |
| TD-02 | Campaign Alpha | R-1002 | Agent A | Agent C | 10:00–12:00 | Outdoor | Agent C has no overlapping routes and is eligible for outdoor activities. |
| TD-03 | Campaign Alpha | R-1003 | Agent A | Agent D | 10:00–12:00 | Indoor | Agent D already has another route scheduled from 11:00–13:00 in Campaign Beta. |
| TD-04 | Campaign Alpha | R-1004 | Agent A | Agent E | 10:00–12:00 | Indoor | Agent E is eligible for outdoor activities only. |
| TD-05 | Campaign Beta | R-1005 | Agent B | Agent C | 14:00–16:00 | Outdoor | Campaign has already started. |
| TD-06 | Campaign Gamma | R-1006 | Agent C | Agent D | 10:00–11:00 | Indoor | Agent D has an existing route ending exactly at 10:00. |
| TD-07 | Campaign Gamma | R-1007 | Agent C | Agent D | 10:00–12:00 | Indoor | Agent D has an existing route starting exactly at 12:00. |
| TD-08 | Campaign Delta | R-1008 | Agent D | Agent E | 11:00–13:00 | Outdoor | Agent E has an existing route scheduled from 10:00–11:01, creating a one-minute overlap. |
| TD-09 | Campaign Epsilon | R-1009 | Agent A | Agent B | 15:00–17:00 | Indoor | Used for 24-hour lock testing. Record the timestamp of the initial successful reassignment to test the exact 24-hour boundary. |
| TD-10 | Campaign Zeta | R-1010 | Agent B | Agent C | 08:00–10:00 | Outdoor | Used for permission testing with an unauthorized account. |

### 8.2 Additional Test Data Requirements

Some test cases require specific system conditions or additional records.

| Test Data ID | Required Setup | Used For |
|---|---|---|
| TD-11 | An inactive agent who is otherwise eligible for the route and has no overlapping schedule. | TC-17 |
| TD-12 | A route where the selected receiving agent is already the currently assigned agent. | TC-18 |
| TD-13 | A campaign with a known official start timestamp and timezone. | TC-11, TC-22, TC-23 |
| TD-14 | Two authorized administrators with access to reassign the same route. | TC-25 |
| TD-15 | A test environment where the audit service can be made unavailable or its failure simulated. | TC-26 |
| TD-16 | A test environment where email delivery can be disabled, intercepted, or simulated to fail for one or both recipients. | TC-27, TC-28 |
| TD-17 | A route and agent record that can be submitted with missing or invalid values. | TC