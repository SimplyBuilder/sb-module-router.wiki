### `RouterModule.instance({home?: string, subpath?: boolean, prefix?: string, backend?: promise}): SimplyBuilderRouterInterface`

- **Description**: Creates/retrieves and returns a new/existing router instance.
- **Object propertie**:
    - `home`: Optional - Default route for the application. Defaults to `/` if not specified.    
    - `subpath`: Optional - If set to true the root path is considered as "./", default is "/".
    - `prefix`: Optional - A prefix to include between the route and the hash.
    - `backend`: Optional - A promise to retrieve routes from the backend.


### Creating/Retrieving the Router Instance

```javascript
const router = RouterModule.instance();
```
```javascript
const router = RouterModule.instance({
 subpath: true
});
```
```javascript
/** fetch simulation **/
const backend = (path) => {
    return new Promise((done) => {
       setTimeout(() => {
           return done({
               id: "path-test",
               title: 'test '+ path
           });
       }, 1000);
    });
};
const router = RouterModule.instance({
 backend
});
```