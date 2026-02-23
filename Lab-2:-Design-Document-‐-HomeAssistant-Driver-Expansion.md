
# Expanding VOLTTRON Home Assistant Driver Write Capabilities: Fan Domain Support


# Background

VOLTTRON is an open-source, agent-based platform sponsored by the Department of Energy, designed to integrate data and devices for building energy management. The Home Assistant Driver serves as a bridge to various smart home entities. Currently, the driver provides a generic read-path for all entities but uses a domain-specific, hard-coded architecture for write-access, restricted to lights, thermostats, and input booleans (see Summary Table below).


## Summary of Current Capabilities


<table>
  <tr>
   <td>Capability Area
   </td>
   <td>Current Status
   </td>
   <td>Note
   </td>
  </tr>
  <tr>
   <td>Read data from Home Assistant entities
   </td>
   <td>Supported
   </td>
   <td>Generic read path via /api/states/{entity}
   </td>
  </tr>
  <tr>
   <td>Write control for lights
   </td>
   <td>Supported
   </td>
   <td>Physical device domain
   </td>
  </tr>
  <tr>
   <td>Write control for thermostats (climate)
   </td>
   <td>Supported
   </td>
   <td>Physical device domain
   </td>
  </tr>
  <tr>
   <td>Write control for input_boolean
   </td>
   <td>Supported in code
   </td>
   <td>Helper domain (virtual toggle), not a physical device type
   </td>
  </tr>
  <tr>
   <td>Write control for other domains (fan, cover, lock, etc.)
   </td>
   <td>Not supported yet
   </td>
   <td>Future expansion target
   </td>
  </tr>
  <tr>
   <td>Docs aligned with current code
   </td>
   <td>Partially out-of-date
   </td>
   <td>Docs omit input_boolean write support
   </td>
  </tr>
  <tr>
   <td>Test coverage breadth
   </td>
   <td>Basic / narrow
   </td>
   <td>Mostly helper-toggle flow
   </td>
  </tr>
</table>



# Problem Statement


## Current Workflow

Consider the example of a light entity. The existing Home Assistant driver manages lights through three primary functions: get_point for on-demand reads, _scrape_all for periodic reads, and _set_point for controlling writes. While this implementation is functional, the logic for handling write operations is specific to the light domain and is hard-coded within a conditional chain. This structure presents a difficulty for expanding the system to support new domains.


### Write for Light

<img width="512" height="142" alt="pic1" src="https://github.com/user-attachments/assets/4d986199-0c69-41cf-8a5f-5cc287cea773" />

### Current API Service Call Design

The current workflow defines how points are read and written, but write operations also depend on an API call layer that translates driver actions into Home Assistant service requests. In the current implementation, Home Assistant service calls are partly centralized but still distributed across multiple domain-specific helper methods. Most methods build URLs and headers locally and then call `_post_method`, while some paths (such as `set_input_boolean`) make direct `requests.post` calls and handle responses separately. 

This API layer is functional but fragmented across helper methods, which motivates the standardized execution model introduced in the Proposed Design section below.

Detailed current-state workflow diagrams and code evidence are provided in Appendix A.


## Gap

Based on the current workflow above, the primary challenge of this project is that the VOLTTRON Home Assistant Driver relies on a rigid, hard-coded architecture that restricts write-access to a narrow set of domains (`light`, `climate`, `input_boolean`). This technical debt prevents the platform from controlling essential device categories, such as fans, which are critical for holistic building automation.

This structural limitation manifests in the following gaps:



* **Architectural Gap:**

This is the root cause. The existing code requires manual and repetitive modifications to the core driver for every new device type. This lack of an extensible framework makes adding the fan domain inefficient and difficult to maintain.



* **Functional Gap:** 

While the current driver handles specific non-binary controls (e.g., `light.brightness` and `climate.temperature`), it lacks support for the **Fan domain** entirely. Integrating fans serves as a critical **proof-of-concept** to validate that a new domain can be integrated modularly. This proves the system can handle unique control mappings (like fan speed percentages) without further cluttering the core driver logic.



