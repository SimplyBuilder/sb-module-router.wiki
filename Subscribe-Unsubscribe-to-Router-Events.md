### Subscribe to Router Events

```javascript
router.events.subscribe({
    id: "uniqueListenerId",
    fn: data => console.log("Router data:", data)
});
```

### Unsubscribe from Router Events

```javascript
router.events.unsubscribe("uniqueListenerId");
```