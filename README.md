State in Class Components (React)

State is an internal data store used to manage dynamic values in a component.

Only class components use a special constructor or class fields to initialize state.

State is always an object and stores data that changes over time (e.g., input, counters).

Use this.state to access state and this.setState() to update it.

Updating state re-renders the component automatically.

setState() is asynchronous—never modify state directly using this.state = ....

State should be minimal and only store information the UI depends on.
