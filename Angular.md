### Menu
- [CLI](https://github.com/ausmat/Notes/wiki/Angular#cli)
- [Routing](https://github.com/ausmat/Notes/wiki/Angular#routing)
- [Modules](https://github.com/ausmat/Notes/wiki/Angular#modules)
- [NgModules](https://github.com/ausmat/Notes/wiki/Angular#ngmodule)

## CLI
- ng g c products/product-detail.component --flat
- ng g m products/product.module -m app.module | Create module then add to app.module.
- ng new name - New project
- ng serve


## Routing
- Webserver URL rewriting??
- RouterModule.forRoot([], { useHash: true })
- use obserable instead of snapshot if parameter changes without leaving page
- Route in code: 
  1. Import Router.
  2. Call: this._router.navigate(['/home']);
- Routes registered in order of occurance.
- Route module import order matters.
- RouterModule.forChild so that it doesnt get registered a second time.

## Other
- \+ convert string to numeric
- find

## Modules
- App.Module must import BrowserModule
- CommonModule: Directives like NgIf/NgFor
- RouterModule: Routing

## NgModule
- Import: Modules. Registers based on order.
- Declarations: Components
- Exports: Modules
- Providers: Services
- Bootstrat: startup Component. Only 1 in app.module
