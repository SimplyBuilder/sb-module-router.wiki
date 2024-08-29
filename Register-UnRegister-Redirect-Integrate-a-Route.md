### Backend Integration

To integrate a dynamic route into to backend, you need to register the request function when creating the instance.
The function(promise) must return the registration data specified below.
The route will be automatically registered on the first request, and will remain in memory until the instance is destroyed.      


### `instance.register(id: string| {id: string, title: string, redirect: string}): Boolean`

- **Description**: Registers a route using either a string or an object for more options.
- **Object Properties**:
    - `id`: Required - URL route, e.g., "home" or "contact".
    - `title`: Optional - Title to set if the route is called successfully.
    - `redirect`: Optional - Internal route redirection for internal and/or SEO purposes.              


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

### Redirect a Route

```javascript
router.register({
    id: "404",
    redirect: "home"
});
```         


### `instance.unregister(id: string): Boolean`

- **Description**: Removes a registered route for maintenance or private purposes.         


### UnRegister a Route

```javascript
router.unregister("home");
```   