* **API Service-Call Gap:**

Although the driver already uses Home Assistant REST endpoints, service-call construction is currently fragmented across multiple domain-specific helper methods. URL assembly, header setup, and response handling are repeated or inconsistent (for example, mixed use of shared `_post_method` and direct `requests.post`). This increases maintenance overhead, makes behavior less predictable across domains, and creates friction when onboarding new device handlers like `fan`.



* **Documentation & Testing Gap:** 

There is a lack of standardized testing matrices and updated "blueprints" to guide the addition of new device classes, creating a barrier for reliable and sustainable extension by future contributors.

To resolve these issues, we must refactor the driver into a data-driven, generic service architecture. This transition will enable the integration of fan control as a primary deliverable while establishing a scalable process for supporting additional Home Assistant-compatible devices in the future.


# Goals & Scope


## Project Goals

The primary objective is to deliver a more versatile and sustainable VOLTTRON Home Assistant Driver by achieving the following:



* **Refactor Write Path for Extensibility**

    Replace hard-coded domain branching in `_set_point` with a domain-agnostic dispatch pattern and domain handlers, so new writable domains can be added through extension (handler/config mapping) rather than repeated core logic edits.

* **Enable Fan Write Support**

    Add write-access for fan entities in the Home Assistant driver, with initial support for `state` (on/off) and `percentage` (speed level) controls.

* **Standardize API Service Execution**

    Introduce a unified API execution contract for all writable domains: handlers return normalized operation descriptors (`service_domain`, `service_name`, `payload`, `description`), and a shared executor performs authenticated calls using a consistent endpoint pattern and centralized error handling.

* **Preserve Existing Domain Behavior**

    Maintain backward-compatible behavior for currently supported writable domains (light, climate, and input_boolean) while introducing the new architecture.

* **Establish a Reusable Testing Strategy**

    Define and apply a domain-agnostic test matrix covering functional behavior, validation/error behavior, and regression checks, so new domains can be onboarded with consistent verification quality.

* **Align Documentation with Implementation and Growth Path**

    Update Home Assistant driver documentation to accurately reflect supported write domains and provide a repeatable “how to add a domain” blueprint (supported points, validation rules, service mappings, and test expectations).



## Non-Goals



* **No claim of universal HA-domain support**

    We do not attempt to prove support for all Home Assistant domains in one sprint; we prove the architecture and extension process with representative coverage.

* **No broad multi-domain rollout**

We do not add new writable domains beyond fan (e.g., lock, cover, camera, media_player).



* **No full read-path refactor**

    We will focus on write-path extensibility `_set_point` and do not redesign `_scrape_all/read` classification behavior.

* **No advanced fan feature set**

    Initial fan scope is limited to state and percentage; features such as preset modes, oscillation, direction, and vendor-specific capabilities are deferred.

* **No platform/UI-level changes**

    No VOLTTRON Central UI changes, no message bus protocol changes, and no Actuator/PlatformDriver RPC contract redesign.



## Scope



* **In-Scope:**
    * Refactoring the write control flow in home_assistant.py from hard-coded domain branching to domain-agnostic dispatch + domain handler pattern.
    * Add `fan` write support with:
        * `state` (0/1 -> on/off service mapping)
        * `Percentage `(0…100 validation + service mapping)
    * Refactor API service-call flow to use a shared executor with standardized headers, endpoint composition, and response/error handling for all domain handlers
    * Preserve backward-compatible behavior for existing writable domains (`light`, `climate` and `input_boolean`)
    * Define and apply high-level test coverage for:
        * regression (existing domains)
        * fan functionality
        * handler validation/error paths
    * Update documentation in `HomeAssistantDriver.rst` to reflect:
        * actual supported write domains
        * extension blueprint for future domains
        * fan examples and expected behavior
* **Out-of-Scope:**
    * Adding new device domains beyond fans.  
    * Refactoring the full read pipeline (`get_point`, `_scrape_all`) in this sprint.
    * Redesigning Home Assistant APIs or changing external REST semantics.
    * End-to-end coverage for every Home Assistant integration/device variation.
    * Performance tuning and non-functional hardening beyond what is needed for functional correctness.


