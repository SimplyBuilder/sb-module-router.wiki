### `instance.events.subscribe({id: string, fn: function}): Void`

- **Description**: Subscribes to router events.  
- **Evemt Data**: Returns an object with the `id` property (event identifier values `router-update` or `not-found`) and `target`, which is the registered ID of the final route.
- **Object Properties**:
    - `id`: Required - Unique identifier for the function receiving the event.
    - `fn`: Required - Function that will receive the event.


### Subscribe to Router Events

```javascript
router.events.subscribe({
    id: "uniqueListenerId",
    fn: data => console.log("Router data:", data)
});
```
### `instance.events.unsubscribe(id: string): Boolean`

- **Description**: Unsubscribes from router events for the given ID.


### Unsubscribe from Router Events

```javascript
router.events.unsubscribe("uniqueListenerId");
```