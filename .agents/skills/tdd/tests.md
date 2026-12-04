# Good and Bad Tests

## Good tests

Test observable behavior through the public interface or the actual low-level security/resource boundary under review.

Characteristics:
- describes what the caller/user can observe;
- survives unrelated internal refactoring;
- uses independent expected values;
- can actually fail for the claimed defect;
- preserves explicit unavailable, denied, conflict, partial, and unknown states where the contract requires them.

## Bad tests

Avoid:
- mocking internal collaborators merely to assert call order;
- private-method tests with no externally meaningful contract;
- recomputing the expected result with the same algorithm as production code;
- bypassing the intended interface without a boundary-specific reason;
- assertions so broad that the wrong behavior still passes.

For Musubi, tests should also catch authority collapse: retained knowledge must not masquerade as native truth, and successful retrieval must not imply authorization.