# Proposed Design


## Overview

The proposed design replaces hard-coded domain branching in `_set_point` with a handler-registry architecture that dispatches write requests by entity domain. `fan` is introduced as the pilot implementation to validate this extensibility model, demonstrating that new control domains (including percentage-based behavior) can be added with minimal impact to existing logic and verified through regression testing.


## Proposed Solution


### Core Architecture

The proposed write architecture is composed of three cooperating layers: 



1. a domain-agnostic orchestrator (`_set_point`)
2. a domain router (`handler_registry`)
3. a shared handler contract (`HomeAssistantDomainHandler`)

Together, these layers separate core write orchestration from domain-specific logic, so new domains can be added through extension instead of core branching edits.

​​

`_set_point` acts as the orchestrator. It resolves the target register, enforces write safety, performs type conversion, extracts the entity domain, routes to the appropriate handler, and delegates execution to the shared API executor.


```
def _set_point(point_name, raw_value):
    reg = get_register_by_name(point_name)
    assert_not_read_only(reg)

    value = cast_to_reg_type(raw_value, reg.reg_type)
    domain = extract_domain(reg.entity_id)  # e.g., "fan.living_room" -> "fan"

    handler = handler_registry.get(domain)
    if handler is None:
        raise ValueError(f"Unsupported domain: {domain}")

    operation = handler.build_operation(
        entity_id=reg.entity_id,
        entity_point=reg.entity_point,
        value=value,
        units=reg.units
    )

    execute_service(operation)  # shared API executor
    return value
```


`handler_registry` provides the routing layer between domain extraction and concrete handler logic. This registry makes domain onboarding additive: adding a new domain means registering a new handler, not modifying `_set_point` branching.


```
# Domain-to-handler registry
handler_registry = {
    "light": LightHandler(),
    "climate": ClimateHandler(),
    "input_boolean": InputBooleanHandler(),
    "fan": FanHandler(),  # new pilot domain
}
```


`HomeAssistantDomainHandler` defines the contract all handlers must implement. This standardizes validation and operation construction so _set_point can invoke all handlers uniformly.


```
from abc import ABC, abstractmethod

class HomeAssistantDomainHandler(ABC):
    """
    Abstract contract for one Home Assistant domain handler.
    Example domains: light, climate, fan, input_boolean.
    """

    domain = ""                 # e.g., "fan"
    supported_points = set()    # e.g., {"state", "percentage"}

    @abstractmethod
    def validate(self, entity_point, value, units):
        """
        Validate point/value for this domain.
        Raise ValueError if invalid.
        """
        pass

    @abstractmethod
    def build_operation(self, entity_id, entity_point, value, units):
        """
        Return normalized service operation descriptor:
        {
          "service_domain": str,
          "service_name": str,
          "payload": dict,
          "description": str
        }
        """
        pass
```


For backward compatibility, handlers for existing writable domains (`light`, `climate`, `input_boolean`) should be implemented before full regression testing, followed by fan handler validation as the pilot extension domain. Handlers return normalized operation descriptors that are executed by a shared API executor with centralized error handling, which is detailed in the Proposed Workflow section.


### Fan as Pilot Domain

fan is selected as the pilot domain to validate that the new handler-registry architecture can support a genuinely new control category without adding more core branching in _set_point. It is a good pilot because it introduces both binary control (state) and range-based control (percentage), which together test the flexibility of domain-level validation and service mapping.

`fan` support focuses on two writable points:



