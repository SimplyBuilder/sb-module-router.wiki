### Register a Route

```javascript
router.register("home");
```          
OR           
```javascript
router.register({
    id: "home",
    title: "Test Home Router Title"
});
```          

### UnRegister a Route

```javascript
router.unregister("home");
```          

### Redirect a Route

```javascript
router.register({
    id: "404",
    redirect: "home"
});
```         