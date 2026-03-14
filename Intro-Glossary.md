**Accessor**
Object bound to a device that provides logical access to a specific control-system variable (PV) such as `image` or `acquire`.

**Apptainer**
Container runtime used in production deployments to package the SlicOps environment and dependencies.

**Ctx (Context)**
Server-side object that holds the current UI state, including fields and layout, for a running Sliclet instance.

**Device**
Abstraction representing a hardware component. Maps logical device names to control-system PV prefixes and accessors.

**Domain Specific Language (DSL)**
A small specialized language used to describe UI layout and field definitions declaratively (in YAML).

**EPICS**
Experimental Physics and Industrial Control System used to access hardware through process variables (PVs).

**Field**
A unit of UI state defined in YAML, such as a string, button, or numeric value, synchronized between browser and server.

**IOC (Input/Output Controller)**
EPICS process that hosts and manages process variables for devices.

**MessagePack**
Compact binary serialization format used to efficiently transmit messages over the WebSocket between browser and server.

**PKDict**
Enhanced dictionary implementation that allows attribute-style access (`d.key`) in addition to key indexing (`d["key"]`).

**Process Variable (PV)**
Named variable in EPICS representing a device parameter that can be read or written.

**Sliclet**
Small application component in SlicOps consisting of a Python class and a YAML UI definition.

**Txn (Transaction)**
Temporary working copy of the UI state used to validate and stage updates before committing them to the context.

**ui_api**
Server process that connects the browser UI to backend Python Sliclets and manages state synchronization.

**UI Layout**
Declarative YAML structure describing how fields are arranged in the browser UI.

**Vite**
Frontend development server that reloads the UI automatically when code changes.

**Vue**
JavaScript framework used to implement the browser-side user interface.

**WebSocket**
Persistent bidirectional connection between browser and server used for real-time UI updates.