* state: integer 0/1 mapped to turn_off/turn_on
* percentage: integer 0..100 mapped to set_percentage (when supported by the target integration)

    ```
class FanHandler(HomeAssistantDomainHandler):
    domain = "fan"
    supported_points = {"state", "percentage"}

    def validate(self, entity_point, value, units):
        if entity_point == "state":
            if not (isinstance(value, int) and value in [0, 1]):
                raise ValueError("Fan state must be 0 or 1")
        elif entity_point == "percentage":
            if not (isinstance(value, int) and 0 <= value <= 100):
                raise ValueError("Fan percentage must be an integer between 0 and 100")
        else:
            raise ValueError(f"Unsupported fan point: {entity_point}")

    def build_operation(self, entity_id, entity_point, value, units):
        self.validate(entity_point, value, units)

        if entity_point == "state":
            service = "turn_on" if value == 1 else "turn_off"
            return {
                "service_domain": "fan",
                "service_name": service,
                "payload": {"entity_id": entity_id},
                "description": f"set {entity_id} state to {value}"
            }

        if entity_point == "percentage":
            return {
                "service_domain": "fan",
                "service_name": "set_percentage",
                "payload": {"entity_id": entity_id, "percentage": value},
                "description": f"set {entity_id} percentage to {value}"
            }
```



This pilot demonstrates that domain-specific logic is encapsulated in the handler, while the core write flow remains domain-agnostic.

Example service mappings under this design:



* fan.bedroom, state=1 -> POST /api/services/fan/turn_on
* fan.bedroom, state=0 -> POST /api/services/fan/turn_off
* fan.bedroom, percentage=60 -> POST /api/services/fan/set_percentage

This pilot provides concrete proof that new domains can be added by implementing and registering a handler, while preserving compatibility for existing domains through the same contract.


### API Service Call Design

The proposed API service-call design standardizes how all domain handlers execute Home Assistant write operations. Instead of each domain method assembling requests independently, handlers return normalized operation descriptors and a shared executor performs the HTTP call. This preserves Home Assistant REST semantics while reducing duplication and improving consistency.


#### Design Principles



* Single execution path: all domain handlers use one shared API executor.
* Normalized operation descriptor: 

    each handler returns:

    * service_domain
    * service_name
    * payload
    * description

        ```
operation = {
    "service_domain": "fan",
    "service_name": "set_percentage",
    "payload": {"entity_id": "fan.bedroom", "percentage": 60},
    "description": "set fan.bedroom percentage to 60"
}
```


* Unified endpoint contract: POST http://{ip_address}:{port}/api/services/&lt;domain>/&lt;service>
* Standardized headers:
    * Authorization: Bearer &lt;token>
    * Content-Type: application/json
* Centralized error handling: non-200 responses and request exceptions are handled uniformly

    ```
def execute_service(operation):
    url = (
        f"http://{ip_address}:{port}/api/services/"
        f"{operation['service_domain']}/{operation['service_name']}"
    )
    headers = {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json",
    }

    # shared error handling path
    _post_method(url, headers, operation["payload"], operation["description"])
```



    ```
def _set_point(point_name, raw_value):
    reg = get_register_by_name(point_name)
    assert_not_read_only(reg)
    value = cast_to_reg_type(raw_value, reg.reg_type)

    domain = extract_domain(reg.entity_id)
    handler = handler_registry.get(domain)
    if not handler:
        raise ValueError(f"Unsupported domain: {domain}")

    operation = handler.build_operation(
        entity_id=reg.entity_id,
        entity_point=reg.entity_point,
        value=value,
        units=reg.units
    )

    execute_service(operation)
    return value
```




## Proposed Workflow

Under the new architecture, every write request follows a consistent execution path: _set_point orchestrates request processing, domain handlers perform domain-specific validation and mapping, and a shared executor sends standardized Home Assistant API service calls. This workflow keeps control logic extensible while keeping transport/auth/error behavior centralized.


### 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<img width="512" height="84" alt="pic2" src="https://github.com/user-attachments/assets/0124ad6f-23bc-47d2-868d-881bf50a3402" />


Execution Stages



* **Dispatch**

    `_set_point` resolves register metadata, enforces writable/type checks, extracts domain from `entity_id`, and retrieves the corresponding handler from `handler_registry`.

* **Validate and Map**

The selected handler validates entity_point and value constraints, then returns a normalized operation descriptor:



* `service_domain`
* `service_name`
* `payload`
* `description`	
* **Execute**

    The shared executor performs `POST /api/services/&lt;domain>/&lt;service>` with standardized headers and returns success or raises a categorized operation error.

* **Input/Output Contract**
    * Input: `point_name`, raw value, and registry-backed metadata (`entity_id`, `entity_point`, `reg_type`, units).
    * Success Output: written value after validation/type conversion.
    * Failure Output: deterministic categorized exceptions (Unsupported domain, Validation error, Operation/API error).


### Error Paths



* Unsupported domain: if no handler exists in `handler_registry`, `_set_point`, raises `ValueError`.
* Invalid value/point: handler validation raises `ValueError` before any API call is made.
* API execution failure: non-200 response or request exception raises an operation error from the shared executor.

This separation keeps validation failures local to handlers and transport failures centralized in one execution path.


## Technical Feasibility

The proposed design is technically feasible because it builds on existing architecture patterns already present in the Home Assistant driver, rather than replacing the full driver framework.



* **Single write chokepoint already exists**: `_set_point` is already the central write entry, so introducing domain dispatch is localized and does not require external RPC contract changes.
* **Service-call foundation already exists**: `_post_method` already centralizes key POST behavior; the proposal formalizes this into a shared executor used by all handlers.
* **Required metadata already exists in registry flow**: `Entity ID`, `Entity Point,` type, and units are already parsed and available for handler routing/validation.
* **Backward compatibility is feasible**: existing writable domains (`light`, `climate`, `input_boolean`) can be migrated into handlers with behavior parity before enabling full cutover.
* **Fan pilot is feasible with controlled scope**: initial fan support (state, optionally percentage) fits naturally into the handler contract and Home Assistant service model.

Overall feasibility is high for architecture introduction and medium for end-to-end validation, where the primary complexity comes from integration testing environment setup rather than implementation mechanics. This makes the hybrid plan (core refactor + fan pilot + phased verification) realistic within sprint scope while providing strong extensibility value.


## Testing Plan (High-Level)

Testing will be executed in two complementary layers: 



* **Unit/contract tests**: validate dispatcher routing, handler validation and operation mapping, and shared-executor error categorization in a deterministic environment
* **Targeted integration tests**: validate end-to-end behavior against a Home Assistant instance for representative scenarios (for example, fan state success and percentage capability variance). 

In parallel, existing-domain regression checks for `light`, `climate`, and `input_boolean` ensure backward compatibility, and documentation updates are completed as part of test sign-off so published behavior matches verified behavior.


<table>
  <tr>
   <td><strong>Testing Scope</strong>
   </td>
   <td><strong>What We Validate</strong>
   </td>
   <td><strong>Success Metric</strong>
   </td>
  </tr>
  <tr>
   <td>Existing-Domain Regression
   </td>
   <td>light, climate, and input_boolean behavior remains stable after write-path refactor
   </td>
   <td>Target: 100% pass rate for existing-domain regression suite before/after migration phases
   </td>
  </tr>
  <tr>
   <td>Dispatcher and Routing
   </td>
   <td>Domain extraction and handler_registry routing select correct handler or unsupported-domain path
   </td>
   <td>Target: 100% pass rate for routing tests across supported and unsupported domains
   </td>
  </tr>
  <tr>
   <td>Handler Contract
   </td>
   <td>Each handler enforces validation and returns normalized operation descriptors
   </td>
   <td>Target: 100% contract-test pass rate for required handler methods (validate, build_operation)
   </td>
  </tr>
  <tr>
   <td>Fan Pilot Functionality
   </td>
   <td>fan onboarding works for state, and percentage where supported
   </td>
   <td>Fan state control passes; percentage path passes on supported entities and fails deterministically on unsupported ones
   </td>
  </tr>
  <tr>
   <td>API Execution and Errors
   </td>
   <td>Shared executor applies consistent endpoint/headers and surfaces failures uniformly
   </td>
   <td>All API failures map to categorized errors (Unsupported domain, Validation error, Operation/API error) with logged context
   </td>
  </tr>
  <tr>
   <td>Documentation Alignment
   </td>
   <td>Published capability and extension guidance match implemented/tested behavior
   </td>
   <td>Docs updated and reviewed in same deliverable as fan/architecture changes
   </td>
  </tr>
</table>



# Alternatives & Tradeoffs

**Option 1: Minimal Architectural Change (Hard-coded Logic)** 

This approach involves adding write-access functionality directly into the existing monolithic driver logic without refactoring. While this allows for rapid initial implementation of a single feature, it was rejected due to long-term sustainability concerns. Hard-coding logic for each new device type increases technical debt, creates a fragile codebase, and conflicts with the core architectural goals of extensibility**.**

**Option 2: Pure Architectural Refactoring (Registry Pattern Only)** 

This alternative focuses exclusively on restructuring the driver into a modular platform without implementing support for new device domains in this sprint. Although this provides a clean technical foundation, it was rejected because it fails to deliver immediate evidence of feature expansion. Without a concrete implementation (like the Fan domain), we would lack a real-world use case to validate the effectiveness and feasibility of the new architecture.


<table>
  <tr>
   <td><strong>Feature/Criteria</strong>
   </td>
   <td><strong>Option 1: Hard-coded Logic</strong>
   </td>
   <td><strong>Option 2: Pure Refactoring</strong>
   </td>
   <td><strong>Option 3: Hybrid (Proposed)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Modularity</strong>
   </td>
   <td><strong>Low:</strong> Creates a monolithic, tightly-coupled driver.
   </td>
   <td><strong>High:</strong> Establishes a clean, pluggable architecture.
   </td>
   <td><strong>High:</strong> Implements a Registry Pattern for independent handlers.
   </td>
  </tr>
  <tr>
   <td><strong>Immediate Value</strong>
   </td>
   <td><strong>High:</strong> Delivers a specific feature quickly.
   </td>
   <td><strong>Low:</strong> No visible changes to device support for users.
   </td>
   <td><strong>High:</strong> Delivers both a new architecture and a new domain (Fan).
   </td>
  </tr>
  <tr>
   <td><strong>Maintainability</strong>
   </td>
   <td><strong>Poor:</strong> Increases technical debt with every new device.
   </td>
   <td><strong>Excellent:</strong> Simplifies future development significantly.
   </td>
   <td><strong>Excellent:</strong> Provides a scalable blueprint for all future domains.
   </td>
  </tr>
  <tr>
   <td><strong>Project Alignment</strong>
   </td>
   <td><strong>Fails:</strong> Violates core extensibility and clean code principles.
   </td>
   <td><strong>Partial:</strong> Meets design goals but lacks feature evidence.
   </td>
   <td><strong>Full:</strong> Satisfies design, refactoring, and feature goals.
   </td>
  </tr>
</table>


The Hybrid approach involves two primary technical tradeoffs:



* **Initial Velocity vs. Long-term Scalability:** 

    The refactoring required introduces additional development time that a simpler hard-coded implementation would avoid. However, this cost is front-loaded by design: once the architecture is established, onboarding additional domains - such as Locks or Covers - requires significantly less effort than it would under a rigid, hard-coded approach. The goal is a foundation that becomes cheaper to extend over time, not more expensive.

* **System Complexity vs. Modularity:** 

    The Registry Pattern introduces additional abstraction layers that increase the driver's internal complexity. This is an accepted tradeoff in exchange for component isolation. Should a newly introduced domain handler - such as one for Fans - encounter a failure, that failure is contained within its own handler and is less likely to propagate to the core driver or affect existing lighting functionality. Complexity is treated here as the cost of resilience and maintainability.


After weighing the tradeoffs between rapid feature delivery and long-term system health, we have selected and proposed the Hybrid Approach as the proposed design. By refactoring the driver into a modular, registry-based architecture and implementing the Fan domain as an initial proof-of-concept, this approach satisfies both of the project's core requirements: demonstrating expanded write-access capabilities in the near term, and establishing a scalable foundation for the long term.


# Risks & Migration Strategy


## Technical Risks & Constraints

The Hybrid Approach introduces four primary risks:



* **Regression of Legacy Write Functionality**

    Refactoring from hard-coded branching to handler-based dispatch changes the write path for existing domains (`light`, `climate`, `input_boolean`). Misrouted handlers, incomplete behavior parity, or incorrect registration may regress previously stable write operations.

* **Abstraction and Debugging Complexity**

    Adding dispatcher, registry, and handler layers can make failure origins less obvious unless error boundaries are explicit. Without consistent error taxonomy, teams may struggle to distinguish routing/validation defects from external API, authentication, or network failures.

* **Framework Contract Fragility**

    Because this is a legacy-driver refactor, unintended changes to expected Platform Driver interface behavior (for example, BaseInterface lifecycle/method contract assumptions) could cause initialization or runtime instability.

* **Home Assistant Service Capability Variance**

    Feature availability depends on target integrations. Some fan entities may not support services such as set_percentage, so requests may fail even when routing and validation are correct.



## Migration Strategy: Phased "Canary" Rollout

To reduce regression risk, we adopt a three-phase migration that validates the new architecture before retiring legacy write logic.

**Phase 1: Shadow Infrastructure**

Implement `handler_registry` and `HomeAssistantDomainHandler` infrastructure alongside the current write path. During this phase, the new components are instantiated and tested for routing/validation correctness, but legacy write logic remains the default execution path for all domains.

**Phase 2: Fan Canary Deployment**

Use `fan` as the first active domain on the new path. While `light`, `climate`, and `input_boolean` continue on legacy logic, fan writes are routed through the handler-based architecture. This provides real integration validation for the new model with limited blast radius. If fan canary checks fail, rollback is limited to the fan route without impacting existing domains.

**Phase 3: Incremental Cutover**

Migrate existing domains one at a time (`light` -> `climate` -> `input_boolean`) into dedicated handlers, with regression gates after each cutover. Remove legacy branching only after feature parity is verified and all regression tests pass under the modular path.

To reduce rollout risk while introducing the new handler-based architecture, we define the following mitigation matrix with measurable success criteria.


## Risk Mitigation Matrix


<table>
  <tr>
   <td><strong>Risk</strong>
   </td>
   <td><strong>Mitigation</strong>
   </td>
   <td><strong>Success Metric</strong>
   </td>
  </tr>
  <tr>
   <td>Logic Regression
   </td>
   <td>Phased canary rollout (fan first, existing domains later)
   </td>
   <td>Existing-domain regression suite passes before and after each cutover phase
   </td>
  </tr>
  <tr>
   <td>Routing Errors
   </td>
   <td>Parallel unit tests for dispatcher + registry mapping
   </td>
   <td>Target: 100% pass rate for domain-to-handler mapping tests (light, climate, input_boolean, fan)
   </td>
  </tr>
  <tr>
   <td>Silent Failures
   </td>
   <td>Standardized error model in shared executor
   </td>
   <td>All failures are surfaced as categorized errors (Unsupported domain, Validation error, Operation/API error) with logged context
   </td>
  </tr>
  <tr>
   <td>HA Service Capability Variance
   </td>
   <td>Capability-aware validation + documented fallback behavior	
   </td>
   <td>Unsupported services (e.g., <code>fan.set_percentage</code>) fail with deterministic operation errors, while supported fan operations remain functional
   </td>
  </tr>
</table>



# Open Questions


## Post-Write State Validation Policy

**The Problem**: The current design includes robust pre-write validation but does not yet define whether successful API writes should be followed by explicit state read-back verification. Without a clear policy, success semantics may vary across integrations with delayed state propagation.

**Research Goal**: Define and evaluate a practical verification policy (none, best-effort, or strict) with timeout/retry thresholds that improves predictability without introducing excessive false failures.


## REST API Rate Limiting Constraints

**The Problem**: High-frequency actuation sequences may trigger instability if Home Assistant or local infrastructure imposes implicit throughput constraints on POST service calls.

**Research Goal**: Determine whether call throttling/backoff should be added to the shared executor, and define safe request-rate thresholds for sustained control workloads.


# Future Work (Stretch Goal)


## Feasibility of Hardware-in-the-Loop (HIL) Testing

**The Problem**: Current validation emphasizes unit/contract and targeted integration tests; physical-device verification is not yet included in sprint scope.

**Future Direction**: Pilot HIL testing with representative hardware to evaluate repeatability, flakiness, and CI suitability under real network and device timing conditions.


## Feasibility of Write Operation History and Audit Trail

**The Problem**: The proposed workflow standardizes write execution but does not yet persist a structured operation history for auditing and long-horizon troubleshooting.

**Future Direction**: Design a lightweight operation-history model (timestamp, target, value, result, error context), define retention and query/reporting interfaces, and evaluate performance impact before adoption.

## Appendices

<details>
<summary><b>Appendix A: Current Workflow Diagrams and Code Blocks</b></summary>

# Appendix A: Current Workflow Diagrams and Code Blocks

This appendix provides current-state workflow evidence referenced in the main design document.

---

## Current Workflow

### On-demand Read

<img width="512" height="233" alt="pic3" src="https://github.com/user-attachments/assets/ded88b30-9720-4ced-b6f1-2bc0e8f5625b" />


```python
def get_point(self, point_name):
    register = self.get_register_by_name(point_name)
    entity_data = self.get_entity_data(register.entity_id)
    
    if register.point_name == "state":
        result = entity_data.get("state", None)
        return result
    else:
        # Get attribute value or default to 0
        value = entity_data.get("attributes", {}).get(f"{register.point_name}", 0)
        return value

### Periodic Read
<img width="512" height="298" alt="pic4" src="https://github.com/user-attachments/assets/99804447-7eef-4148-abe1-b22dd702ea98" />

```Python
def _scrape_all(self):
    result = {}
    read_registers = self.get_registers_by_type("byte", True)
    write_registers = self.get_registers_by_type("byte", False)

    for register in read_registers + write_registers:
        entity_id = register.entity_id
        entity_point = register.entity_point
        try:
            entity_data = self.get_entity_data(entity_id)  # Using Entity ID to get data
            # ... (remaining logic)
Note: Read workflows above are documented for completeness but are not modified in this sprint.

### Current Write Logic
Write for Light
The current implementation only supports basic state changes for light entities.

```Python
def _set_point(self, point_name, value):
    register = self.get_register_by_name(point_name)
    if register.read_only:
        raise IOError(
            "Trying to write to a point configured read only: " + point_name)
    
    register.value = register.reg_type(value)  # setting the value
    entity_point = register.entity_point
    
    # Changing lights values in home assistant based off of register value.
    if "light." in register.entity_id:
        if entity_point == "state":
            if isinstance(register.value, int) and register.value in [0, 1]:
                if register.value == 1:
                    self.turn_on_lights(register.entity_id)
                elif register.value == 0:
                    self.turn_off_lights(register.entity_id)
## Current API Service Call Design
The following methods demonstrate the hardcoded nature of the current service call implementation.

```Python
def _post_method(url, headers, data, operation_description):
    err = None
    try:
        response = requests.post(url, headers=headers, json=data)
        if response.status_code == 200:
            _log.info(f"Success: {operation_description}")
        else:
            err = f"Failed to {operation_description}. Status code: {response.status_code}. " \
                  f"Response: {response.text}"
    except Exception as e:
        _log.error(f"Error during {operation_description}: {e}")

def turn_off_lights(self, entity_id):
    url = f"http://{self.ip_address}:{self.port}/api/services/light/turn_off"
    headers = {
        "Authorization": f"Bearer {self.access_token}",
        "Content-Type": "application/json",
    }
    # Payload and call follow...

def set_input_boolean(self, entity_id, state):
    service = 'turn_on' if state == 'on' else 'turn_off'
    url = f"http://{self.ip_address}:{self.port}/api/services/input_boolean/{service}"
    headers = {
        "Authorization": f"Bearer {self.access_token}",
        "Content-Type": "application/json",
    }
    payload = {"entity_id": entity_id}
    response = requests.post(url, headers=headers, json=payload)
